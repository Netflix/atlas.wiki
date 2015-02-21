## Signature

`k:String vs:List -- Query`

## Summary

Query expression that matches time series with `vs.contains(tags[k])`.

## Examples

### `name,(,sps,),:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>List(sps)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png"/></td>
<s/tr></tbody></table>


### `name,(,requestsPerSecond,sps,),:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>List(requestsPerSecond, sps)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/96c978ae.png"/></td>
<s/tr></tbody></table>


### `name,(,),:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>List()</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f71807e.png"/></td>
<s/tr></tbody></table>


### `ERROR:name,sps,:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>sps</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':in' with stack [String,String], candidates: [k:String vs:List -- Query]</td>
<s/tr></tbody></table>