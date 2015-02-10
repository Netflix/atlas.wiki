**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a subtractNaN b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>42</td>
<td>a,b,:eq,:sum,42.0,:const,:sub</td>
</tr><tr>
<td>1</td>
<td>a,b,:eq</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>a,b,:eq,:max,(,name,),:by</td>
<td>a,b,:eq,:sum,a,b,:eq,:max,(,name,),:by,:sub</td>
</tr><tr>
<td>1</td>
<td>a,b,:eq,:sum</td>
<td></td>
</tr></tbody></table>