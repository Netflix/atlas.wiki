## Signature

`TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Compute a new time series where each interval has the value `(a addNaN b)` where `a`
 and `b` are the corresponding intervals in the input time series. Sample:

 :add    | 3.0 | 0.0 | 1.0 | 1.0 | NaN |
---------|-----|-----|-----|-----|-----|
 Input 1 | 1.0 | 0.0 | 1.0 | 1.0 | NaN |
 Input 2 | 2.0 | 0.0 | 0.0 | NaN | NaN |

Use the [fadd](math-fadd) operator to get strict floating point behavior.

## Examples

### `name,sps,:eq,42,:add`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>42</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c6bae019.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:add`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/cfa74f11.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f80ba732.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png"/></td>
<td></td>
<s/tr></tbody></table>