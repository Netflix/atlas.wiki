> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`TimeSeriesExpr -- TimeSeriesExpr`

## Summary

Compute the count of all the time series that result from the previous expression.
To compute count of all the time series that match a query, refer to
[data/:count](data-count) instead.

## Examples

### `name,sps,:eq,:sum,:count`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/39a10070.png" alt="39a10070.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `name,sps,:eq,:max,(,nf.cluster,),:by,:count`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/714ec7af.png" alt="714ec7af.png" width="286px" height="513px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/80feb478.png" alt="80feb478.png" width="286px" height="233px"/></td>
</tr></tbody></table>