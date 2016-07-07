> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature


```
TimeSeriesExpr -- StyleExpr
```
     

## Summary

Change the line style to be a vertical span. In this mode any non-zero datapoints on the
line will be shown as a span. This is frequently used to visualize when an alert would
have fired.

See the [line style examples](Line-Styles) page for more information.

## Examples

### `name,sps,:eq,:sum,:dup,200e3,:gt,:vspan`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c7d794e5.png" alt="c7d794e5.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/06a2b8f1.png" alt="06a2b8f1.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>