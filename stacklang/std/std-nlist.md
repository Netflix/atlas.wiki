> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`aN ... a0 N -- aN List(aN-1 ... a0)`

## Summary

Create a list with the top N items on the stack.

Since: 1.5.0

## Examples

### `a,0,:nlist`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>0</td>
<td>List()</td>
</tr><tr>
<td>1</td>
<td>a</td>
<td>a</td>
</tr></tbody></table>


### `a,b,c,2,:nlist`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>2</td>
<td>List(b, c)</td>
</tr><tr>
<td>1</td>
<td>c</td>
<td>a</td>
</tr><tr>
<td>2</td>
<td>b</td>
<td></td>
</tr><tr>
<td>3</td>
<td>a</td>
<td></td>
</tr></tbody></table>


### `a,b,c,4,:nlist`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>4</td>
<td>List(a, b, c)</td>
</tr><tr>
<td>1</td>
<td>c</td>
<td></td>
</tr><tr>
<td>2</td>
<td>b</td>
<td></td>
</tr><tr>
<td>3</td>
<td>a</td>
<td></td>
</tr></tbody></table>


### `ERROR:,:nlist`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td>:bangbang: <b>IllegalStateException:</b> no matches for word ':nlist' with stack [], candidates: [aN ... a0 N -- aN List(aN-1 ... a0)]</td>
</tr></tbody></table>