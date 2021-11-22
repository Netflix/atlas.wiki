> [[Home]] ▸ [[Stack Language Reference]] ▸ __filter__

## Signature

`TimeSeriesExpr String Integer -- FilterExpr`

## ASL
`<TimeSeriesExp>,[avg|count|max|min|last|total],<k>,:bottomk`

## Summary

Sorts the time series by the given consolidation/statistic and returns only the 
bottom `k` series from the full set. For example:

```
name,sps,:eq,:sum,
(,nf.node,),:by,
avg,2,:bottomk
,desc,:order
```

will return the bottom 2 `nf.node`s based on the lowest _average_ of the `sps` metric over the 
query time range.
