**Signature:** `TimeSeriesExpr keys:List -- TimeSeriesExpr`

Apply a common group by to all aggregation functions in the expression.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a,b,:eq,:sum,a,b,:eq,:count,:div</td>
<td></td>
</tr><tr>
<td>1</td>
<td>List(a, b)</td>
<td>a,b,:eq,:sum,(,a,b,),:by,a,b,:eq,:count,(,a,b,),:by,:div</td>
</tr></tbody></table>