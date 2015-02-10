**Signature:** `TimeSeriesExpr List -- StyleExpr`

> :warning: **Deprecated**. Use the variant with signature
> `TimeSeriesExpr Duration -- TimeSeriesExpr` instead.

Shift the time frame to use when fetching the data. The expression will be copied for
each shift value in the list.

**Examples**

```
Expr: a,b,:eq,:sum,(,0h,1d,1w,),:offset

 In:
    2. a,b,:eq,:sum
    1. List(0h, 1d, 1w)
Out:
    1. a,b,:eq,:sum,(,0h,1d,1w,),:offset
```