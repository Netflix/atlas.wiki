> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`TimeSeriesExpr s:String r:String -- StyleExpr`

## Summary

Perform a search and replace on the legend strings. This command is similar
to the global search and replace (`s/regexp/replace/g`) operation from tools
like [vim][vim] or [sed][sed].

[vim]: http://vim.wikia.com/wiki/Search_and_replace
[sed]: https://linux.die.net/man/1/sed

The replacement string can use variables to refer to the capture groups of the
input expression. The syntax is that same as for [legends](style-legend).

Since: 1.6

## Examples

### `name,sps,:eq,(,nf.cluster,),:by,$nf.cluster,:legend,^nccp-(.*)$,$1,:s`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>$1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/23a31fdd.png" alt="23a31fdd.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td>^nccp-(.*)$</td>
<td></td>
</tr><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0d30d0b2.png" alt="0d30d0b2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,(,nf.cluster,),:by,$nf.cluster,:legend,^nccp-(?<stack>.*)$,$stack,:s`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>$stack</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/2ade5b04.png" alt="2ade5b04.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td>^nccp-(?<stack>.*)$</td>
<td></td>
</tr><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0d30d0b2.png" alt="0d30d0b2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,(,nf.cluster,),:by,$nf.cluster,:legend,nccp-,_,:s`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>_</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/ce2dc30f.png" alt="ce2dc30f.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td>nccp-</td>
<td></td>
</tr><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0d30d0b2.png" alt="0d30d0b2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,(,nf.cluster,),:by,$nf.cluster,:legend,([a-z]),_$1,:s`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>_$1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/296bab29.png" alt="296bab29.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td>([a-z])</td>
<td></td>
</tr><tr>
<td>2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0d30d0b2.png" alt="0d30d0b2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>