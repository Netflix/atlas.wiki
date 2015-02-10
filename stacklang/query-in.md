## Signature

`k:String vs:List -- Query`

## Summary

Query expression that matches time series with `vs.contains(tags[k])`.

## Examples

### `a,(,b,c,d,),:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a</td>
<td></td>
</tr><tr>
<td>1</td>
<td>List(b, c, d)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/08833d30.png"/></td>
</tr></tbody></table>


### `a,(,b,),:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a</td>
<td></td>
</tr><tr>
<td>1</td>
<td>List(b)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/2955d7a8.png"/></td>
</tr></tbody></table>


### `a,(,),:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a</td>
<td></td>
</tr><tr>
<td>1</td>
<td>List()</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/7e5ee826.png"/></td>
</tr></tbody></table>


### `ERROR:a,b,:in`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a</td>
<td></td>
</tr><tr>
<td>1</td>
<td>b</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':in' with stack [String,String], candidates: [k:String vs:List -- Query]</td>
</tr></tbody></table>