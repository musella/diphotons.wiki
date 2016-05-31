# Preparing ntuples

All analysis-related ntuples are run using the file `diphotons/Analysis/config/high_mass_analysis.py`.

The code creates trees and histograms for different diphoton selections using the flashgg selectors and dumpers.
Three kind of selections are supported:
* single photon
* double photon
* electron 

A list of example command lines to run the code is kept in `diphotons/Analysis/macros/runAll.sh`

Json files with samples selections are all kept under `diphotons/Analysis/config/`

*Note*: the list of datasets in the JSON files is not always up to date, the lumi section masks needs to be updated weekly,... Before running make sure that what you are about to run is what you intend to do.  
See the section [[below|Preparing-ntuples#updating-configurations]] for specific topics.


## Configuration for Zee control plots

The json file with the samples selection is `diphotons/Analysis/config/jobs_dielectrons_80.json`

Roughly 40 jobs per sample are ok in this configuration. Example command line:   
```
fggRunJobs.py --load ../config/jobs_dielectron_80.json      ../config/high_mass_analysis.py applyDiphotonCorrections=1 maxEvents=-1  -d double_ele_spring16v1_sync_${version} -n 40 -q 1nd -H
```

## For diphoton selection

The json file with the samples selection is `diphotons/Analysis/config/jobs_diphotons_80.json`

Here the number of jobs varies according to the process. Two jobs are usually ok for signal datasets. 
For all the others, roughly 50 jobs per dataset are ok. See the json file for more specific options.
```
fggRunJobs.py --load ../config/jobs_diphoton_80.json     ../config/high_mass_analysis.py applyDiphotonCorrections=1 maxEvents=-1  -d full_analysis_spring16v1_sync_${version} -n 50 -H -q 1nh 
```

It may be needed to replace the `1nh` queue with the `8nh` one.

## Stopping and starting the jobs monitoring

The `fggRunJobs.py` script is meant to be run in `screen` in such a way that it can react to finished jobs, possibly resubmitting them, and eventually taking care of merging the output.  
The script execution can be stopped and restarted. Restarting the execution may be useful e.g. to change some of task execution parameters, such as the batch queue or the maximum number of attempts per job. To restart the execution the command is  
``fggRunJobs.py --load <task_dir>/config.json --cont <any_extra_option>``  
At any time, the status of a given task can be checked by running  
``fggRunJobs.py --load <task_dir>/config.json --summary``  


## Updating configurations

### List of samples

Open and edit the json file to make sure that you are running on everything you need.
``` 
    emacs -nw  ../config/jobs_diphoton_80.json

    "processes" : {
        "Data" : [
                "/DoubleEG/musella-EXOSpring16_v1_p3-diphotons_80_v1-v0-Run2016B-Prom\
ptReco-v1-ea408274daa18c6402a808da38fd2b89/USER",
                "/DoubleEG/musella-EXOSpring16_v1_p3-diphotons_80_v1-v0-Run2016B-Prom\
ptReco-v2-ea408274daa18c6402a808da38fd2b89/USER"
        ],

        "GGJets_M-60To13000_Pt-50-sherpa" : [
        "/GGJets_M-1000To2000_Pt-50_13TeV-sherpa",
        "/GGJets_M-2000To4000_Pt-50_13TeV-sherpa",
        "/GGJets_M-500To1000_Pt-50_13TeV-sherpa",
        "/GGJets_M-6000To8000_Pt-50_13TeV-sherpa",
        "/GGJets_M-60To200_Pt-50_13TeV-sherpa",
        "/GGJets_M-8000To13000_Pt-50_13TeV-sherpa"
        ],
        ....
```

To just run on data you can comment out, i.e. move to a section called `_processes` the list of processes you don't want to run on. Alternatively, you can use the `--dsfilter` option in `fggRunJobs.py`.

To obtain the full list of data datasets, you can look at the datasets catalog
```
    fggManageSamples.py -m diphotons -C EXOSpring16_v1 list raw  | grep DoubleEG


```

### Lumi mask

The list of lumi sections to run on is specified on the `cmdline` section of the JSON files. Make sure it is the latest greatest before you start running on data.


### Updating the pileup target

1. Get lumi json from catalog
```
    fggManageSamples.py -m diphotons -C EXOSpring16_v1 getlumi /DoubleEG\* output=DoubleEG_2705_proc.json
```

1. Get overlap with certification JSON
```
    compareJSON.py --and /afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions16/13TeV/Cert_271036-273730_13TeV_PromptReco_Collisions16_JSON.txt DoubleEG_2705_proc.json DoubleEG_2705_cert.json
```

1. Compute pileup distribution
```    
    pileupCalc.py -i DoubleEG_2705_cert.json --inputLumiJSON /afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions16/13TeV/PileUp/pileup_latest.txt  --calcMode true --minBiasXsec 69000 --maxPileupBin 50 --numPileupBins 50  DoubleEG_2705_cert.root
```

1. Convert to flashgg format
```
    python pu2string.py DoubleEG_2705_cert.root
```


