> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`TimeSeriesExpr String -- StyleExpr`

## Summary

Restrict the output to the first `N` lines from the input expression. The lines will be
chosen in order based on the [sort](style-sort) and [order](style-order) used.

Since: 1.6

## Examples

### `name,sps,:eq,:sum,(,nf.cluster,),:by,3,:limit`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>3</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/bbe6a010.png" alt="bbe6a010.png" width="286px" height="345px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,(,nf.cluster,),:by,max,:sort,desc,:order,2,:limit`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a202d8c5.png" alt="a202d8c5.png" width="286px" height="289px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/47ea8fb2.png" alt="47ea8fb2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>