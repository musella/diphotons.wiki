# From ntuples to workspaces

The output of the ntuple creation is combined and sliced to prepare workspaces for the statistical analysis. 

This job is split between to scripts.
* `diphoton/Analysis/macros/templates_maker.py`
* `diphoton/Analysis/macros/combine_maker.py` 

The first takes care of merging and slicing trees to make datasets, while the seconds runs fits and makes datacards. A wrapper script, `diphoton/Analysis/macros/combine_maker.sh`, run both steps.

The are again configured by JSON files. 

