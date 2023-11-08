Because the graph construction takes a considerable amount of time, it is more practical to first create the graphs and in a second step attribute them. This is especially useful in case one wishes to use cross-validation in which case, the attributes will be normalized separately for each fold leading to graph datasets with different attributes but the same connectivity in the individual graphs.

To attribute graphs the user must specify one config for each subset of attributes on whiches to use. For example:

```yaml
# Type of attributes to add to nodes in the graph. Supported options: "so"
attrs_type: so

# How to attribute the graph?
attrs_params:
  # Add attributes from so.obs[<spl>]?
  from_obs: false
  # If from_obs is true, which columns (specify a list of column names) from so.obs[<spl>] to add as attributes.
  obs_cols:

  # Add attributes from so.X[<spl>]?
  from_X: true
  # If from_X is true, which columns (specify a list of column names) from so.X[<spl>] to add as attributes.
  X_cols:
  - Ir193
  - Yb174
```

In the example above nodes would have two attributes, namely the expression from marker "Ir193" and "Yb174", information which is contained in the (fold-wise-normalized) `so.X[<spl>]`. Alternatively one can use all columns from either `so.obs` or `so.X` by setting `obs_cols: all` and `X_cols: all` respectively.