**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the absolute value of the input time
series.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0</td>
<td>0.0,:const,:abs</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>64</td>
<td>64.0,:const,:abs</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>-64</td>
<td>-64.0,:const,:abs</td>
</tr></tbody></table>