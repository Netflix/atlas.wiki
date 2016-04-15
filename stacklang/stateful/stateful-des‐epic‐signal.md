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
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/f9ad2a6b.png" alt="f9ad2a6b.png" width="286px" height="233px"/></td>
<s/tr><tr>
<td>1</td>
<td>0.2</td>
<td></td>
<s/tr><tr>
<td>2</td>
<td>0.2</td>
<td></td>
<s/tr><tr>
<td>3</td>
<td>0.5</td>
<td></td>
<s/tr><tr>
<td>4</td>
<td>0.1</td>
<td></td>
<s/tr><tr>
<td>5</td>
<td>10</td>
<td></td>
<s/tr><tr>
<td>6</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/c02ecbe1.png" alt="c02ecbe1.png" width="286px" height="233px"/></td>
<td></td>
<s/tr></tbody></table>