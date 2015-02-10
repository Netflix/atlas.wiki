## Signature

`af:AggregateFunction keys:List -- DataExpr`

## Summary

Compute a set of time series matching the query and grouped by the specified keys.

## Examples

### `name,sps,:eq,(,name,),:by`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/1221cd8e.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td>List(name)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3458da70.png"/></td>
</tr></tbody></table>


### `name,sps,:eq,:max,(,nf.cluster,),:by`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/cc897497.png"/></td>
<td></td>
</tr><tr>
<td>1</td>
<td>List(nf.cluster)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f281b9d6.png"/></td>
</tr></tbody></table>


### `name,sps,:eq,nf.cluster,nccp-silverlight,:eq,:and,(,nf.asg,nf.zone,),:by,:by`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5c6234e7.png"/></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':by' with stack [GroupBy], candidates: [af:AggregateFunction keys:List -- DataExpr], [TimeSeriesExpr keys:List -- TimeSeriesExpr]</td>
</tr></tbody></table>