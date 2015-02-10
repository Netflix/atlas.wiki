## Signature

`k:String v:String -- Query`

## Summary

Query expression that matches time series with `tags[k] >= v`.

## Examples

### `a,b,:ge`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td>a</td>
<td></td>
</tr><tr>
<td>1</td>
<td>b</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/9be76c9f.png"/></td>
</tr></tbody></table>


### `ERROR:a,:ge`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>a</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':ge' with stack [String], candidates: [k:String v:String -- Query], [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr]</td>
</tr></tbody></table>