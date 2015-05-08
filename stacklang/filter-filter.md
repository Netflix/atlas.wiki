## Signature

`TimeSeriesExpr TimeSeriesExpr -- FilterExpr`

## Summary

Filter the output based on another expression. For example, only show lines that have
a value greater than 50.

## Examples

### `a,b,:eq,:dup,:stat-max,50,:gt,:filter`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/50f58e82.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f1eb9cce.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/fb6c0e2a.png"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/fb6c0e2a.png"/></td>
<s/tr><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/fb6c0e2a.png"/></td>
<td></td>
<s/tr></tbody></table>