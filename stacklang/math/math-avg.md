> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`? -- ?`

## Summary

Shorthand equivalent to writing: `:dup,:dup,:sum,:swap,:count,:div,avg,:named-rewrite`

## Examples

### `name,sps,:eq,(,nf.cluster,),:by,:avg`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5f0a7148.png" alt="5f0a7148.png" width="286px" height="233px"/></td>
</tr></tbody></table>


### `name,sps,:eq,1h,:offset,:avg`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5a082642.png" alt="5a082642.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/89c1714f.png" alt="89c1714f.png" width="286px" height="233px"/></td>
</tr></tbody></table>