# A-Z instructions on how to run the diphoton analysis

This wiki page contains terse notes on how to run the diphoton analysis. 

Please feel free to contribute to it to make it more useful.

## Producing microAODs for data

General instructions on microAOD production are found on the repository README and in the flashgg documentation.
This focuses on the production of microAODs for data.

1. Make a snapshot of the existing dataset catalog.  
``fggManageSamples.py -m diphotons -C EXOSpring16_v1_temp catimport diphotons:EXOSpring16_v1 \*Run2016\*``

1. Prepare work area in flashgg  
    ```
    cd ${CMSSW_BASE}/src/flashgg/MetaData/work
    ln -sf  ${CMSSW_BASE}/src/diphotons/MetaData/work/analysis_microAOD.py .
    # allow running on invalid datasets
    cat crabConfig_TEMPLATE.py > mycrabConfig_TEMPLATE.py
    cat >> mycrabConfig_TEMPLATE.py << EOF

    ## config.Data.allowNonValidInputDataset=True
    EOF
    ```

1. Prepare a target JSON file for the processing.
    ```
    cd ${CMSSW_BASE}/src/flashgg/MetaData/work
    ./fggCookJson.py --field 3.8T --dqm-folder /afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions16/13TeV/ --bunch-space ''
    ```
This will produce files called ``myjson_DCSONLY3.8T-<RUNNUM>.txt`` and ``myjson_3.8T__<RUNNUM>.txt``. 
The first contains the latest part of the DCS-only JSON coming after the last certified run number. The second will be the or of the latest certification JSON and the first file. 

1. Find out the list of lumi sections to be processed for each dataset.
    ```
    ## remove previous config
    rm all_missing.json

    ./fggRollingDataset.py --target myjson_3.8T__\*.txt --dataset <dataset_1>     --catalog diphotons:EXOSpring16_v1_temp
    ./fggRollingDataset.py --target myjson_3.8T__\*.txt --dataset <dataset_2>     --catalog diphotons:EXOSpring16_v1_temp
    ...
    ```
    This will create a folder for each dataset, containing three files: `target.json`, `processed.json` and `missing.json`. The first contains the subset of the target JSON file contained in each dataset, determined filtering the target JSON to be between the minimum and maximum run number in each dataset.
    The file all_missing.json is meant to be loaded by `prepareCrabJobs.py` and contains the list of dataset to be processed with the corresponding `missing.json` lumi mask.
    *Note*: The list of primary datasets to be processed is `/SinglePhoton`, `/SingleElectron` and `/DoubleEG`. Please double *check* in DAS the list of secondary datasets. 
    Currently the list of secondary datasets is `Run2016B-PromptReco-v1` and `Run2016B-PromptReco-v2` 




## Preparing nutples

## Control plots

## Background model

## Signal model

## Datacards

## Running combine

## Final plots






