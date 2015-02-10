**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a / b)` where `a`
 and `b` are the corresponding intervals in the input time series. If `b` is 0, then
 NaN will be returned as the value for the interval.

**Examples**

```
Expr: a,b,:eq,42,:fdiv

 In:
    2. a,b,:eq
    1. 42
Out:
    1. a,b,:eq,:sum,42.0,:const,:fdiv
```

```
Expr: a,b,:eq,:sum,a,b,:eq,:max,(,name,),:by,:fdiv

 In:
    2. a,b,:eq,:sum
    1. a,b,:eq,:max,(,name,),:by
Out:
    1. a,b,:eq,:sum,a,b,:eq,:max,(,name,),:by,:fdiv
```