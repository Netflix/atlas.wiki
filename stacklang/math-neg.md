**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the negated value of the input time
series.

**Examples**

```
Expr: 0,:neg

 In:
    1. 0
Out:
    1. 0.0,:const,:neg
```

```
Expr: 64,:neg

 In:
    1. 64
Out:
    1. 64.0,:const,:neg
```

```
Expr: -64,:neg

 In:
    1. -64
Out:
    1. -64.0,:const,:neg
```