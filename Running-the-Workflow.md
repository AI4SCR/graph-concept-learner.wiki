### Checklist of things that should be done before running the workflow

- [ ] [Set up the environment](https://github.com/AI4SCR/graph-concept-learner/wiki/Setting%E2%80%90up-the-environment)
- [ ] [Set up for cluster execution](https://github.com/AI4SCR/graph-concept-learner/wiki/Cluster-setup) (optional)
- [ ] [Set up the working directory and place the raw data inside it](https://github.com/AI4SCR/graph-concept-learner/wiki/Setup-working-directory-and-data)
- [ ] [Setup the configuration files](https://github.com/AI4SCR/graph-concept-learner/wiki/Configuration-files)

### Running the Workflow
>Depending on the size of the dataset, the type of graphs you are building, the number of models you are testing, and the computational resources you have available this might take from a few hours to essentially the end of times.

First, make sure you are in the workflows directory:
```shell
cd <path_to_local_graph_concept_learner_package>/workflows
```

Then run the workflow with a single command. 
```bash
snakemake -c all pretrain_all // This will prepossess and pretrain
```

TODO: Write instructions for the rest of the workflow. E.g

```bash
snakemake -c 6 get_best_pretrain_models // TODO: must adjust this step/
snakemake -c 6 train_all
```

One can also run specific parts of the workflow individually, which might be useful for debugging. To do so replace `<rule>` in the code below with one of the following.

- Make `SpatialOmics` object: `make_so`
- Filter out ill defined images: `filter_samples`
- Split samples `split_basel_leave_zurich_as_external` | `split_both_cohorts` | `split_zurich_leave_basel_as_external`
- Normalize data: `normalize_all_folds`
- Generates all concept graph datasets.: `gen_all_datasets`
- Attribute graphs: `gen_all_attributed_graphs`
- Pretrains all models: `pretrain_all`
- Train all models: `pretrain_all`

```bash
snakemake <rule>
```

Take a look at the `graph-concept-learner/workflows/rules` for additional rules that might be useful.
