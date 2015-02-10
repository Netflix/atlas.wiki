**Signature:** `? -- ?`

Shorthand equivalent to writing: `statistic,(,totalTime,totalAmount,),:in,:sum,statistic,count,:eq,:sum,:div`

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td></td>
<td>statistic,(,totalTime,totalAmount,),:in,a,b,:eq,:and,:sum,(,name,),:by,statistic,count,:eq,a,b,:eq,:and,:sum,(,name,),:by,:div</td>
</tr><tr>
<td>1</td>
<td>statistic,(,totalTime,totalAmount,),:in,a,b,:eq,:and,:sum,(,name,),:by,statistic,count,:eq,a,b,:eq,:and,:sum,(,name,),:by,:div</td>
<td>statistic,(,totalTime,totalAmount,),:in,:sum,statistic,count,:eq,:sum,:div</td>
</tr></tbody></table>