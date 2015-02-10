**Signature:** `TimeSeriesExpr TimeSeriesExpr -- FilterExpr`

Filter the output based on another expression. For example, only show lines that have
a value greater than 50.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>3</td>
<td>a,b,:eq</td>
<td></td>
</tr><tr>
<td>2</td>
<td>a,b,:eq</td>
<td>a,b,:eq</td>
</tr><tr>
<td>1</td>
<td>:stat-max,50.0,:const,:gt</td>
<td>a,b,:eq,:sum,a,b,:eq,:sum,max,:stat,50.0,:const,:gt,:filter</td>
</tr></tbody></table>