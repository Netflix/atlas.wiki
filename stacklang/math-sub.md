## Signature

`TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Compute a new time series where each interval has the value `(a subtractNaN b)` where `a`
 and `b` are the corresponding intervals in the input time series.

## Examples

### `name,sps,:eq,42,:sub`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>42</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/81589701.png"/></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:sub`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/cfa74f11.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8457f526.png"/></td>
<s/tr></tbody></table>