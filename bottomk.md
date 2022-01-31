> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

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

### Filtered Series Summary

A summary of the time series that were not included in the bottom `k` series can be returned
using an alternative helper syntax with an aggregation function. The result will aggregate
every series _not_ included in the filtered result and have an ID of `--others--`. Note 
that if there are fewer than `k` series in the source expression, the `--others--` series
will not be present.

Available filters include:

* `bottomk-others-sum` - The sum of filtered series.
* `bottomk-others-avg` - The average of filtered series.
* `bottomk-others-min` - The minimum of filtered series.
* `bottomk-others-max` - The maximum of filtered series.

E.g.

```
name,sps,:eq,:sum,
(,nf.node,),:by,
avg,2,:bottomk-others-avg
,desc,:order
```
