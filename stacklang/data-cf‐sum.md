**Signature:** `AggregateFunction -- DataExpr`

Consolidate using the sum of the primary datapoints.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a,b,:eq</td>
<td>a,b,:eq,:sum,:cf-sum</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a,b,:eq,:min</td>
<td>a,b,:eq,:min,:cf-sum</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a,b,:eq,:max</td>
<td>a,b,:eq,:max,:cf-sum</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a,b,:eq,:sum</td>
<td>a,b,:eq,:sum,:cf-sum</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a,b,:eq,:count</td>
<td>a,b,:eq,:count,:cf-sum</td>
</tr></tbody></table>