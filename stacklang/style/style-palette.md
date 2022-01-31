> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`TimeSeriesExpr String -- StyleExpr`

## Summary

Set the [palette](Color-Palettes) to use for the results of an expression. This
operator is allows for scoping a palette to a particular group by instead of to
all lines that share the same axis. A common use-case is to have multiple stacked
group by expressions using different palettes. For example, suppose I want to create
a graph showing overall request per second hitting my services with successful requests
shown in shades of [green](Color-Palettes#greens) and errors in shades of
[red](Color-Palettes#reds). This can make it easy to visually see if a change is
due to an increase in errors:

![Spike in Errors](images/palette-errors.png)

Or a spike in successful requests:

![Spike in Success](images/palette-success.png)

Since: 1.6

## Examples

### `name,sps,:eq,:sum,reds,:palette`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>reds</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/0e005a25.png" alt="0e005a25.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,(,nf.cluster,),:by,reds,:palette`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>reds</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c75f467e.png" alt="c75f467e.png" width="286px" height="513px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td></td>
</tr></tbody></table>