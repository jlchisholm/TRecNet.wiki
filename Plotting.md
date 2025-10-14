TRecNet offers plotting software for comparing true and reconstructed values for all your different models, as well as likelihood-based algorithms. As defined in `source/plotting/Plots/Plots.py`, the types of plots available are:

`PLOT_TYPES = ['TruthReco','CM','Res','ResVsVar','Sys']`

and they are described in [Plot Descriptions](https://github.com/jlchisholm/TRecNet/wiki/Plotting/Plot_Descriptions).

# Plot Config File

* **"save_loc":** Directory where you want to store plots. If directory doesn't exist, it will be created.
* **"config_files_location":** Directory where your plotting config files are stored.
* **"dataset_config":** Path and name of the dataset config file (within the <config_files_location>).
* **"<plot_name>":** <plot_name> can be set to any of the `PLOT_TYPES`. Add one of these blocks for each plot type.
> * **"make_plots":** Whether to make this plot type.
> * **"config":** Path and name of the config file for this plot type (within the <config_files_location>).

# Dataset Config File

# Plot Descriptions
## Histogram of True and Reconstructed Values (`TruthReco`)

## Confusion Matrix (`CM`)

## Resolution/Residual Histogram (`Res`)

## Resolution/Residuals vs. Variable (`ResVsVar`)

## Systematics Histogram (`Sys`)