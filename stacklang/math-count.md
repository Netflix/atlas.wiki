**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute the count of all the time series that result from the previous expression.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a,b,:eq,:sum</td>
<td>a,b,:eq,:sum,:count</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a,b,:eq,:max,(,name,),:by</td>
<td>a,b,:eq,:max,(,name,),:by,:count</td>
</tr></tbody></table>