## Signature

`k:String vs:List -- Query`

## Summary

Query expression that matches time series with `vs.contains(tags[k])`.

## Examples

### `name,(,sps,),:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
</tr><tr>
<td>1</td>
<td>List(sps)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/1221cd8e.png"/></td>
</tr></tbody></table>


### `name,(,requestsPerSecond,sps,),:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
</tr><tr>
<td>1</td>
<td>List(requestsPerSecond, sps)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/9572907d.png"/></td>
</tr></tbody></table>


### `name,(,),:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
</tr><tr>
<td>1</td>
<td>List()</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/7e5ee826.png"/></td>
</tr></tbody></table>


### `ERROR:name,sps,:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>name</td>
<td></td>
</tr><tr>
<td>1</td>
<td>sps</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':in' with stack [String,String], candidates: [k:String vs:List -- Query]</td>
</tr></tbody></table>