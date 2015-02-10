**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute the count of all the time series that result from the previous expression.

**Examples**

```
Expr: a,b,:eq,:sum,:count

 In:
    1. a,b,:eq,:sum
Out:
    1. a,b,:eq,:sum,:count
```

```
Expr: a,b,:eq,:max,(,name,),:by,:count

 In:
    1. a,b,:eq,:max,(,name,),:by
Out:
    1. a,b,:eq,:max,(,name,),:by,:count
```