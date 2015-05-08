## Signature

`TimeSeriesExpr TimeSeriesExpr -- FilterExpr`

## Summary

Filter the output based on another expression. For example, only show lines that have
a value greater than 50.

## Examples

### `name,sps,:eq,:sum,(,nf.cluster,),:by,:stat-max,30e3,:gt,:filter`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/33d85dfe.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5c7a91de.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3fb7203b.png"/></td>
<td></td>
<s/tr></tbody></table>