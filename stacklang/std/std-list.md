> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`* -- List(*)`

## Summary

Pop all items off the stack and push them as a list.

## Examples

### `a,b,:list`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>b</td>
<td>List(b, a)</td>
</tr><tr>
<td>1</td>
<td>a</td>
<td></td>
</tr></tbody></table>


### `,:list`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td></td>
<td>List()</td>
</tr></tbody></table>