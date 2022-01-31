> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`TimeSeriesExpr String -- StyleExpr`

## Summary

Set the line style. The value should be one of:

* `line`: this is the default, draws a normal line.
* `area`: fill in the space between the line value and 0 on the Y-axis.
* `stack`: stack the filled area on to the previous stacked lines on the same axis.
* `vspan`: non-zero datapoints will be drawn as a vertical span.

See the [line style examples](Line-Styles) page for more information.

## Examples

### `name,sps,:eq,:sum,(,name,),:by,line,:ls`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>line</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/6892d290.png" alt="6892d290.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5c85d12b.png" alt="5c85d12b.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,(,name,),:by,area,:ls`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>area</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/028d35d6.png" alt="028d35d6.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5c85d12b.png" alt="5c85d12b.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,(,name,),:by,stack,:ls`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>stack</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d06bb5e6.png" alt="d06bb5e6.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5c85d12b.png" alt="5c85d12b.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>


### `name,sps,:eq,:sum,(,name,),:by,200e3,:gt,vspan,:ls`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>vspan</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/1bd2fdd2.png" alt="1bd2fdd2.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a77378ae.png" alt="a77378ae.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>