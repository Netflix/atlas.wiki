> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`a -- `

## Summary

Remove the item on the top of the stack.

## Examples

### `a,b,c,:drop`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>c</td>
<td>b</td>
</tr><tr>
<td>1</td>
<td>b</td>
<td>a</td>
</tr><tr>
<td>2</td>
<td>a</td>
<td></td>
</tr></tbody></table>


### `ERROR:,:drop`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':drop' with stack [], candidates: [a -- ]</td>
</tr></tbody></table>