**Signature:** `k:String -- Query`

Query expression that matches time series with `tags.contains(k)`.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a</td>
<td>a,:has</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':has' with stack [], candidates: [k:String -- Query]</td>
</tr></tbody></table>