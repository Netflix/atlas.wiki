> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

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

### Filtered Series Summary

A summary of the time series that were not included in the top `k` series can be returned
using an alternative helper syntax with an aggregation function. The result will aggregate
every series _not_ included in the filtered result and have an ID of `--others--`. Note 
that if there are fewer than `k` series in the source expression, the `--others--` series
will not be present.

Available filters include:

* `topk-others-sum` - The sum of filtered series.
* `topk-others-avg` - The average of filtered series.
* `topk-others-min` - The minimum of filtered series.
* `topk-others-max` - The maximum of filtered series.

E.g.

```
name,sps,:eq,:sum,
(,nf.node,),:by,
avg,2,:topk-others-avg
,desc,:order
```
