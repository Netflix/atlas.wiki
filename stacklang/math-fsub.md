## Signature

`TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Compute a new time series where each interval has the value `(a - b)` where `a`
 and `b` are the corresponding intervals in the input time series.

## Examples

### `name,sps,:eq,42,:fsub`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>42</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/83d4f096.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fsub`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/cfa74f11.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/cb2789c0.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png"/></td>
<td></td>
<s/tr></tbody></table>