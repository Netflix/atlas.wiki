> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`a ... b -- ... b a`

## Summary

Rotate the stack so that the item at the bottom is now at the top.

## Examples

### `a,b,c,d,:rot`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>d</td>
<td>a</td>
</tr><tr>
<td>1</td>
<td>c</td>
<td>d</td>
</tr><tr>
<td>2</td>
<td>b</td>
<td>c</td>
</tr><tr>
<td>3</td>
<td>a</td>
<td>b</td>
</tr></tbody></table>