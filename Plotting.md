TRecNet offers plotting software for comparing true and reconstructed values for all your different models, as well as likelihood-based algorithms.

# Plot Config File

The plot config is the main driving force. This is the config that determines what plots to produce, what configurations to use for those plots, and where to save those plots.

* **"save_loc":** Directory where you want to store plots. If directory doesn't exist, it will be created.
* **"config_files_location":** Directory where your plotting config files are stored.
* **"dataset_config":** Path and name of the dataset config file (within the <config_files_location>).
* **"<plot_name>":** <plot_name> can be set to any of the plot types listed in [Plot Descriptions](https://github.com/jlchisholm/TRecNet/wiki/Plotting#plot-descriptions) (e.g. `TruthReco`). Add one of these blocks for each plot type.
> * **"make_plots":** Whether to make this plot type.
> * **"config":** Path and name of the config file for this plot type (within the <config_files_location>).

# Dataset Config File

The dataset config file establishes everything about the datasets in use, including what to name things, what data files to use, what colours to use, and if any cuts should be made to the data. Note that datasets can be defined here but left out of plotting later if desired.

## Test Data Block

* **"nom_input":** File path and name of the test data file that was used.

## Models Block

* **"<model_name>"**: Name of the reconstruction model. This will be referenced in other config files. Add one of these blocks for each model you want to define.
> * **"shortname":** Shortened name to be used in plot legends.
> * **"model_id":** Model id (for TRecNet models only).
> * **"nom_input":** Name (including path) of the root file containing the nominal reconstruction results. 
> * **"sysUP_input":** Name (including path) of the root file containing the up systematics reconstruction results (if needed). 
> * **"sysDOWN_input":** Name (including path) of the root file containing the down systematics reconstruction results (if needed). 
> * **"cuts":** List of cuts to make. Each cut will be treated as a separate dataset. Required to have at least one "cut", but this cut can be null.
> > * **"cut_on":** Exact name of the variable to cut on. Set to `null` for no cut.
> > * **"max":** Maximum value for the cut. Set to `null` for no max cut.
> > * **"min":** Minimum value for the cut. Set to `null` for no min cut.
> > * **"tag":** What to call the cut. Set to "No Cuts" if you don't want to make a cut.
> > * **"color_scheme":** [Matplotlib color](https://matplotlib.org/stable/gallery/color/named_colors.html) for the dataset. The Tableau Palette is recommended.

# Plot Descriptions
## Histogram of True and Reconstructed Values (`TruthReco`)

## Confusion Matrix (`CM`)

## Resolution/Residual Histogram (`Res`)

## Resolution/Residuals vs. Variable (`ResVsVar`)

## Systematics Histogram (`Sys`)