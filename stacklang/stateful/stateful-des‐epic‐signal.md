> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __stateful__

## Signature


```
TimeSeriesExpr
training:Int
alpha:Double
beta:Double
maxPercent:Double
minPercent:Double
noise:Double         -- TimeSeriesExpr
```
     

## Summary

Helper for configuring [[DES]] in a manner compatible with legacy epic alerts. For more
information see the [epic macros](DES#epic-macros) section of the DES page.

## Examples

### `name,sps,:eq,:sum,10,0.1,0.5,0.2,0.2,4,:des-epic-signal`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>4</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/437526fe.png" alt="437526fe.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>0.2</td>
<td></td>
</tr><tr>
<td>2</td>
<td>0.2</td>
<td></td>
</tr><tr>
<td>3</td>
<td>0.5</td>
<td></td>
</tr><tr>
<td>4</td>
<td>0.1</td>
<td></td>
</tr><tr>
<td>5</td>
<td>10</td>
<td></td>
</tr><tr>
<td>6</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>