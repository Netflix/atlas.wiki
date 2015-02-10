**Signature:** `a -- `

Remove the item on the top of the stack.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>3</td>
<td>a</td>
<td></td>
</tr><tr>
<td>2</td>
<td>b</td>
<td>a</td>
</tr><tr>
<td>1</td>
<td>c</td>
<td>b</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':drop' with stack [], candidates: [a -- ]</td>
</tr></tbody></table>