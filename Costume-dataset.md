In case one wants to apply the workflow to a new dataset one needs to add a sub-workflow analogous to  `<path_to_local_graph_concept-learner_package>/graph-concept-learner/workflows/0_make_so_jackson` such that it produced a `<root>/intermediate_data/so.pkl` file (a `SpatialOmics` object) with the specifications described at the in the section bellow. Once created the `<path_to_local_graph_concept-learner_package>/graph-concept-learner/workflows/Snakefile` must be modified such that the correct sub-workflow is loaded. Namely, add the sub-workflow to the Python dictionary in `<path_to_local_graph_concept-learner_package>/graph-concept-learner/workflows/Snakefile`:

```python
import os
import pandas as pd

##### Set up #####
configfile: "./config/main_config.yaml"
include: "rules/make_folder_structure.smk"

# Make sure the dataset exists and a workflow for creating a so object also
supported_datasets = {
    "jackson": "0_make_so_jackson/Snakefile",
    "<name_of_dataset>": "0_make_so_<name_of_dataset>/Snakefile", # <- Subworkflow for new dataset
}
```

Notably, the key in this dictionary must be the name for the last directory in `<root>`.

## `SpatialOmics` object

The `SpatialOmics` class is implemented in ATHENA and allows us to conveniently and efficiently store the data in the same object for downstream preprocessing and graph construction. The relevant attributes of the `SpatialOmics` object that should be filled with the corresponding raw data are the following.

- The `X` attribute, a dictionary where every key-value pair corresponds to the sample id, and a pandas data frame where rows represent cells in the sample, and columns represent markers.
- The `obs` attribute, a dictionary where every key-value pair corresponds to the sample id, and a pandas data frame where rows represent cells in the sample and columns represent additional information about the cells (e.g. location, cell type).
- The `spl` attribute, a pandas data frame containing sample metadata (including the prediction labels for the intended prediction task).
- and `masks`, a nested dictionary supporting different types of segmentation cell masks. Each entry in the outer dictionary corresponds to a type of mask, and each key-value pair in the inner dictionary corresponds to the sample ID and binary numpy array, the mask.