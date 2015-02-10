**Signature:** `k:String vs:List -- Query`

Query expression that matches time series with `vs.contains(tags[k])`.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(b, c, d)</td>
<td>a,(,b,c,d,),:in</td>
</tr><tr>
<td>1</td>
<td>a</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(b)</td>
<td>a,b,:eq</td>
</tr><tr>
<td>1</td>
<td>a</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List()</td>
<td>:false</td>
</tr><tr>
<td>1</td>
<td>a</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':in' with stack [String,String], candidates: [k:String vs:List -- Query]</td>
</tr><tr>
<td>1</td>
<td>a</td>
<td></td>
</tr></tbody></table>