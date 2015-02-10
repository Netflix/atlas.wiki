**Signature:** `? -- ?`

Shorthand equivalent to writing: `statistic,count,:eq,:sum,statistic,totalOfSquares,:eq,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,:sum,:dup,:mul,:sub,statistic,count,:eq,:sum,:dup,:mul,:div,:sqrt`

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>2</td>
<td></td>
<td>statistic,count,:eq,a,b,:eq,:and,:sum,statistic,totalOfSquares,:eq,a,b,:eq,:and,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,a,b,:eq,:and,:sum,statistic,(,totalAmount,totalTime,),:in,a,b,:eq,:and,:sum,:mul,:sub,statistic,count,:eq,a,b,:eq,:and,:sum,statistic,count,:eq,a,b,:eq,:and,:sum,:mul,:div,:sqrt</td>
</tr><tr>
<td>1</td>
<td>statistic,count,:eq,a,b,:eq,:and,:sum,statistic,totalOfSquares,:eq,a,b,:eq,:and,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,a,b,:eq,:and,:sum,statistic,(,totalAmount,totalTime,),:in,a,b,:eq,:and,:sum,:mul,:sub,statistic,count,:eq,a,b,:eq,:and,:sum,statistic,count,:eq,a,b,:eq,:and,:sum,:mul,:div,:sqrt</td>
<td>statistic,count,:eq,:sum,statistic,totalOfSquares,:eq,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,:sum,statistic,(,totalAmount,totalTime,),:in,:sum,:mul,:sub,statistic,count,:eq,:sum,statistic,count,:eq,:sum,:mul,:div,:sqrt</td>
</tr></tbody></table>