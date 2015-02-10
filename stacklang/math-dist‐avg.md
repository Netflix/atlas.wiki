**Signature:** `? -- ?`

Shorthand equivalent to writing: `statistic,(,totalTime,totalAmount,),:in,:sum,statistic,count,:eq,:sum,:div`

**Examples**

```
Expr: :dist-avg,a,b,:eq,:cq,(,name,),:by,:dist-avg

 In:
    1. statistic,(,totalTime,totalAmount,),:in,a,b,:eq,:and,:sum,(,name,),:by,statistic,count,:eq,a,b,:eq,:and,:sum,(,name,),:by,:div
Out:
    2. statistic,(,totalTime,totalAmount,),:in,a,b,:eq,:and,:sum,(,name,),:by,statistic,count,:eq,a,b,:eq,:and,:sum,(,name,),:by,:div
    1. statistic,(,totalTime,totalAmount,),:in,:sum,statistic,count,:eq,:sum,:div
```