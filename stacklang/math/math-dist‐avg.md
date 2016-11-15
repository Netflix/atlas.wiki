> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`? -- ?`

## Summary

Shorthand equivalent to writing: `:dup,statistic,(,totalTime,totalAmount,),:in,:sum,statistic,count,:eq,:sum,:div,:swap,:cq,dist-avg,:named-rewrite`

## Examples

### `name,playback.startLatency,:eq,:dist-avg`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/38448178.png" alt="38448178.png" width="286px" height="233px"/></td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/777756bc.png" alt="777756bc.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>