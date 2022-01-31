> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature


```
TimeSeriesExpr -- TimeSeriesExpr
```
     

## Summary

Helper for computing DES using settings to slowly adjust to the input line. See
[recommended values](DES#recommended-values) for more information. For most use-cases
the sliding DES variant [:sdes-slower](stateful-sdes‐slower) should be used instead.

## Examples

### `42,:des-slower`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>42</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d354f3fa.png" alt="d354f3fa.png" width="286px" height="233px"/></td>
</tr></tbody></table>