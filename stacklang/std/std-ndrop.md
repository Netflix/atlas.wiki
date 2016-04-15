> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`aN ... a0 N -- aN`

## Summary

Remove the top N items on the stack.

Since: 1.5.0

## Examples

### `a,0,:ndrop`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0</td>
<td>a</td>
<s/tr><tr>
<td>1</td>
<td>a</td>
<td></td>
<s/tr></tbody></table>


### `a,b,c,2,:ndrop`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>2</td>
<td>a</td>
<s/tr><tr>
<td>1</td>
<td>c</td>
<td></td>
<s/tr><tr>
<td>2</td>
<td>b</td>
<td></td>
<s/tr><tr>
<td>3</td>
<td>a</td>
<td></td>
<s/tr></tbody></table>


### `a,b,c,4,:ndrop`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>4</td>
<td></td>
<s/tr><tr>
<td>1</td>
<td>c</td>
<td></td>
<s/tr><tr>
<td>2</td>
<td>b</td>
<td></td>
<s/tr><tr>
<td>3</td>
<td>a</td>
<td></td>
<s/tr></tbody></table>


### `ERROR:,:ndrop`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':ndrop' with stack [], candidates: [aN ... a0 N -- aN]</td>
<s/tr></tbody></table>