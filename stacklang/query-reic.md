## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series with `tags[k] =~ /^v/i`.

> :warning: This operation requires a full scan and should be avoided it at all
possible.

## Examples

### `a,b,:reic`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a</td>
<td></td>
</tr><tr>
<td>1</td>
<td>b</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5f348097.png"/></td>
</tr></tbody></table>


### `name,sps,:reic`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
</tr><tr>
<td>1</td>
<td>sps</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/6151d3c1.png"/></td>
</tr></tbody></table>


### `ERROR:name,:reic`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':reic' with stack [String], candidates: [k:String v:String -- Query]</td>
</tr></tbody></table>