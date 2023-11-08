## Software
Create a virtual environment with Python 3.8 and activate it. For example:

```bash
conda create -n gcl python=3.8 && conda activate gcl
``` 

Then install the following packages:

```bash
# Varia
pip install einops
pip install ruamel.yaml
pip install mlflow
pip3 install torch
pip install torch_geometric
pip install pre-commit
# pip install ai4scr-athena TODO: Until release this needs to be installed manually
pip install ai4scr-spatial-omics
pip install snakemake
```

If you have GPUs available install this:

```bash
pip install pyg_lib torch_scatter torch_sparse -f https://data.pyg.org/whl/torch-1.12.0+cu117.html
```

Otherwise this:

```bash
pip install pyg_lib torch_scatter torch_sparse torch_cluster torch_spline_conv -f https://data.pyg.org/whl/torch-2.0.0+cpu.html
```

Additionally, this workflow makes use of the `graph-concept-learner` packages that is not available through pip or conda so you need to be installed "manually". Clone this repo.

```bash
git clone <address_to_graph_concept-learner_package>
```
If you want to run things on a cluster, you can scp the repo into your home directory in the remote server.

```bash
cd $HOME
scp -r <path_to_local_graph_concept_learner_package> <path_to_$HOME_in_cluster>
```

Then proceed to install it.

```bash
cd $HOME/graph-concept-learner
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
pip install -e .
pre-commit install # In case you want to make commits and PRs
```

TODO: erase this comment when the repo name is changed `graph-concept-learner`
Note that `graph-concept-learner` also exists as `graph-concept-learner-pub`. You may have to adjust the above and below code correspondingly.

## Additional software
You need to install `q` a CLT that is used to pre-process the Jackson dataset. It is only available through brew or as a zip file. Zip file is the way to go if you want to install it in the cluster where brew is often not available. In your local machine...

```bash
wget https://github.com/harelba/q/archive/refs/tags/v3.1.6.tar.gz
```

Unzip it and then

```bash
scp -r q-3.1.6 <path_to_$HOME_in_cluster>
```

On the other hand, if you will only run things locally (not in the cluster) you can simply

```bash
brew install harelba/q/q
```

> **The rest of the set-up is only for cluster use. Omit in case you want to run things in your local machine.**

## Cluster setup
### Your .bashrc

You can run the workflow either on a cluster setup or on you local machine.
For local runs no further configuration is required except for running the snakemake commands with the `--cores N` flag, where `N` is the number of cores you want to use on your local machine

If you want to run the workflow on a cluster you need to configure the submission of the cluster runs in a profile.
An example profile is provided in `$HOME/graph-concept-learner/workflows/profile`.  Adding the following to your `$HOME/.bashrc` will enable cluster execution:

```bash
export SNAKEMAKE_PROFILE=$HOME/graph-concept-learner/workflows/profile
```

### Adjust the workflow depending on the batch system of your cluster

The workflow supports SLURM and LSF batch systems. Users must specify in `$HOME/graph-concept-learner/workflows/profile/config.yaml` which one will be used.

For LSF in `$HOME/graph-concept-learner/workflows/profile/config.yaml`:

```bash
# Specify custom job submission wrapper
cluster: "../scripts/LSF_cluster_job.py"
```

For SLURM:

```bash
# Specify custom job submission wrapper
cluster: "../scripts/SLURM_cluster_job.py"

# Specify custom job status command wrapper
cluster-status: "../scripts/SLURM_cluster_status.py"
```
