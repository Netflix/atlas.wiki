**Signature:** `Query Query -- Query`

Query expression that will match iff both sub queries match.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>:false</td>
<td></td>
</tr><tr>
<td>1</td>
<td>:false</td>
<td>:false</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>:false</td>
<td></td>
</tr><tr>
<td>1</td>
<td>:true</td>
<td>:false</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>:true</td>
<td></td>
</tr><tr>
<td>1</td>
<td>:false</td>
<td>:false</td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>:true</td>
<td></td>
</tr><tr>
<td>1</td>
<td>:true</td>
<td>:true</td>
</tr></tbody></table>