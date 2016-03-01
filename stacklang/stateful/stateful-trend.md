> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature

`TimeSeriesExpr window:Duration -- TimeSeriesExpr`

## Summary

Computes a moving average over the input window. Until there is at least one sample
for the whole window it will emit `NaN`. If the input line has `NaN` values, then they
will be treated as zeros.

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

## Examples

### `:random,PT5M,:trend`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>PT5M</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e1d4874d.png" alt="e1d4874d.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3e4ca351.png" alt="3e4ca351.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `:random,20m,:trend`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>20m</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/bfd51010.png" alt="bfd51010.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3e4ca351.png" alt="3e4ca351.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>