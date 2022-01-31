> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature

`TimeSeriesExpr n:Int minNumValues:Int -- TimeSeriesExpr`

## Summary

Mean of the values within a specified window. The mean will only be emitted
if there are at least a minimum number of actual values (not `NaN`) within
the window. Otherwise `NaN` will be emitted for that time period.

 Input | 3,2,:rolling-mean   |
-------|---------------------|
 0     | NaN                 |
 1     | 0.5                 |
 -1    | 0.0                 |
 NaN   | 0.0                 |
 NaN   | NaN                 |
 0     | NaN                 |
 1     | 0.5                 |
 1     | 0.667               |
 1     | 1                   |
 0     | 0.667               |

The window size, `n`, is the number of datapoints to consider including the current
value. There must be at least `minNumValues` non-NaN values within that window before
it will emit a mean. Note that it is based on datapoints, not a specific amount of time.
As a result the number of occurrences will be reduced when transitioning to a larger time
frame that causes consolidation.

Since: 1.6

## Examples

### `name,sps,:eq,:sum,5,3,:rolling-mean`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>3</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/1fd1562f.png" alt="1fd1562f.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>5</td>
<td></td>
</tr><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>