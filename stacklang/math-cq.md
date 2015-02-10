**Signature:** `Expr Query -- Expr`

Recursively AND a common query to all queries in an expression.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>app,foo,:eq</td>
<td>a,b,:eq,app,foo,:eq,:and,:sum,42.0,:const,:add,c,d,:eq,app,foo,:eq,:and,:sum,:mul</td>
</tr><tr>
<td>1</td>
<td>a,b,:eq,:sum,42.0,:const,:add,c,d,:eq,:sum,:mul</td>
<td></td>
</tr></tbody></table>