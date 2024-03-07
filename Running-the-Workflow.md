### Checklist of things that should be done before running the workflow

- [ ] [Set up the environment](https://github.com/AI4SCR/graph-concept-learner/wiki/Setting%E2%80%90up-the-environment)
- [ ] [Set up for cluster execution](https://github.com/AI4SCR/graph-concept-learner/wiki/Cluster-setup) (optional)
- [ ] [Set up the working directory and place the raw data inside it](https://github.com/AI4SCR/graph-concept-learner/wiki/Setup-working-directory-and-data)
- [ ] [Setup the configuration files](https://github.com/AI4SCR/graph-concept-learner/wiki/Configuration-files)

### Running the Workflow
>Depending on the size of the dataset, the type of graphs you are building, the number of models you are testing, and the computational resources you have available this might take from a few hours to essentially the end of times.

1. First, make sure you are in the workflows directory:
```shell
cd <path_to_local_graph_concept_learner_package>/workflows
```

2. Now, let's generate all of the pretrain and train configuration files
> Replace `n` in the command below with the number of cores you wish to assign to the execution of the rule. When running in the cluster `-c n` can be omitted altogether. 
```shell
snakemake -c n gen_pretrain_configs gen_train_configs
```

3. Now we are all set. We can run the workflow with a single command. 
```bash
snakemake -c n train_all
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
snakemake -c n <rule>
```

Take a look at the `graph-concept-learner/workflows/rules` for additional rules that might be useful.
