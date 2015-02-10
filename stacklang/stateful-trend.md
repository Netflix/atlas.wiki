**Signature:** `TimeSeriesExpr window:Duration -- TimeSeriesExpr`

Moving average.

**Examples**

```
Expr: a,b,:eq,:sum,PT5M,:trend

 In:
    2. a,b,:eq,:sum
    1. PT5M
Out:
    1. a,b,:eq,:sum,PT5M,:trend
```

```
Expr: a,b,:eq,:sum,5m,:trend

 In:
    2. a,b,:eq,:sum
    1. 5m
Out:
    1. a,b,:eq,:sum,PT5M,:trend
```