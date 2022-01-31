> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __filter__

## Signature

`TimeSeriesExpr TimeSeriesExpr -- FilterExpr`

## Summary

Filter the output based on another expression. For example, only show lines that have
a value greater than 50.

## Examples

### `name,sps,:eq,:sum,(,nf.cluster,),:by,:stat-max,30e3,:gt,:filter`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e9c3b40e.png" alt="e9c3b40e.png" width="286px" height="177px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/1020c20c.png" alt="1020c20c.png" width="286px" height="194px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>