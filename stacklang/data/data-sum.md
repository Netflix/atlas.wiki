> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __data__

## Signature

`Query -- DataExpr`

## Summary

Compute the sum of all the time series that match the query. Sum is the default aggregate
used if a query is specified with no explicit aggregate function.

 Sum     | 3.0 | 4.0 | NaN |
---------|-----|-----|-----|
 Input 1 | 2.0 | 4.0 | NaN |
 Input 2 | 1.0 | NaN | NaN |

To compute sum of multiple time series that result from a [group by](data-by) expression,
refer to [math/:sum](math-sum) instead.

## Examples

### `name,sps,:eq,:sum`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
</tr></tbody></table>