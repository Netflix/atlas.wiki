> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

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
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/fe5a3a37.png" alt="fe5a3a37.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/06a2b8f1.png" alt="06a2b8f1.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
</tr></tbody></table>