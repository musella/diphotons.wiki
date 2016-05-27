# Control plots

Control plots can be run out of the output of the files produced by the ntuplization code.  
The corresponding scripts are configures with JSON files like, e.g. `diphotons/Analysis/macros/basic_plots.json`.  
These contains three sets of datasets: `data`, `bkg` and `sig`. The scripts generally make data/MC comparison plots of pre-filled histograms contained in the files. The list of plots to be run is specified in `plots`.  
The `data`, `sig` and `bkg` entries have the following formats:   
```
    "data" : [
	      ["Data","Data",
	      [["SetBinErrorOption",1],["colors","kBlack"],["SetLineWidth",2],["SetFillStyle",0],["Scale",1],["legopt","pe nostack"],["SetMarkerStyle","kFullCircle"],["SetFillColor","kWhite"]],
	      { "Data_13TeV:__infile__/%(sel)s" : [] }
	      ]
	     
], 
```
Each list has the following fields: `name`, `title`, `list of customization options`, `map with component samples`.  The latter has the format `{ "key" : [list of specific customization options] }`. The `key` format is `<sample_name>[:<input_file>/<input_folder>]`.   

The `template` configuration item determines how each histogram is then read.  
`"template": "histograms/%(sample)s_%(cat)s%(name)s"`  

In this case, for each plot, sample, and category the histogram is read from `<input_file>/<input_folder>/histograms/<sample_name>_<category><histogram_name>`.



 