**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the square root of the value from the
input time series.

**Examples**

```
Expr: 0,:sqrt

 In:
    1. 0
Out:
    1. 0.0,:const,:sqrt
```

```
Expr: 64,:sqrt

 In:
    1. 64
Out:
    1. 64.0,:const,:sqrt
```

```
Expr: -64,:sqrt

 In:
    1. -64
Out:
    1. -64.0,:const,:sqrt
```