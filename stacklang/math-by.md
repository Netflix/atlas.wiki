**Signature:** `TimeSeriesExpr keys:List -- TimeSeriesExpr`

Apply a common group by to all aggregation functions in the expression.

**Examples**

```
Expr: a,b,:eq,:avg,(,a,b,),:by

 In:
    2. a,b,:eq,:sum,a,b,:eq,:count,:div
    1. List(a, b)
Out:
    1. a,b,:eq,:sum,(,a,b,),:by,a,b,:eq,:count,(,a,b,),:by,:div
```