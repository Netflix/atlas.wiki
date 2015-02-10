**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a / b)` where `a`
 and `b` are the corresponding intervals in the input time series. If `b` is 0, then
 NaN will be returned as the value for the interval.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a,b,:eq</td>
<td></td>
</tr><tr>
<td>1</td>
<td>42</td>
<td>a,b,:eq,:sum,42.0,:const,:fdiv</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a,b,:eq,:sum</td>
<td></td>
</tr><tr>
<td>1</td>
<td>a,b,:eq,:max,(,name,),:by</td>
<td>a,b,:eq,:sum,a,b,:eq,:max,(,name,),:by,:fdiv</td>
</tr></tbody></table>