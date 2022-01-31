> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`TimeSeriesExpr String -- StyleExpr`

## Summary

Order to use for [sorting](style-sort) results. Supported values are `asc` and `desc`
for ascending and descending order respectively. Default is `asc`.

Since: 1.5

## Examples

### `name,sps,:eq,:sum,(,nf.cluster,),:by,max,:sort,asc,:order`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>asc</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/2412ab36.png" alt="2412ab36.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0f575e83.png" alt="0f575e83.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,(,nf.cluster,),:by,desc,:order`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>desc</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/426d8ee5.png" alt="426d8ee5.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>