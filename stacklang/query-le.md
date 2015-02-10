**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] <= v`.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a</td>
<td></td>
</tr><tr>
<td>1</td>
<td>b</td>
<td>a,b,:le</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a</td>
<td>:bangbang: <b>NumberFormatException:</b> For input string: "a"</td>
</tr></tbody></table>