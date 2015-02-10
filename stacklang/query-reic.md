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


### `name,DiscoveryStatus_.*_UP,:reic`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
</tr><tr>
<td>1</td>
<td>DiscoveryStatus_.*_UP</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/b397f12f.png"/></td>
</tr></tbody></table>


### `name,discoverystatus_.*_up,:reic`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
</tr><tr>
<td>1</td>
<td>discoverystatus_.*_up</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/732d00bc.png"/></td>
</tr></tbody></table>


### `ERROR:name,:reic`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':reic' with stack [String], candidates: [k:String v:String -- Query]</td>
</tr></tbody></table>