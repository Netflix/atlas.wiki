## Signature

`af:AggregateFunction keys:List -- DataExpr`

## Summary

Compute a set of time series matching the query and grouped by the specified keys.

## Examples

### `name,sps,:eq,(,name,),:by`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/2b59266d.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>List(name)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d5acde30.png"/></td>
<s/tr></tbody></table>


### `name,sps,:eq,:max,(,nf.cluster,),:by`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4fe342d7.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>List(nf.cluster)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0617d558.png"/></td>
<s/tr></tbody></table>


### `name,sps,:eq,nf.cluster,nccp-silverlight,:eq,:and,(,nf.asg,nf.zone,),:by`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/b6eda299.png"/></td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>List(nf.asg, nf.zone)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/1dbc1223.png"/></td>
<s/tr></tbody></table>