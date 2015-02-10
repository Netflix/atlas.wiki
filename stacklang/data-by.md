**Signature:** `af:AggregateFunction keys:List -- DataExpr`

Compute a set of time series matching the query and grouped by the specified keys.

**Examples**

```
Expr: a,b,:eq,(,name,),:by

 In:
    2. a,b,:eq
    1. List(name)
Out:
    1. a,b,:eq,:sum,(,name,),:by
```

```
Expr: a,b,:eq,:max,(,name,),:by

 In:
    2. a,b,:eq,:max
    1. List(name)
Out:
    1. a,b,:eq,:max,(,name,),:by
```