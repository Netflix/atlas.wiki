> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __data__

## Signature

`TimeSeriesExpr Duration -- TimeSeriesExpr`

## Summary

Shift the time frame to use when fetching the data. This is used to look at a previous
interval as a point of reference, e.g., day-over-day or week-over-week.

## Examples

### `name,sps,:eq,(,name,),:by,1w,:offset`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>1w</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/6018fd85.png" alt="6018fd85.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5c85d12b.png" alt="5c85d12b.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:max,PT1H,:offset`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>PT1H</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/356cc4a3.png" alt="356cc4a3.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/eaac4c17.png" alt="eaac4c17.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>