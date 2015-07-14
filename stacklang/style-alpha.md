## Signature

`TimeSeriesExpr String -- StyleExpr`

## Summary

Set the alpha value for the colors on the line. The value should be a two digit hex number
where `00` is transparent and `ff` is opague. This setting will be ignored if the
[color](style-color) setting is used for the same line.

## Examples

### `name,sps,:eq,:sum,:stack,40,:alpha`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>40</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/825c8ed1.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/ee5cf7c7.png"/></td>
<td></td>
<s/tr></tbody></table>


### `name,sps,:eq,:sum,:stack,f00,:color,40,:alpha`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>40</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d69996d4.png"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/aac6d9cd.png"/></td>
<td></td>
<s/tr></tbody></table>