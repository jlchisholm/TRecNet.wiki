# Main Block

* **"data":** File path and name of the training data file you want to use.
* **"xmaxmean":** File path and name of the xmaxmean file that goes with that training data.
* **"ymaxmean":** File path and name of the ymaxmean file that goes with that training data.
* **"split":** List of percentages that add up to 100. The first percentage is the amount for training, the second is the amount for validation, and the third is the amount for testing. Note that the first two should add up to whatever percentage of data went into the training file, and the third should be the same percentage of data that went into the test file.
* **"njets":** Number of jets that the model will take as input.
* **"max_epochs":** Maximum number of epochs to train on.
* **"patience":** The maximum number of epochs where no validation loss improvement is accepted (i.e. if patience=8, training will stop when 8 epochs in a row have shown no reduction in validation loss.)
* **"initial_lr":** Initial learning rate for the polynomial decay learning rate.
* **"final_lr_div":** Number by which to divide the initial learning rate to get the final learning rate.
* **"lr_power":** Power of the learning rate.
* **"lr_decay_step":** Decay step of the learning rate.
* **"batch_size":** Batch size.

# Mode Specific Blocks

## Create Block

This block is used for creating and training new models.

* **"add_ttbar":** Whether or not to add $t\bar{t}$ system observables to the output.
* **"b_mode":** How to classify the truth b quarks (from ttbar decay) when training a ttbb model (use either "bbar" to classify based on charge, or "b1b2" to classify based on momentum).
* **"pretrained_jet_classifier":** File path and name of the trained jet classifier model (if needed).
* **"pretrained_bb_classifier":** File path and name of the trained extra b-jet classifier model (if needed).

## Unfreeze Block

This block is used for unfreezing and fine-tuning a model that had been trained with a frozen pre-trained classifier.

* **"frozen_model":** File path and name of the trained (frozen) model.

## Hypertune Block

This block is used for hyper tuning a model.

* **"tuner":** Which tuner to use (currently works with "Hyperband" or "BayesianOptimization".)
* **"hyperparams":** Here you will include the hyperparameter values you want to explore for "initial_lr", "final_lr_div", "lr_decay_step", "lr_power", and "batch_size", which are defined the same as above. See the example training config file for how possible ways to include these.
