**Signature:** `TimeSeriesExpr String -- StyleExpr`

Set the line style. The value should be one of `line`, `area`, `stack`, or `vspan`.

**Examples**

```
Expr: a,b,:eq,:sum,(,name,),:by,area,:ls

 In:
    2. a,b,:eq,:sum,(,name,),:by
    1. area
Out:
    1. a,b,:eq,:sum,(,name,),:by,area,:ls
```