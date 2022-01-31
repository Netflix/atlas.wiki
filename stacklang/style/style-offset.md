> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`TimeSeriesExpr List -- StyleExpr`

## Summary

> :warning: **Deprecated**. Use the [data variant](data-offset) with signature
> `TimeSeriesExpr Duration -- TimeSeriesExpr` instead.

Shift the time frame to use when fetching the data. The expression will be copied for
each shift value in the list.

## Examples

### `name,sps,:eq,:sum,(,0h,1d,1w,),:offset`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(0h, 1d, 1w)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5390474e.png" alt="5390474e.png" width="286px" height="345px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>