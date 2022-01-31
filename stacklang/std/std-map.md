> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`items:List f:List -- List(f(items[0]) ... f(items[N]))`

## Summary

Create a new list by applying a function to all elements of a list.

## Examples

### `(,a%s,b%s,),(,(,.netflix.com,),:format,),:map`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List((, .netflix.com, ), :format)</td>
<td>List(a.netflix.com, b.netflix.com)</td>
</tr><tr>
<td>1</td>
<td>List(a%s, b%s)</td>
<td></td>
</tr></tbody></table>