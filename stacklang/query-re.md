## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series with `tags[k] =~ /^v/`.

> :warning: Regular expressions without a clear prefix force a full scan and should be
avoided.

## Examples

### `a,b,:re`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a</td>
<td></td>
</tr><tr>
<td>1</td>
<td>b</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3ab95fb9.png"/></td>
</tr></tbody></table>


### `name,DiscoveryStatus_.*_UP,:re`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
</tr><tr>
<td>1</td>
<td>DiscoveryStatus_.*_UP</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e05fb037.png"/></td>
</tr></tbody></table>


### `name,discoverystatus_.*_up,:re`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
</tr><tr>
<td>1</td>
<td>discoverystatus_.*_up</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/bf90c993.png"/></td>
</tr></tbody></table>


### `ERROR:name,:re`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':re' with stack [String], candidates: [k:String v:String -- Query]</td>
</tr></tbody></table>