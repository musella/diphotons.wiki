# Running combine

Combine documentation is available here:
<https://twiki.cern.ch/twiki/bin/viewauth/CMS/SWGuideHiggsAnalysisCombinedLimit>

**Note**: The combine fits were tested in CMSSW_7_1_X only. See [[here|From-ntuples-to-workspaces#before-starting]] for the snippet to set-up combine.

## Running all mass points

The script `combineall.sh` runs all the mass points found in a folder. The syntax is 

```   ./combineall.sh <folder> <coupling> <combine_options> [options]```

The accepted `options` are:
* `--hadd`: hadd all combine trees at the end of the run.
* `--cont`: do not re-run mass points for which a valid combine output file is found.
* `--dry-run`: do not run combin (if `--hadd` is specified, the existing files are hadded)
* `--output`: output folder where to copy combine output files (useful to run in batch)


## Cheat-sheet for combine commands

* Expected limits  
```   
    ./combineall.sh <folder> <coupling> --run expected -M Asymptotic --rMax 60 --hadd
```
* Expected and observed limits  
```
   ./combineall.sh <folder> <coupling> --run both -M Asymptotic --rMax 60 --hadd
```
* Expected significance  
```
   ./combineall.sh <folder> <coupling> -M ProfileLikelihood --significance --pvalue -t -1 --expectSignal <xsec> --hadd
```
* Observed significance  
```
   ./combineall.sh <folder> <coupling> -M ProfileLikelihood --significance --pvalue --hadd
```
* S+B fit  
```
   combine -M MultiDimFit -P r --setPhysicsModelParameterRanges r=0,10  <datacard> -n k_<coup>_bestFit -L libdiphotonsUtils -m <mass> --minimizerStrategy 2 --saveWorkspace
```
* mu-scan  
```
   combine -M MultiDimFit --algo=grid --points 200 -P r --setPhysicsModelParameterRanges r=0,10  <datacard> -n k_<coup>_rComb -L libdiphotonsUtils -m $mass --minimizerStrategy 2
```
* separate mu for 8/13 TeV  
```   
    text2workspace.py -P HiggsAnalysis.CombinedLimit.PhysicsModel:multiSignalModel --PO map=.*Name.*sig:r8TeV[0,10] --PO map=.*ch.*ch.*sig:r13TeV[0,10] -m <mass> <datacard>.txt -o <datacard>_twomus.root  -L libdiphotonsUtils

    combine -M MultiDimFit --algo=grid --points 200 -P r13TeV  <datacard>_twomus.root -n k_$<coup>_r13TeV -L libdiphotonsUtils -m <mass> --floatOtherPOIs=1 x--minimizerStrategy 2 &
    combine -M MultiDimFit --algo=grid --points 200 -P r8TeV  <datacard>_twomus.root -n k_${coup}_r8TeV -L libdiphotonsUtils -m <mass> --floatOtherPOIs=1 --minimizerStrategy 2 &
    wait
```` 




