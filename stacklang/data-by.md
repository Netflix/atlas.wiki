**Signature:** `af:AggregateFunction keys:List -- DataExpr`

Compute a set of time series matching the query and grouped by the specified keys.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(name)</td>
<td>a,b,:eq,:sum,(,name,),:by</td>
</tr><tr>
<td>1</td>
<td>a,b,:eq</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(name)</td>
<td>a,b,:eq,:max,(,name,),:by</td>
</tr><tr>
<td>1</td>
<td>a,b,:eq,:max</td>
<td></td>
</tr></tbody></table>