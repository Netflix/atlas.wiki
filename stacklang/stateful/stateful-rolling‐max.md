> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature

`TimeSeriesExpr n:Int -- TimeSeriesExpr`

## Summary

Maximum value within a specified window. This operation can be used in
alerting expressions to find a lower bound for noisy data based on recent
samples. For example:

```
name,sps,:eq,:sum,
:dup,
5,:rolling-max
```

Missing values, `NaN`, will be ignored when computing the min. If all values
within the window are `NaN`, then `NaN` will be emitted. For example:

 Input | 3,:rolling-max   |
-------|------------------|
 0     | 0                |
 1     | 1                |
 -1    | 1                |
 NaN   | 1                |
 0     | 0                |
 1     | 1                |
 1     | 1                |
 1     | 1                |
 1     | 1                |
 0     | 1                |

The window size, `n`, is the number of datapoints to consider including the current
value. Note that it is based on datapoints not a specific amount of time. As a result the
number of occurrences will be reduced when transitioning to a larger time frame that
causes consolidation.

Since: 1.6

## Examples

### `name,sps,:eq,:sum,5,:rolling-max`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>5</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/7fc57dda.png" alt="7fc57dda.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>