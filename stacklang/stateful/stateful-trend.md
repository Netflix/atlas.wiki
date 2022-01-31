> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature

`TimeSeriesExpr window:Duration -- TimeSeriesExpr`

## Summary

> :warning: **Deprecated:** Use [:rolling-mean](stateful-rolling‐mean) instead.

Computes a moving average over the input window. Until there is at least one sample
for the whole window it will emit `NaN`. If the input line has `NaN` values, then they
will be treated as zeros. Example:

 Input | 2m,:trend | 5m,:trend |
-------|-----------|-----------|
   0   |  NaN      | NaN       |
   1   |  0.5      | NaN       |
  -1   |  0.0      | NaN       |
 NaN   | -0.5      | NaN       |
   0   |  0.0      | 0.0       |
   1   |  0.5      | 0.2       |
   2   |  1.5      | 0.4       |
   1   |  1.5      | 0.8       |
   1   |  1.0      | 1.0       |
   0   |  0.5      | 1.0       |

The window size is specified as a range of time. If the window size is not evenly
divisible by the [step size](Concepts#step-size), then the window size will be rounded
down. So a 5m window with a 2m step would result in a 4m window with two datapoints
per average. A step size larger than the window will result in the trend being a no-op.

## Examples

### `:random,PT5M,:trend`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>PT5M</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/71beddb4.png" alt="71beddb4.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f511ef74.png" alt="f511ef74.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `:random,20m,:trend`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>20m</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/ba7511a6.png" alt="ba7511a6.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f511ef74.png" alt="f511ef74.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>