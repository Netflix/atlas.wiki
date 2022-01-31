> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`items:List f:List -- f(items[0]) ... f(items[N])`

## Summary

For each item in a list push it on the stack and apply a function.

## Examples

### `(,a,b,),(,:dup,),:each`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(:dup)</td>
<td>a</td>
</tr><tr>
<td>1</td>
<td>List(a, b)</td>
<td>a</td>
</tr><tr>
<td>2</td>
<td></td>
<td>b</td>
</tr><tr>
<td>3</td>
<td></td>
<td>b</td>
</tr></tbody></table>