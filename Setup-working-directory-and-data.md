## Main configuration file
`<your_path>/graph-concept-learner/workflows/config/main_config.yaml` is the main configuration file for the workflow. It looks like this:

```yaml
# Config file defining the location of the data and other information. No / at the end of the path.
root: "<local_path>/jackson"

# Prediction target. Must be a column present in the so.spl data frame.
prediction_target: "ERStatus"

# Normalization strategy to be used. Supported options: "min_max", "standard" or "None" (no normalization).
normalize_with: "min_max"

# Splitting strategy to be used (e.g. test and train/validation).
# Supported options: "both_cohorts", "split_zurich_leave_basel_as_external" or "split_basel_leave_zurich_as_external"
split_how: "split_basel_leave_zurich_as_external"

# Number of cross-validation folds to use
n_folds: 3

# Number of seeds to use. Must be an integer greater or equal to 1. Values greater than 1 will result in multiple training runs with the same configuration but different initializations.
n_seeds: 2

# Define metrics that should be used to save checkpoints. Supported options are: balanced_accuracy, weighted_f1_score, weighted_recall, weighted_precision, loss.
follow_this_metrics:
  - "balanced_accuracy"
  - "weighted_f1_score"

# Log frequency. The metrics will be logged into mlflow every n epochs.
log_frequency: 1

# Log the mlflow experiments to a remote server or in the local file system? (False = local, True = remote)
mlflow_on_remote_server: False
```

This configuration shown above is an example for th Jackson dataset on a ER-status prediction task. All the inputs, outputs, and intermediate files will be created inside the `root` folder specified here. You can find descriptions of the other fields in the example config above.

Several design choices are defined here and therefore users must modify this file according to their needs before proceeding. Notably you should already know:

1. the prediction target/task
2. how you want to split the data (into different cohorts) and how many cross-validation splits you wish to create.
3. the normalization strategy you which to use for the raw data
4. what metrics are you interested in (checkpoints will be saved according to these metrics) and how often you wish to log them
5. weather you will be logging to a remote server or locally

Once determined you can run the following command:

```bash
cd <your_path>/graph-concept-learner/workflows
snakemake -c 1 make_folder_structure
```

This will create the following folder structure with some example config files that must be adapted according to the user's needs. Folders names enclosed in `<>` represent fields that are specified in the `main_config.yaml`.

```bash
.
└── <root>
    ├── raw_data
    │   ├── unzipped
    │   └── zipped
    └── prediction_tasks
        └── <prediction_task>
            └── normalized_with_<normalize_with>
                └── configs
                    ├── attribute_configs
                    │   └── all_X_cols.yaml
                    ├── base_configs
                    │   ├── pretrain_models_base_config.yaml
                    │   └── train_models_base_config.yaml
                    ├── concept_configs
                    │   ├── concept_1_radius.yaml
                    │   └── concept_2_knn.yaml
                    └── pretrain_model_configs
                        ├── model_1.yaml
                        └── model_2.yaml
```

The default config files provide the user with an easy way to get started, however depending on the dataset that will be used the `concept_configs` might not be compatible. Therefore they do not provide a fail safe minimal working example. For the Jackson dataset they are in deed a minimal working example.

## The data

> The workflow takes care of gathering the raw data into a single object with all of the relevant information for GCL training and selection. In other words, given a raw spatial omics dataset a `SpatialOmics` object can be produced using the workflow. Since each dataset will be distributed differently (the data will be located in different folders and files with different names), this part of the workflow will be different for every dataset one wishes to use. As of now, we provide a sub-workflow for gathering data from the Jackson dataset.

Download the Jackson dataset from [here](https://zenodo.org/records/4607374) (all five files shown below). Unzip it and place the contents in `<root>/raw_data/zipped/`. The folder structure should look like this:

```bash
<root>/raw_data/zipped/
.
├── OMEandSingleCellMasks.zip
├── SingleCell_and_Metadata.zip
├── TumorStroma_masks.zip
├── singlecell_cluster_labels.zip
└── singlecell_locations.zip

```

All you need to do is place the data into the `<root>/raw_data/zipped/` directory. The workflow will then take care of unzipping the data (and placing it into the `<root>/raw_data/unzipped/` directory), and gathering it into a `SpatialOmics` object which will be placed in a folder that will be created by the workflow (`<root>/intermediate_data/so.pkl`).

> If you wish to use a different dataset see the [Costume dataset](https://github.com/AI4SCR/graph-concept-learner/wiki/Costume-dataset) page