Similar to the way we specified `pretrain_models_base_config.yaml` we must specify a `<root>/prediction_tasks/<prediction_task>/normalized_with_<normalize_with>/configs/base_configs/train_models_base_config.yaml`. The cross product of all options specified will be computed (automatically by the workflow) generating a config file for each model-hyperparameter combination to be trained. Here is an example base config file.

TODO: Update this...
```yaml
### Training parameters ###
# Batch size
batch_size:
  - 8

# Learning rate for the aggregator
agg_lr:
  - 0.0001

# Learning rate for the concept gnn's
gnns_lr:
  - 0.00001

# Optimizer (str).
# Only Adam and SGD are supported.
optim:
  - "Adam"

# Number of epochs
n_epoch:
  - 200

# Learning rate decay strategy to use.
# For ExponentialLR, the second value in the list corresponds to the gamma parameter.
# For LambdaLR, the second value in the list corresponds to the divisor by which the lr is divided each every x epochs,
# where x is the third value in the list. Only these two strategies are supported.
scheduler:
  - ["ExponentialLR", 0.98]

# Seed. Specifying multiple seeds will result in multiple runs with the same configuration but different initialization.
seed:
  - 1

### Agregator parameters ###
# Type of aggregator. str: (transformer, concat, linear)
aggregator:
  - "transformer"

# Number of layers in the final mlp classifier
mlp_num_layers:
  - 2

# String representation of the activation function to use in the final mlp classifier. str (relu, tanh)
mlp_act_key:
  - "relu"

### Parameters for transformer ###
# If aggregator != "transformer" then these are ignored
# Number or MultiHeadAttention heads.
n_heads:
  - 8

# Number of staked TransformerEncoderLayer stacked.
depth:
  - 1
  - 2

# Define a scalar that computes the dimension of the feedforward network model, s.t.
# scaler * output_graph_embedding = dim_feedforward
scaler:
  - 4
  - 8
```

Once all of the inputs are set, we are ready to run the workflow.