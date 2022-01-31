> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`TimeSeriesExpr keys:List -- TimeSeriesExpr`

## Summary

Apply a common group by to all aggregation functions in the expression.

## Examples

### `name,sps,:eq,:avg,(,nf.cluster,),:by`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(nf.cluster)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/24845e14.png" alt="24845e14.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/54bffb04.png" alt="54bffb04.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>