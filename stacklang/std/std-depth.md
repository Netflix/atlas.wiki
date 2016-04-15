> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

` -- N`

## Summary

Push the depth of the stack.

Since: 1.5.0

## Examples

### `,:depth`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td>0</td>
<s/tr></tbody></table>


### `a,:depth`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>a</td>
<td>1</td>
<s/tr><tr>
<td>1</td>
<td></td>
<td>a</td>
<s/tr></tbody></table>


### `a,b,:depth`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td>2</td>
<s/tr><tr>
<td>1</td>
<td>a</td>
<td>b</td>
<s/tr><tr>
<td>2</td>
<td></td>
<td>a</td>
<s/tr></tbody></table>