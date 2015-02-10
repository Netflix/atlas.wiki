## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series with `tags[k] =~ /^v/`.

> :warning: Regular expressions without a clear prefix force a full scan and should be
avoided.

## Examples

### `name,DiscoveryStatus_(UP|DOWN),:re`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>DiscoveryStatus_(UP|DOWN)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/23a5a91c.png"/></td>
<s/tr></tbody></table>


### `name,discoverystatus_(Up|Down),:re`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>discoverystatus_(Up|Down)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/7f004b9a.png"/></td>
<s/tr></tbody></table>


### `ERROR:name,:re`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':re' with stack [String], candidates: [k:String v:String -- Query]</td>
<s/tr></tbody></table>