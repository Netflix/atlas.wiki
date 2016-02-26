> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature

`TimeSeriesExpr window:Duration -- TimeSeriesExpr`

## Summary

Moving average.

## Examples

### `:random,PT5M,:trend`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>PT5M</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e1d4874d.png" alt="e1d4874d.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3e4ca351.png" alt="3e4ca351.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>


### `:random,20m,:trend`<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>20m</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/bfd51010.png" alt="bfd51010.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3e4ca351.png" alt="3e4ca351.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>