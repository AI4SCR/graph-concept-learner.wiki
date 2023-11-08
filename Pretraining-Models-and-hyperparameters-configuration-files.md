Before training a full GCL model individual GNNs are pretrained. This serves a double purpose; on one hand, we can define a zoo of models-hyperparameter combinations and choose the best-performing ones for our GCL. On the other hand, by saving checkpoints of these models we can train our GCL models with the best performing-pretrained GNN models, and fine-tune them while training the aggregator from scratch. This was shown to improve performance.

To define a zoo of models-hyperparameter combinations all a user needs to do is to specify a `<root>/prediction_tasks/<prediction_task>/normalized_with_<normalize_with>/configs/base_configs/pretrain_models_base_config.yaml`. Here is an example:

```yaml
# Pooling strategy to use to combine the processed node embeddings into a graph-level embedding. (str: {global_add_pool, global_mean_pool, global_max_pool})
# Look at https://pytorch-geometric.readthedocs.io/en/latest/modules/nn.html#pooling-layers for details.
pool:
  - "global_mean_pool"

# GNN model to use. (str: {GCN, SAGE, GAT, GIN})
# There are more models available. Should I consider more?
# Look at https://pytorch-geometric.readthedocs.io/en/latest/modules/nn.html#models for details.
gnn:
  - "PNA"
  - "GIN"

### GNN model parameters ###
# scalar * in_cheannels = hidden_channels = out_channels
# in_channels: the dimension of the initial node feature vectors, derived from the input.
# out_channels: should be the same as the hidden dimensions for our use case, derived from the input.
# scaler: integer that scales the in_cheannels to compute the hidden_channels.
scaler:
  - 1

# Number of hops/neighborhood layers to consider in the GNN model. (int >= 1)
num_layers:
  - 2

# Whether to use dropout or not. (bool)
dropout:
  - False

# Activation function to use within the GNN model. (str: {'ReLU6', 'PReLU', 'SiLU', 'Softmax2d', 'ReLU', 'Hardshrink', 'NonDynamicallyQuantizableLinear', 'SELU', 'swish', 'LeakyReLU', 'CELU', 'GELU', 'RReLU', 'Softplus', 'LogSigmoid', 'GLU', 'ELU', 'Threshold', 'Softmin', 'Hardswish', 'LogSoftmax', 'Sigmoid', 'Hardtanh', 'Tanh', 'Hardsigmoid', 'Module', 'MultiheadAttention', 'Softmax', 'Softshrink', 'Mish', 'Tanhshrink', 'Softsign'})
act:
  - "ReLU"

# Whether to apply the activation is applied before normalization (True), or after (False).
act_first:
  - False

# Normalization function to use within the GNN model. (str: {'GraphSizeNorm', 'BatchNorm', 'GraphNorm', 'PairNorm', 'MeanSubtractionNorm', 'InstanceNorm', 'LayerNorm', 'DiffGroupNorm', 'MessageNorm'})
norm:
  - "BatchNorm"
  - "LayerNorm"

# The Jumping Knowledge mode. If specified, the model will additionally apply a final linear transformation to transform node embeddings to the expected output feature dimensionality. (None, "last", "cat", "max", "lstm").
jk:
  - # None. Must leave the entry empty for it to be read as none when loading this file.

### Classification head parameters ###
# Number of layers in the MLP classifier
num_layers_MLP:
  - 2
  - 4

### Training parameters ###
# Batch size
batch_size:
  - 8

# Learning rate
lr:
  - 0.0001

# Optimizer (str).
# Only Adam and SGD are supported.
optim:
  - "Adam"

# Number of epochs
n_epoch:
  - 100

# Learning rate decay strategy to use.
# For ExponentialLR, the second value in the list corresponds to the gamma parameter.
# For LambdaLR, the second value in the list corresponds to the divisor by which the lr is divided each every x epochs,
# where x is the third value in the list. Only these two strategies are supported.
scheduler:
  - ["ExponentialLR", 0.98]

# Seed. Specifying multiple seeds will result in multiple runs with the same configuration but different initialization.
seed:
  - 1
```

Each field must have at least one non-empty entry (except for `jk` which accepts an empty entry as shown above). The cross product of all options specified is computed (automatically by the workflow) and a config for each combination is generated and stored as `<root>/prediction_tasks/<prediction_task>/normalized_with_<normalize_with>/configs/pretrain_configs/<confgi_id>.yaml`.