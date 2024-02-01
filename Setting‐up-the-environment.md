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
pip install git+https://github.com/AI4SCR/ATHENA.git  # TODO: Until release this needs to be installed like this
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
git clone git@github.com:AI4SCR/graph-concept-learner.git
```

Then proceed to install it.

```bash
cd $HOME/graph-concept-learner
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
pip install -e .
pre-commit install # In case you want to make commits and PRs
```

## Additional software
You need to install `q` a CLT that is used to pre-process the Jackson dataset. It is only available through brew or as a zip file. The zip file is the way to go if you want to install it in the cluster (see [Cluster setup page](https://github.com/AI4SCR/graph-concept-learner/wiki/Cluster-setup)) where `brew` is often not available. 

### Installing `q` in the cluster
In your local machine...

```bash
wget https://github.com/harelba/q/archive/refs/tags/v3.1.6.tar.gz
```

Unzip it and then

```bash
scp -r q-3.1.6 <path_to_$HOME_in_cluster>
```

### Installing `q` locally
On the other hand, if you will only run things locally (not in the cluster) you can simply

```bash
brew install harelba/q/q
```
