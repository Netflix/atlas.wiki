**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a addNaN b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: a,b,:eq,42,:add

 In:
    2. a,b,:eq
    1. 42
Out:
    1. a,b,:eq,:sum,42.0,:const,:add
```

```
Expr: a,b,:eq,:sum,a,b,:eq,:max,(,name,),:by,:add

 In:
    2. a,b,:eq,:sum
    1. a,b,:eq,:max,(,name,),:by
Out:
    1. a,b,:eq,:sum,a,b,:eq,:max,(,name,),:by,:add
```