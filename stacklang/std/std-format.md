> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __std__

## Signature

`pattern:String args:List -- str:String`

## Summary

Format a string using a printf [style pattern][formatter].

[formatter]: https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html

## Examples

### `foo%s,(,bar,),:format`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>List(bar)</td>
<td>foobar</td>
</tr><tr>
<td>1</td>
<td>foo%s</td>
<td></td>
</tr></tbody></table>