> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Compute a new time series where each interval has the value `(a AND b)` where `a`
 and `b` are the corresponding intervals in the input time series.

## Examples

### `name,sps,:eq,42,:and`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>42</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/df53c021.png" alt="df53c021.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:and`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/cfa74f11.png" alt="cfa74f11.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/aebf974a.png" alt="aebf974a.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>