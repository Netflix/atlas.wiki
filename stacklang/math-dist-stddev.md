**Signature:** `? -- ?`

Shorthand equivalent to writing: `statistic,count,:eq,:sum,statistic,totalOfSquares,:eq,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,:sum,:dup,:mul,:sub,statistic,count,:eq,:sum,:dup,:mul,:div,:sqrt`

**Examples**

```
Expr: :dist-stddev,a,b,:eq,:cq,:dist-stddev

 In:
    1. statistic,count,:eq,a,b,:eq,:and,:sum,statistic,totalOfSquares,:eq,a,b,:eq,:and,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,a,b,:eq,:and,:sum,statistic,(,totalAmount,totalTime,),:in,a,b,:eq,:and,:sum,:mul,:sub,statistic,count,:eq,a,b,:eq,:and,:sum,statistic,count,:eq,a,b,:eq,:and,:sum,:mul,:div,:sqrt
Out:
    2. statistic,count,:eq,a,b,:eq,:and,:sum,statistic,totalOfSquares,:eq,a,b,:eq,:and,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,a,b,:eq,:and,:sum,statistic,(,totalAmount,totalTime,),:in,a,b,:eq,:and,:sum,:mul,:sub,statistic,count,:eq,a,b,:eq,:and,:sum,statistic,count,:eq,a,b,:eq,:and,:sum,:mul,:div,:sqrt
    1. statistic,count,:eq,:sum,statistic,totalOfSquares,:eq,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,:sum,statistic,(,totalAmount,totalTime,),:in,:sum,:mul,:sub,statistic,count,:eq,:sum,statistic,count,:eq,:sum,:mul,:div,:sqrt
```