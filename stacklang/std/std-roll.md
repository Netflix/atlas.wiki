> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`aN ... a0 N -- aN-1 ... a0 aN`

## Summary

Rotate an item in the stack and put it on the top.

Since: 1.5.0

## Examples

### `a,0,:roll`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0</td>
<td>a</td>
<s/tr><tr>
<td>1</td>
<td>a</td>
<td></td>
<s/tr></tbody></table>


### `a,b,0,:roll`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0</td>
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


### `a,b,1,:roll`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>1</td>
<td>a</td>
<s/tr><tr>
<td>1</td>
<td>b</td>
<td>b</td>
<s/tr><tr>
<td>2</td>
<td>a</td>
<td></td>
<s/tr></tbody></table>


### `ERROR:a,:roll`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>a</td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':roll' with stack [String], candidates: [aN ... a0 N -- aN-1 ... a0 aN]</td>
<s/tr></tbody></table>