**Signature:** `Query Query -- Query`

Query expression that will match if either sub query matches.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>:false</td>
<td>:false</td>
</tr><tr>
<td>1</td>
<td>:false</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>:true</td>
<td>:true</td>
</tr><tr>
<td>1</td>
<td>:false</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>:false</td>
<td>:true</td>
</tr><tr>
<td>1</td>
<td>:true</td>
<td></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>:true</td>
<td>:true</td>
</tr><tr>
<td>1</td>
<td>:true</td>
<td></td>
</tr></tbody></table>