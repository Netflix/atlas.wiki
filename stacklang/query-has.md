## Signature

`k:String -- Query`

## Summary

Query expression that matches time series with `tags.contains(k)`.

## Examples

### `a,:has`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/18da2244.png"/></td>
</tr></tbody></table>


### `name,:has`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>name</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/368a3dbb.png"/></td>
</tr></tbody></table>


### `type,:has`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>type</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/252a29fb.png"/></td>
</tr></tbody></table>


### `ERROR:,:has`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':has' with stack [], candidates: [k:String -- Query]</td>
</tr></tbody></table>