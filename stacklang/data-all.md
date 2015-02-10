**Signature:** `Query -- DataExpr`

Fetch all time series that match the query.

> :warning: This operation is primarily intended for debugging and can have strange
behaviour when used with rollups. Most users should use [:by](#by) instead.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a,b,:eq</td>
<td>a,b,:eq,:all</td>
</tr></tbody></table>