**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Opposite of [:integral](#integral). Computes the rate of change per step of the input
time series.

**Examples**

```
Expr: a,b,:eq,:sum,:derivative

 In:
    1. a,b,:eq,:sum
Out:
    1. a,b,:eq,:sum,:derivative
```