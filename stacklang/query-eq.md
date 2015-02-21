## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series with `tags[k] == v`.

## Examples

### `a,b,:eq`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/1088ef7b.png"/></td>
<s/tr><tr>
<td>1</td>
<td>a</td>
<td></td>
<s/tr></tbody></table>


### `nf.node,silverlight-003e,:eq`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>silverlight-003e</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e541efab.png"/></td>
<s/tr><tr>
<td>1</td>
<td>nf.node</td>
<td></td>
<s/tr></tbody></table>


### `ERROR:name,:eq`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':eq' with stack [String], candidates: [k:String v:String -- Query]</td>
<s/tr></tbody></table>