**Signature:** `TimeSeriesExpr n:Int -- TimeSeriesExpr`

Number of occurrences.

**Examples**

```
Expr: a,b,:eq,:sum,5,:rolling-count

 In:
    2. a,b,:eq,:sum
    1. 5
Out:
    1. a,b,:eq,:sum,5,:rolling-count
```