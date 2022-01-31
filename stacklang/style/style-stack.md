> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature


```
TimeSeriesExpr -- StyleExpr
```
     

## Summary

Change the line style to be stack. In this mode the line will be filled to the
previous stacked line on the same axis.

See the [line style examples](Line-Styles) page for more information.

## Examples

### `name,sps,:eq,(,nf.cluster,),:by,:stack`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/8165b9c2.png" alt="8165b9c2.png" width="286px" height="513px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a0ad4ca2.png" alt="a0ad4ca2.png" width="286px" height="513px"/></td>
</tr></tbody></table>