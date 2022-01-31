> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`TimeSeriesExpr String -- StyleExpr`

## Summary

Sort the results of an expression in the legend by one of the
[summary statistics](filter-stat) or by the legend text. The default
behavior is to sort by the legend text. This will sort in ascending
order by default, for descending order use [order](style-order).

Since: 1.5

## Examples

### `name,sps,:eq,:sum,(,nf.cluster,),:by,max,:sort`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>max</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f575e83.png" alt="0f575e83.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,(,nf.cluster,),:by,legend,:sort`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>legend</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/3c87fa55.png" alt="3c87fa55.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>