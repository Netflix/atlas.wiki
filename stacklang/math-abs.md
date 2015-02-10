**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the absolute value of the input time
series.

**Examples**

```
Expr: 0,:abs

 In:
    1. 0
Out:
    1. 0.0,:const,:abs
```

```
Expr: 64,:abs

 In:
    1. 64
Out:
    1. 64.0,:const,:abs
```

```
Expr: -64,:abs

 In:
    1. -64
Out:
    1. -64.0,:const,:abs
```