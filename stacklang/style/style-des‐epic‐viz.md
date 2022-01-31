> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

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

### `name,sps,:eq,:sum,10,0.1,0.5,0.2,0.2,4,:des-epic-viz`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>4</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/ee7c8ea8.png" alt="ee7c8ea8.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td>0.2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/d61ed181.png" alt="d61ed181.png" width="286px" height="233px"/></td>
</tr><tr>
<td>2</td>
<td>0.2</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/a236bcaf.png" alt="a236bcaf.png" width="286px" height="233px"/></td>
</tr><tr>
<td>3</td>
<td>0.5</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/e9fcc591.png" alt="e9fcc591.png" width="286px" height="233px"/></td>
</tr><tr>
<td>4</td>
<td>0.1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/5532ae18.png" alt="5532ae18.png" width="286px" height="233px"/></td>
</tr><tr>
<td>5</td>
<td>10</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/7c18657e.png" alt="7c18657e.png" width="286px" height="233px"/></td>
</tr><tr>
<td>6</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9a00c86.png" alt="f9a00c86.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>