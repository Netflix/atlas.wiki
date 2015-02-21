## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series with `tags[k] <= v`.

## Examples

### `a,b,:le`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>b</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/80abe243.png"/></td>
<s/tr></tbody></table>


### `nf.node,silverlight-003e,:le`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>nf.node</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>silverlight-003e</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/613498ae.png"/></td>
<s/tr></tbody></table>


### `ERROR:name,:le`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>name</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':le' with stack [String], candidates: [k:String v:String -- Query], [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr]</td>
<s/tr></tbody></table>