> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`GroupBy -- TimeSeriesExpr`

## Summary

Compute the standard deviation for the results of a [group by](data-by). If the
underlying data is for a timer or distribution summary, then [dist-stddev](math-dist‐stddev)
is likely a better choice.

Since: 1.6

## Examples

### `name,sps,:eq,(,nf.cluster,),:by,:stddev`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/4d3f192a.png" alt="4d3f192a.png" width="286px" height="233px"/></td>
</tr></tbody></table>