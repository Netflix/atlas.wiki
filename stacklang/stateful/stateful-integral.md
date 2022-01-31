> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature

`TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Sum the values across the evaluation context. This is typically used to approximate the
distinct number of events that occurred. If the input is non-negative, then each datapoint
for the output line will represent the area under the input line from the start of the
graph to the time for that datapoint. Missing values, `NaN`, will be treated as zeroes.
For example:

 Input | :integral |
-------|-----------|
 0     | 0         |
 1     | 1         |
 -1    | 0         |
 NaN   | 0         |
 0     | 0         |
 1     | 1         |
 2     | 3         |
 1     | 4         |
 1     | 5         |
 0     | 5         |

For a [counter](http://netflix.github.io/spectator/en/latest/intro/counter/), each data
point represents the average rate per second over the step interval. To compute the total
amount incremented, the value first needs to be converted to a rate per step interval.
This conversion can be performed using the [:per-step](math-per‐step) operation.

## Examples

### `1,:integral`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5ba3763a.png" alt="5ba3763a.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `name,requestsPerSecond,:eq,:sum,:per-step,:integral`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0007fa76.png" alt="0007fa76.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/06888537.png" alt="06888537.png" width="286px" height="233px"/></td>
</tr></tbody></table>