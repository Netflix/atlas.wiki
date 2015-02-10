**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute the sum of all the time series that result from the previous expression.

**Examples**

```
Expr: a,b,:eq,:sum,:sum

 In:
    1. a,b,:eq,:sum
Out:
    1. a,b,:eq,:sum
```

```
Expr: a,b,:eq,:max,(,name,),:by,:sum

 In:
    1. a,b,:eq,:max,(,name,),:by
Out:
    1. a,b,:eq,:max,(,name,),:by,:sum
```