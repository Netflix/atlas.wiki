> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`* a b -- b * a`

## Summary

Rotate the stack so that the item at the top is now at the bottom.

## Examples

### `a,b,c,d,:-rot`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>d</td>
<td>c</td>
</tr><tr>
<td>1</td>
<td>c</td>
<td>b</td>
</tr><tr>
<td>2</td>
<td>b</td>
<td>a</td>
</tr><tr>
<td>3</td>
<td>a</td>
<td>d</td>
</tr></tbody></table>