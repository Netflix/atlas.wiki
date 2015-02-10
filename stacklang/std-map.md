**Signature:** `items:List f:List -- List(f(items[0]) ... f(items[N]))`

Create a new list by applying a function to all elements of a list.

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>List(a%s, b%s)</td>
<td></td>
</tr><tr>
<td>1</td>
<td>List((, .netflix.com, ), :format)</td>
<td>List(a.netflix.com, b.netflix.com)</td>
</tr></tbody></table>