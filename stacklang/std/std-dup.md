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
<s/tr><tr>
<td>1</td>
<td></td>
<td>a</td>
<s/tr></tbody></table>


### `a,b,:dup`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td>b</td>
<s/tr><tr>
<td>1</td>
<td>a</td>
<td>b</td>
<s/tr><tr>
<td>2</td>
<td></td>
<td>a</td>
<s/tr></tbody></table>


### `ERROR:,:dup`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':dup' with stack [], candidates: [a -- a a]</td>
<s/tr></tbody></table>