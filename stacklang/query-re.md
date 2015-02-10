**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] =~ /^v/`.

> :warning: Regular expressions without a clear prefix force a full scan and should be
avoided.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td>a,b,:re</td>
</tr><tr>
<td>1</td>
<td>a</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>a</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':re' with stack [String], candidates: [k:String v:String -- Query]</td>
</tr></tbody></table>