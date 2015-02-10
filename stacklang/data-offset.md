**Signature:** `TimeSeriesExpr Duration -- TimeSeriesExpr`

Shift the time frame to use when fetching the data. This is used to look at a previous
interval as a point of reference, e.g., day-over-day or week-over-week.

**Examples**

```
Expr: a,b,:eq,(,name,),:by,1w,:offset

 In:
    2. a,b,:eq,:sum,(,name,),:by
    1. 1w
Out:
    1. a,b,:eq,:sum,PT168H,:offset,(,name,),:by,PT168H,:offset
```

```
Expr: a,b,:eq,:max,PT1H,:offset

 In:
    2. a,b,:eq,:max
    1. PT1H
Out:
    1. a,b,:eq,:max,PT1H,:offset
```