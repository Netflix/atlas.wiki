> [[Home]] ▸ [[Stack Language Reference]] ▸ __filter__

## Signature

`TimeSeriesExpr String Integer -- FilterExpr`

## ASL
`<TimeSeriesExp>,[avg|count|max|min|last|total],<k>,:topk`

## Summary

Sorts the time series by the given consolidation/statistic and returns only the 
top `k` series from the full set. For example:

```
name,sps,:eq,:sum,
(,nf.node,),:by,
avg,2,:topk
,desc,:order
```

will return the top 2 `nf.node`s based on the highest _average_ of the `sps` metric over the 
query time range.
