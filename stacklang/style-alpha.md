**Signature:** `TimeSeriesExpr String -- StyleExpr`

Set the alpha value for the colors on the line. The value should be a two digit hex number
where `00` is transparent and `ff` is opague.

**Examples**

```
Expr: a,b,:eq,:sum,40,:alpha

 In:
    2. a,b,:eq,:sum
    1. 40
Out:
    1. a,b,:eq,:sum,40,:alpha
```