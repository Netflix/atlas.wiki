**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] >= v`.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td>a,b,:ge</td>
</tr><tr>
<td>1</td>
<td>a</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>a</td>
<td>:bangbang: <b>NumberFormatException:</b> For input string: "a"</td>
</tr></tbody></table>