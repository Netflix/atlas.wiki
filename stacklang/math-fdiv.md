## Signature

`TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Floating point division operator. Compute a new time series where each interval has the
 value `(a / b)` where `a` and `b` are the corresponding intervals in the input time
 series. If `b` is 0, then NaN will be returned as the value for the interval.

 :fdiv   | 2.0 | NaN | Inf | NaN | NaN |
---------|-----|-----|-----|-----|-----|
 Input 1 | 2.0 | 0.0 | 1.0 | 1.0 | NaN |
 Input 2 | 1.0 | 0.0 | 0.0 | NaN | NaN |

Note in many cases `NaN` will appear in data, e.g., if a node was brought up and started
reporting in the middle of the time window for the graph. Zero divided by zero can also
occur due to lack of activity in some windows. Unless you really need strict floating
point behavior, use the [div](math-div) operator to get behavior more appropriate for
graphs.

## Examples

### `name,sps,:eq,42,:fdiv`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>42</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/be6b7941.png" alt="be6b7941.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fdiv`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/cfa74f11.png" alt="cfa74f11.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/ccb26350.png" alt="ccb26350.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>