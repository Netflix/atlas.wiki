> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`TimeSeriesExpr String -- StyleExpr`

## Summary

Set the legend text. Legends can contain variables based on the
exact keys matched in the query clause and keys used in a
[group by](data-by). Variables start with a `$` sign and can optionally
be enclosed between parentheses. The parentheses are required for cases
where the characters immediately following the name could be a part
of the name. If a variable is not defined, then the name of the variable
will be used as the substitution value.

The variable `atlas.offset` can be used to indicate the [time shift](data-offset)
used for the underlying data.

## Examples

### `name,sps,:eq,(,name,),:by,$name,:legend`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>$name</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c99aafa9.png" alt="c99aafa9.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5c85d12b.png" alt="5c85d12b.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,(,nf.cluster,),:by,cluster+$nf.cluster,:legend`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>cluster+$nf.cluster</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/b610dba6.png" alt="b610dba6.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,(,name,),:by,$(unknown),:legend`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>$(unknown)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/fa1af575.png" alt="fa1af575.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5c85d12b.png" alt="5c85d12b.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,1w,:offset,$(name)+$(atlas.offset),:legend`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>$(name)+$(atlas.offset)</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/363d5c40.png" alt="363d5c40.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/47ba0541.png" alt="47ba0541.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>