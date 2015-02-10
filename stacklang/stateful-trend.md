**Signature:** `TimeSeriesExpr window:Duration -- TimeSeriesExpr`

Moving average.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>PT5M</td>
<td>a,b,:eq,:sum,PT5M,:trend</td>
</tr><tr>
<td>1</td>
<td>a,b,:eq,:sum</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>5m</td>
<td>a,b,:eq,:sum,PT5M,:trend</td>
</tr><tr>
<td>1</td>
<td>a,b,:eq,:sum</td>
<td></td>
</tr></tbody></table>