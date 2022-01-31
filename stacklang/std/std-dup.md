> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`a -- a a`

## Summary

Duplicate the item on the top of the stack.

## Examples

### `a,:dup`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>a</td>
<td>a</td>
</tr><tr>
<td>1</td>
<td></td>
<td>a</td>
</tr></tbody></table>


### `a,b,:dup`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td>b</td>
</tr><tr>
<td>1</td>
<td>a</td>
<td>b</td>
</tr><tr>
<td>2</td>
<td></td>
<td>a</td>
</tr></tbody></table>


### `ERROR:,:dup`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':dup' with stack [], candidates: [a -- a a]</td>
</tr></tbody></table>