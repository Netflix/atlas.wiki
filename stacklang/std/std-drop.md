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
<s/tr><tr>
<td>1</td>
<td>b</td>
<td>a</td>
<s/tr><tr>
<td>2</td>
<td>a</td>
<td></td>
<s/tr></tbody></table>


### `ERROR:,:drop`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':drop' with stack [], candidates: [a -- ]</td>
<s/tr></tbody></table>