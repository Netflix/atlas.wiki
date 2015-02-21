## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series with `tags[k] =~ /^v/i`.

> :warning: This operation requires a full scan and should be avoided it at all
possible.

## Examples

### `name,DiscoveryStatus_(UP|DOWN),:reic`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>DiscoveryStatus_(UP|DOWN)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a2cb11dc.png"/></td>
<s/tr><tr>
<td>1</td>
<td>name</td>
<td></td>
<s/tr></tbody></table>


### `name,discoverystatus_(Up|Down),:reic`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>discoverystatus_(Up|Down)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d2004f37.png"/></td>
<s/tr><tr>
<td>1</td>
<td>name</td>
<td></td>
<s/tr></tbody></table>


### `ERROR:name,:reic`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':reic' with stack [String], candidates: [k:String v:String -- Query]</td>
<s/tr></tbody></table>