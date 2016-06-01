# From ntuples to workspaces

The output of the ntuple creation is combined and sliced to prepare workspaces for the statistical analysis. 

This job is split between to scripts.
* `diphoton/Analysis/macros/templates_maker.py`
* `diphoton/Analysis/macros/combine_maker.py` 

The first takes care of merging and slicing trees to make datasets, while the seconds runs fits and makes datacards. A wrapper script, `diphoton/Analysis/macros/combine_maker.sh`, run both steps.  
The `templates_maker.py` was originally designed to run purity fits and this is reflected in the terminology used.

The are again configured by JSON files. 
* `diphotons/Analysis/macros/templates_maker.json`: contains general settings and definitions.
* `diphotons/Analysis/macros/templates_maker_prepare.json`: contains the `fits` definition. What is meant by `fit` is a specific set of categories, with rules on how to fill each category, together with the list components used in the template fit. 

The `templates_maker.py` can generate datasets for many `fits`, while `combine_maker.py` can only work with one fit at the time.

The files produced by `templates_maker.py` contain the following:
* a `wtemplates` workspace;
* a `cfg` string object, containing a subset of the configuration json;
* several `TTree` corresponding to the datasets in the workspace (for technical reason the datasets are in fact empty and are filled on-the-fly from the trees).

## Before starting

The fits and dacards creations should be performed in `CMSSW_7_1_5`. 

See  [[here|https://twiki.cern.ch/twiki/bin/viewauth/CMS/SWGuideHiggsAnalysisCombinedLimit#ROOT5_SLC6_release_CMSSW_7_1_X]] for instructions on how to set up combine.  
A patch needs also to be applied on top of combine
<https://github.com/musella/HiggsAnalysis-CombinedLimit/tree/topic_patch_loadlib_and_nugroups>

Also, flashgg should not be downloaded and only `diphotons/Analysis`, `diphotons/Utils` and `diphoton/RooUtils` need to be compiled.  
```
    scram project -n CMBN_7_1_5 CMSSW CMSSW_7_1_5
    cd CMBN_7_1_5/src
    cmsenv

    git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
    cd HiggsAnalysis/CombinedLimit
    git checkout v5.0.3  -b combine_71X

    git remote add musella https://github.com/musella/HiggsAnalysis-CombinedLimit.git
    git fetch musella
    git merge musella/topic_patch_loadlib_and_nugroups -m 'merged musella/topic_patch_loadlib_and_nugroups'

    cd $CMSSW_BASE/src
    git clone https://github.com/musella/diphotons.git
    scram b diphotons/{Utils,RooUtils} HiggsAnalysis/CombinedLimit
```


## Background model.

The file `diphotons/Analysis/macros/runAllFits_moriond16.sh` contains the list of commands needed to get from trees to combine datacatds. The background fit can be run as follows:
   ```
   dir38=full_analysis_spring16v1_sync_v1_cert_data
   common_opts="--plot-fit-bands --rescale-signal-to 1e-3 --minos-bands --compute-fwhm --prepare-data --no-parametric-signal-nuisances --saveas pdf,root,convert_png --plot-blind 500,4000"

./combine_maker.sh $dir38 --lumi 0.25 --fit-name cic2  $common_opts --fit-background --mag-field 3.8T --load lumi.json --label bkg_fit
   ```

The input folder, `full_analysis_spring16v1_sync_v1_cert_data` in the above example, is searched for in the execution folder or else in `~musella/public/worspace/exo`. 

**Note**: please make sure to include the option `--plot-blind 500,4000` when dealing with blind data.

## Signal model

The signal model is interpolated using a separate piece of code that still needs to be documented. Here we will assume that the model exists and that it is available in separate workspaces.

### Signal normalization

The signal normalization is determined interpolating the `exA` curves for each category. This is done with the `signal_norm.py` script.  
```
    ./signal_norm.py --gen-file ~/public/workspace/exo/full_analysis_gen_only_v2/output.root \
    --reco-file ~musella/public/workspace/exo/full_analysis_moriond16v1_sync_v4_data/output.root \
    --x-sections ../../MetaData/data/cross_sections_gen_grid.json \
    --plot-acceptance -O ~/www/exo/exA
```
This will generate a file called `acceptance.json` that is then used by `combine_maker.py` to normalize the signal.

## Datacards

This is an example command line to put together signal and background model and prepare combine datacards. 

```
  eosmount ~/eos
 common_opts="--plot-fit-bands --rescale-signal-to 1e-3 --minos-bands --compute-fwhm --generate-ws-bkgnbias --prepare-data --do-parametric-signal-nuisances"

   dir38=full_analysis_spring16v1_sync_v1
   eosdir38=~/eos/cms/store/user/crovelli/WSdiphoton76x_v4
   coup=001

   ./combine_maker.sh $dir38 --lumi 0.59 --fit-name cic2 $common_opts --parametric-signal ${eosdir38}/signalModel76x_${coup}_500to998__resolv4.root  \
   --parametric-signal ${eosdir38}_smearUp/signalModel76x_${coup}_500to998__resolv4_smearUp.root \
   --parametric-signal ${eosdir38}_smearDown/signalModel76x_${coup}_500to998__resolv4_smearDown.root \
   --parametric-signal ${eosdir38}/signalModel76x_${coup}_1000to*__resolv4.root  \
   --parametric-signal ${eosdir38}_smearUp/signalModel76x_${coup}_1000to*__resolv4_smearUp.root \
   --parametric-signal ${eosdir38}_smearDown/signalModel76x_${coup}_1000to*__resolv4_smearDown.root  \
   --parametric-signal-acceptance  acceptance_76.json --load lumi.json --only-coups ${coup}   \
   --label spin2_wnuis --do-parametric-signal-nuisances
```

The several calls to `--parametric-signal` cause all the signal workspace to be loaded. The call to `--do-parametric-signal-nuisances` will include templates relative to signal nuisance parameters in the datacard.

## Topics relevant for analysis development.

### Generating only a subset of the signal points

*TODO*

### Working with histogram for signal model

*TODO*

### Rescaling data to higher luminosities

*TODO*

### Optimizing categorization vs Montecarlo

Add a fit with the new categorization in 
diphoton/Analysis/macros/templates_maker_prepare.json
see eg cicTestR9

Modify combine_maker.py to take the background normalization from MC and the background shape from prompt-prompt MC.
In combine_maker.py modify the --bkg-shapes option using

                                    default={ "bkg" : {
                                    "shape" : "mctruth_pp", "norm" : "mc"}

In case you want to have binned fits to speed up, modify 

                         pdf.fitTo(reduced,RooFit.Strategy(2),*fitops)
into

                         pdf.fitTo(binned,RooFit.Strategy(2),*fitops)
in combine_maker.py, fitBackground

Run the `diphotons/Analysis/macros/runAllFits_moriond16.sh` macro with the following options:
   ```
   common_opts="--rescale-signal-to 1e-3 --minos-bands --compute-fwhm"

./combine_maker.sh $dir38 --lumi 0.25 --fit-name cic2  $common_opts --generate-signal-dataset --load lumi.json --label spin2_wnuis



