# Preparing ntuples

All analysis-related ntuples are run using the file `diphotons/Analysis/config/high_mass_analysis.py`.

The code creates trees and histograms for different diphoton selections using the flashgg selectors and dumpers.
Three kind of selections are supported:
* single photon
* double photon
* electron 

A list of example command lines to run the code is kept in `diphotons/Analysis/macros/runAll.sh`

Json files with samples selections are all kept under `diphotons/Analysis/config/`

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


## Updating the pileup target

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


## Running on a subset of the lumi sections


