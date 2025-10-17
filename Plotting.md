TRecNet offers plotting software for comparing true and reconstructed values for all your different models, as well as likelihood-based algorithms. All plots are saved in a `plots` directory (which is git-ignored).

Note the terminology here: '(reconstruction) model' refers to a specific method of reconstruction (e.g. KLFitter6, or a specific trained TRecNet model), while 'dataset' refers to a specific set of data (e.g. KLFitter6 with no cuts made to it, or KLFitter6 with a certain cut on the log-likelihood). Furthermore, 'observable' refers to generic quantities (e.g. 'pt'), 'particle' refers to the particle of interest (e.g. 'th'), and 'variable' refers to the combination of a particle and observable (e.g. 'th_pt').

# Plot Config File

The plot config is the main driving force. This is the config that determines what plots to produce, what configurations to use for those plots, and where to save those plots.

* **"save_loc":** Directory where you want to store plots (within `plots/` directory). If directory doesn't exist, it will be created.
* **"config_files_location":** Directory where your plotting config files are stored.
* **"dataset_config":** Path and name of the dataset config file (within the <config_files_location>).
* **"<plot_name>":** <plot_name> can be set to any of the plot types listed in [Plot Descriptions](https://github.com/jlchisholm/TRecNet/wiki/Plotting#plot-descriptions) (e.g. `TruthReco`). Add one of these blocks for each plot type.
> * **"make_plots":** This plot type will be made if set to `true`.
> * **"config":** Path and name of the config file for this plot type (within the <config_files_location>).

# Dataset Config File

The dataset config file establishes everything about the datasets in use, including what to name things, what data files to use, what colours to use, and if any cuts should be made to the data. Note that datasets can be defined here but left out of plotting later if desired. 

**"Test_Data":**

* **"nom_input":** File path and name of the test data file that was used.

**"Models":**

* **"<model_name>"**: Name of the reconstruction model. This will be referenced in other config files. Add one of these blocks for each model you want to define.
> * **"shortname":** Shortened name to be used in plot legends.
> * **"model_id":** Model id (for TRecNet models only).
> * **"nom_input":** Name (including path) of the root file containing the nominal reconstruction results. 
> * **"sysUP_input":** Name (including path) of the root file containing the up systematics reconstruction results (if needed). 
> * **"sysDOWN_input":** Name (including path) of the root file containing the down systematics reconstruction results (if needed). 
> * **"available_variables":** Dictionary of variables that are available in the data files for this model. Add one entry for each particle.
> > * **<particle_name>:** List of observables.
> * **"cuts":** List of cuts to make. Each cut will be treated as a separate dataset. Required to have at least one "cut", but this cut can be null.
> > * **"cut_on":** Exact name of the variable to cut on. Set to `null` for no cut.
> > * **"max":** Maximum value for the cut. Set to `null` for no max cut.
> > * **"min":** Minimum value for the cut. Set to `null` for no min cut.
> > * **"tag":** What to call the cut. Set to "No Cuts" if you don't want to make a cut.
> > * **"color_scheme":** [Matplotlib color](https://matplotlib.org/stable/gallery/color/named_colors.html) for the dataset. The Tableau Palette is recommended.

# Plot Descriptions

Each type of plot that can be made is described below, and includes a visual example. The config file formats for each are also described.

Note that the current available particles and observables that can be plotted (so long as they're available in the datasets) are listed in `sources/plotting/ParticleObservables.py`. If you like to plot something else, it will need to first be defined in this file.

## Plot of Training and Validation Metrics (`TrainValLoss`)

A `TrainValLoss` plot shows the loss metric for training (solid line) and validation (dashed line) as a function of epochs for any number of TRecNet models. If extra metrics were saved during training, plots of these can also be made using this plot type.

https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/TrainValLoss/mae_Loss.png


![loss](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/TrainValLoss/mae_Loss.png)
![mse](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/TrainValLoss/mse_Loss.png)


### TrainValLoss Config

* **"TRecNet_models_to_plot":** List of TRecNet models to make plots for (as named in your dataset config).
* **"loss_metric":** Name of metric that was used to measure loss during training (e.g. `'mae'`).
* **"extra_metrics":** List of any other metrics that were monitored during training (e.g. `['mse']`).


## Histogram of True and Reconstructed Values (`TruthReco`)

A `TruthReco` plot is a distribution of the true values (in black) and the reconstructed values (in the dataset color) for a particular variable for a single dataset, with a ratio of the two plotted underneath.



![TruthReco_KLFcut_th_pt](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/TruthReco/KLFitter6(LL>-52)_TruthReco_Hist_th_pt.png)
![TruthReco_TRN_JPU_th_pt](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/TruthReco/TRecNet%2Bttbar%2BJetPretrainUnfrozen(No%20Cuts)_TruthReco_Hist_th_pt.png)



### TruthReco Config

* **"reco_models_to_plot":** List of reconstruction models to make plots for (as named in your dataset config).
* **"variables":** Dictionary of variables you would like to make plots for. Add one entry for each particle.
> * **<particle_name>:** Dictionary of observables you would like to make plots for, for this particle. Add one entry for each observable.
> > * **<observable_name>:** Name of the observable.
> > > * **"min":** Minimum value.
> > > * **"max":** Maximum value.
> > > * **"nbins":** Number of bins to use.


## Confusion Matrix (`CM`)

A `CM` plot is a binned matrix with true values on the y-axis and reconstructed values on the x-axis, for a particular variable for a single dataset. It is normalized such that each row sums to 100%, and each bin is labelled with the percentage of events in it (with respect to the row).


![CM_KLFcut_th_pt_stats](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/CM/KLFitter6(LL>-52)_Confusion_Matrix(stats_binning)_th_pt.png)
![CM_TRN_JPU_th_pt_stats](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/CM/TRecNet%2Bttbar%2BJetPretrainUnfrozen(No%20Cuts)_Confusion_Matrix(stats_binning)_th_pt.png)


### CM Config

* **"reco_models_to_plot":** List of reconstruction models to make plots for (as named in your dataset config).
* **"even_stats_binning":** Each row will have approximately the same number of truth events if set to `true`.
* **"variables":** Dictionary of variables you would like to make plots for. Add one entry for each particle.
> * **<particle_name>:** Dictionary of observables you would like to make plots for, for this particle. Add one entry for each observable.
> > * **<observable_name>:** Name of the observable.
> > > * **"custom_bins:"** Used when `even_stats_binning=false`.
> > > > * **"min":** Minimum value.
> > > > * **"max":** Maximum value.
> > > > * **"step":** Width of each bin.
> > > > * **"folded_bins":** Will fold in the first and last bins if set to `true` (i.e. any events outside of your bin range are brought into the two outer most bins).
> > > * **"even_stats_bins:"** Used when `even_stats_binning=true`.
> > > > * **"nbins":** Number of bins to use.
> > > > * **"square_bins":** Will make bins square if set to `true` and will make rectangular bins that match the binning if set to `False`.
> > > > * **"folded_bins":** Will fold in the first and last bins if set to `true` (i.e. any events outside of your bin range are brought into the two outer most bins).

## Resolution/Residual Histogram (`Res`)

A `Res` plot is a distribution of the resolution or residuals for a particular variable for a number of datasets. Resolution is defined as (reco-truth)/truth, while residuals are defined as reco-truth. Note that resolution is the default, but residuals are used for any variable that crosses zero, so as to avoid division errors (this is specified per observable in `source/plotting/ParticleObservables.py`).



![Res_th_pt](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/Res/Resolution_th_pt.png)
![Res_th_pt_500](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/Res/Resolution_th_pt(p_T%3E500).png)




### Res Config

* **"reco_models_to_plot":** List of reconstruction models to include (as named in your dataset config).
* **"variables":** Dictionary of variables you would like to make plots for. Add one entry for each particle.
> * **<particle_name>:** Dictionary of observables you would like to make plots for, for this particle. Add one entry for each observable.
> > * **<observable_name>:** Name of the observable.
> > > * **"include_moments":** Will include the mean and standard deviation in the legend if set to `true`.
> > > * **"nbins":** Number of bins to use.
> > > * **"pt_cuts":** List of pt cuts to make (i.e. one plot will be made with each pt cut). You must include at least one "cut". Cuts can either be null (`{}`), make a minimum pt cut (`{"pt_low":<min_pt>}`), make a maximum pt cut (`{"pt_high":<max_pt>}`), or cut to be within a range (`{"pt_low":<min_pt>,"pt_high":<max_pt>}`).

## Resolution/Residuals vs. Variable (`ResVsVar`)

A `ResVsVar` plot has data points of the standard deviation of the resolution/residual of a particular variable as a function of another observable (for the same particle type). These data points are plotted for as many datasets as desired. Resolution is defined as (reco-truth)/truth, while residuals are defined as reco-truth. Note that resolution is the default, but residuals are used for any variable that crosses zero, so as to avoid division errors (this is specified per observable in `source/plotting/ParticleObservables.py`).


![ResVsVar_pt_v_pt_th_stats](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/ResVsVar/pt_Resolution_vs_pt_(stats_binning)_th.png)
![ResVsVar_eta_v_pt_th_stats](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/ResVsVar/eta_Residuals_vs_pt_(stats_binning)_th.png)


### ResVsVar Config

* **"reco_models_to_plot":** List of reconstruction models to include (as named in your dataset config).
* **"even_stats_binning":** Each bin will have approximately the same number of truth events if set to `true`.
* **"variables":** Dictionary of variables you would like to make plots for. Add one entry for each particle.
> * **<particle_name>:** Dictionary of plots you'd like to make, for this particle. Add one entry for each plot.
> > * **"y_obs":** Name of the observable for which the resolution or residual will be calculated.
> > * **"x_obs":** Name of the observable for which the resolution or residual will be a function of.
> > * **"custom_bins":** Specifications for x-axis bins, in the following format: `[<min>,<max>,<bin_width>]`. Used when `even_stats_binning=false`.
> > * **"n_even_stats_bins":** Number of x-axis bins to use. Used when `even_stats_binning=true`.
> > * **"folded_bins":** Will fold in the first and last bins if set to `true` (i.e. any events outside of your bin range are brought into the two outer most bins).



## Systematics Histogram (`Sys`)

A `Sys` plot is a histogram of the fractional uncertainty band for a particular variable for any number of datasets. In each bin, we calculate the fractional uncertainty for up or down systematics as (number of up or down systematic events - number of nominal reconstructed events) / number of nominal events. Then, in each bin, the maximum fractional uncertainty is determined as the maximum of the two fractional uncertainties for that bin (or zero if both are negative) and the minimum fractional uncertainty is determined as the minimum of the two fractional uncertainties for that bin (or zero if both are positive). The dotted black line at zero represents the nominal reconstruction.

_**NOTE: The `Sys` plots are still under inspection, due to confusing behaviour. Use with caution.**_


![Sys_th_pt_stats](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/Sys/Systematics_(stats_binning)_th_pt.png)
![Sys_th_eta_stats](https://github.com/jlchisholm/TRecNet/blob/main/plots/example_plots/th/Sys/Systematics_(stats_binning)_th_eta.png)

### Sys Config

* **"reco_models_to_plot":** List of reconstruction models to include (as named in your dataset config).
* **"even_stats_binning":** Each row will have approximately the same number of truth events if set to `true`.
* **"variables":** Dictionary of variables you would like to make plots for. Add one entry for each particle.
> * **<particle_name>:** Dictionary of observables you would like to make plots for, for this particle. Add one entry for each observable.
> > * **<observable_name>:** Name of the observable.
> > > * **"custom_bins:"** Used when `even_stats_binning=false`.
> > > > * **"min":** Minimum value.
> > > > * **"max":** Maximum value.
> > > > * **"step":** Width of each bin.
> > > > * **"folded_bins":** Will fold in the first and last bins if set to `true` (i.e. any events outside of your bin range are brought into the two outer most bins).
> > > * **"even_stats_bins:"** Used when `even_stats_binning=true`.
> > > > * **"nbins":** Number of bins to use.
> > > > * **"folded_bins":** Will fold in the first and last bins if set to `true` (i.e. any events outside of your bin range are brought into the two outer most bins).
