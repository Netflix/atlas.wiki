## -rot

**Signature:** `* a b -- b * a`

Rotate the stack so that the item at the top is now at the bottom.

**Examples**

```
Expr: a,b,c,d,:-rot

 In:
    4. a
    3. b
    2. c
    1. d
Out:
    4. d
    3. a
    2. b
    1. c
```

## 2over

**Signature:** `? -- ?`

Shorthand equivalent to writing: `:over,:over`

**Examples**

```
Expr: a,b,:2over

 In:
    2. a
    1. b
Out:
    4. a
    3. b
    2. a
    1. b
```

## abs

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the absolute value of the input time
series.

**Examples**

```
Expr: 0,:abs

 In:
    1. 0
Out:
    1. 0.0,:const,:abs
```

```
Expr: 64,:abs

 In:
    1. 64
Out:
    1. 64.0,:const,:abs
```

```
Expr: -64,:abs

 In:
    1. -64
Out:
    1. -64.0,:const,:abs
```

## add

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a addNaN b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:add

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:add
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:add

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:add
```

## all

**Signature:** `Query -- DataExpr`

Fetch all time series that match the query.

> :warning: This operation is primarily intended for debugging and can have strange
behaviour when used with rollups. Most users should use [:by](data-by) instead.

**Examples**

```
Expr: name,sps,:eq,:all

 In:
    1. name,sps,:eq
Out:
    1. name,sps,:eq,:all
```

## alpha

**Signature:** `TimeSeriesExpr String -- StyleExpr`

Set the alpha value for the colors on the line. The value should be a two digit hex number
where `00` is transparent and `ff` is opague.

**Examples**

```
Expr: name,sps,:eq,:sum,:stack,40,:alpha

 In:
    2. name,sps,:eq,:sum,stack,:ls
    1. 40
Out:
    1. name,sps,:eq,:sum,40,:alpha,stack,:ls
```

## and

**Signature:** `Query Query -- Query`

Query expression that will match iff both sub queries match.

**Examples**

```
Expr: :false,:false,:and

 In:
    2. :false
    1. :false
Out:
    1. :false
```

```
Expr: :false,:true,:and

 In:
    2. :false
    1. :true
Out:
    1. :false
```

```
Expr: :true,:false,:and

 In:
    2. :true
    1. :false
Out:
    1. :false
```

```
Expr: :true,:true,:and

 In:
    2. :true
    1. :true
Out:
    1. :true
```

## and

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a AND b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:and

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:and
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:and

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:and
```

## area

**Signature:** `? -- ?`

Shorthand equivalent to writing: `area,:ls`

**Examples**

```
Expr: 42,:area

 In:
    1. 42
Out:
    1. 42.0,:const,area,:ls
```

## avg

**Signature:** `? -- ?`

Shorthand equivalent to writing: `:dup,:sum,:swap,:count,:div`

**Examples**

```
Expr: name,sps,:eq,(,nf.cluster,),:by,:avg

 In:
    1. name,sps,:eq,:sum,(,nf.cluster,),:by
Out:
    1. name,sps,:eq,:sum,name,sps,:eq,:sum,(,nf.cluster,),:by,:count,:div
```

## axis

**Signature:** `TimeSeriesExpr String -- StyleExpr`

Specify which Y-axis to use for the line.

**Examples**

```
Expr: name,sps,:eq,:sum,1,:axis

 In:
    2. name,sps,:eq,:sum
    1. 1
Out:
    1. name,sps,:eq,:sum,1,:axis
```

## by

**Signature:** `af:AggregateFunction keys:List -- DataExpr`

Compute a set of time series matching the query and grouped by the specified keys.

**Examples**

```
Expr: name,sps,:eq,(,name,),:by

 In:
    2. name,sps,:eq
    1. List(name)
Out:
    1. name,sps,:eq,:sum,(,name,),:by
```

```
Expr: name,sps,:eq,:max,(,nf.cluster,),:by

 In:
    2. name,sps,:eq,:max
    1. List(nf.cluster)
Out:
    1. name,sps,:eq,:max,(,nf.cluster,),:by
```

```
Expr: name,sps,:eq,nf.cluster,nccp-silverlight,:eq,:and,(,nf.asg,nf.zone,),:by

 In:
    2. name,sps,:eq,nf.cluster,nccp-silverlight,:eq,:and
    1. List(nf.asg, nf.zone)
Out:
    1. name,sps,:eq,nf.cluster,nccp-silverlight,:eq,:and,:sum,(,nf.asg,nf.zone,),:by
```

## by

**Signature:** `TimeSeriesExpr keys:List -- TimeSeriesExpr`

Apply a common group by to all aggregation functions in the expression.

**Examples**

```
Expr: name,sps,:eq,:avg,(,nf.cluster,),:by

 In:
    2. name,sps,:eq,:sum,name,sps,:eq,:count,:div
    1. List(nf.cluster)
Out:
    1. name,sps,:eq,:sum,(,nf.cluster,),:by,name,sps,:eq,:count,(,nf.cluster,),:by,:div
```

## call

**Signature:** `? List -- ?`

Pop a list off the stack and execute it as a program.

**Examples**

```
Expr: (,a,),:call

 In:
    1. List(a)
Out:
    1. a
```

## cf-avg

**Signature:** `AggregateFunction -- DataExpr`

Consolidate using the average of the primary datapoints.

**Examples**

```
Expr: name,sps,:eq,:cf-avg

 In:
    1. name,sps,:eq
Out:
    1. name,sps,:eq,:sum
```

```
Expr: name,sps,:eq,:min,:cf-avg

 In:
    1. name,sps,:eq,:min
Out:
    1. name,sps,:eq,:min,:cf-avg
```

```
Expr: name,sps,:eq,:max,:cf-avg

 In:
    1. name,sps,:eq,:max
Out:
    1. name,sps,:eq,:max,:cf-avg
```

```
Expr: name,sps,:eq,:sum,:cf-avg

 In:
    1. name,sps,:eq,:sum
Out:
    1. name,sps,:eq,:sum
```

```
Expr: name,sps,:eq,:count,:cf-avg

 In:
    1. name,sps,:eq,:count
Out:
    1. name,sps,:eq,:count
```

## cf-max

**Signature:** `AggregateFunction -- DataExpr`

Consolidate using the maximum of the primary datapoints.

**Examples**

```
Expr: name,sps,:eq,:cf-max

 In:
    1. name,sps,:eq
Out:
    1. name,sps,:eq,:sum,:cf-max
```

```
Expr: name,sps,:eq,:min,:cf-max

 In:
    1. name,sps,:eq,:min
Out:
    1. name,sps,:eq,:min,:cf-max
```

```
Expr: name,sps,:eq,:max,:cf-max

 In:
    1. name,sps,:eq,:max
Out:
    1. name,sps,:eq,:max
```

```
Expr: name,sps,:eq,:sum,:cf-max

 In:
    1. name,sps,:eq,:sum
Out:
    1. name,sps,:eq,:sum,:cf-max
```

```
Expr: name,sps,:eq,:count,:cf-max

 In:
    1. name,sps,:eq,:count
Out:
    1. name,sps,:eq,:count,:cf-max
```

## cf-min

**Signature:** `AggregateFunction -- DataExpr`

Consolidate using the minimum of the primary datapoints.

**Examples**

```
Expr: name,sps,:eq,:cf-min

 In:
    1. name,sps,:eq
Out:
    1. name,sps,:eq,:sum,:cf-min
```

```
Expr: name,sps,:eq,:min,:cf-min

 In:
    1. name,sps,:eq,:min
Out:
    1. name,sps,:eq,:min
```

```
Expr: name,sps,:eq,:max,:cf-min

 In:
    1. name,sps,:eq,:max
Out:
    1. name,sps,:eq,:max,:cf-min
```

```
Expr: name,sps,:eq,:sum,:cf-min

 In:
    1. name,sps,:eq,:sum
Out:
    1. name,sps,:eq,:sum,:cf-min
```

```
Expr: name,sps,:eq,:count,:cf-min

 In:
    1. name,sps,:eq,:count
Out:
    1. name,sps,:eq,:count,:cf-min
```

## cf-sum

**Signature:** `AggregateFunction -- DataExpr`

Consolidate using the sum of the primary datapoints.

**Examples**

```
Expr: name,sps,:eq,:cf-sum

 In:
    1. name,sps,:eq
Out:
    1. name,sps,:eq,:sum,:cf-sum
```

```
Expr: name,sps,:eq,:min,:cf-sum

 In:
    1. name,sps,:eq,:min
Out:
    1. name,sps,:eq,:min,:cf-sum
```

```
Expr: name,sps,:eq,:max,:cf-sum

 In:
    1. name,sps,:eq,:max
Out:
    1. name,sps,:eq,:max,:cf-sum
```

```
Expr: name,sps,:eq,:sum,:cf-sum

 In:
    1. name,sps,:eq,:sum
Out:
    1. name,sps,:eq,:sum,:cf-sum
```

```
Expr: name,sps,:eq,:count,:cf-sum

 In:
    1. name,sps,:eq,:count
Out:
    1. name,sps,:eq,:count,:cf-sum
```

## clear

**Signature:** `* -- <empty>`

Remove all items from the stack.

**Examples**

```
Expr: a,b,c,:clear

 In:
    3. a
    2. b
    1. c
Out:

```

## color

**Signature:** `TimeSeriesExpr String -- StyleExpr`

Set the color for the line. The value should be one of:

* [Hex triplet]
  (http://en.wikipedia.org/wiki/Web_colors#Hex_triplet), e.g. f00 is red.
* 6 digit hex RBG, e.g. ff0000 is red.
* 8 digit hex ARGB, e.g. ffff0000 is red. The first byte is the [alpha](#alpha) setting
  to use with the color.

**Examples**

```
Expr: name,sps,:eq,:sum,ff0000,:color

 In:
    2. name,sps,:eq,:sum
    1. ff0000
Out:
    1. name,sps,:eq,:sum,ff0000,:color
```

```
Expr: name,sps,:eq,:sum,f00,:color

 In:
    2. name,sps,:eq,:sum
    1. f00
Out:
    1. name,sps,:eq,:sum,f00,:color
```

## const

**Signature:** `Double -- TimeSeriesExpr`

Sum/count

**Examples**

```
Expr: 42,:const

 In:
    1. 42
Out:
    1. 42.0,:const
```

## count

**Signature:** `Query -- DataExpr`

Compute the number of time series that match the query and have a value for a given
interval.

**Examples**

```
Expr: name,sps,:eq,:count

 In:
    1. name,sps,:eq
Out:
    1. name,sps,:eq,:count
```

## count

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute the count of all the time series that result from the previous expression.

**Examples**

```
Expr: name,sps,:eq,:sum,:count

 In:
    1. name,sps,:eq,:sum
Out:
    1. name,sps,:eq,:sum,:count
```

```
Expr: name,sps,:eq,:max,(,nf.cluster,),:by,:count

 In:
    1. name,sps,:eq,:max,(,nf.cluster,),:by
Out:
    1. name,sps,:eq,:max,(,nf.cluster,),:by,:count
```

## cq

**Signature:** `Expr Query -- Expr`

Recursively AND a common query to all queries in an expression.

**Examples**

```
Expr: name,ssCpuUser,:eq,name,DiscoveryStatus_UP,:eq,:mul,nf.app,alerttest,:eq,:cq

 In:
    2. name,ssCpuUser,:eq,:sum,name,DiscoveryStatus_UP,:eq,:sum,:mul
    1. nf.app,alerttest,:eq
Out:
    1. name,ssCpuUser,:eq,nf.app,alerttest,:eq,:and,:sum,name,DiscoveryStatus_UP,:eq,nf.app,alerttest,:eq,:and,:sum,:mul
```

## derivative

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Opposite of [:integral](#integral). Computes the rate of change per step of the input
time series.

**Examples**

```
Expr: 1,:derivative

 In:
    1. 1
Out:
    1. 1.0,:const,:derivative
```

```
Expr: 1,:integral,:derivative

 In:
    1. 1.0,:const,:integral
Out:
    1. 1.0,:const,:integral,:derivative
```

## des

**Signature:** `TimeSeriesExpr training:Int alpha:Double beta:Double -- TimeSeriesExpr`

[Double exponential smoothing](DES).

**Examples**

```
Expr: name,requestsPerSecond,:eq,:sum,5,0.1,0.5,:des

 In:
    4. name,requestsPerSecond,:eq,:sum
    3. 5
    2. 0.1
    1. 0.5
Out:
    1. name,requestsPerSecond,:eq,:sum,5,0.1,0.5,:des
```

## des-epic-signal

**Signature:** `? -- ?`

Shorthand equivalent to writing: `noise,:sset,minPercent,:sset,maxPercent,:sset,beta,:sset,alpha,:sset,trainingSize,:sset,line,:sset,pred,line,:get,trainingSize,:get,alpha,:get,beta,:get,:des,:set,minPredNoiseBound,pred,:get,noise,:get,:sub,:set,minPredPercentBound,pred,:get,1.0,:const,minPercent,:get,:const,:sub,:mul,:set,maxPredNoiseBound,pred,:get,noise,:get,:add,:set,maxPredPercentBound,pred,:get,2.0,:const,1.0,:const,maxPercent,:get,:const,:sub,:sub,:mul,:set,line,:get,minPredNoiseBound,:get,:lt,line,:get,minPredPercentBound,:get,:lt,:and,line,:get,maxPredNoiseBound,:get,:gt,line,:get,maxPredPercentBound,:get,:gt,:and,:or`

**Examples**

```
Expr: 42,10,0.1,0.5,0.2,0.2,4,:des-epic-signal

 In:
    7. 42
    6. 10
    5. 0.1
    4. 0.5
    3. 0.2
    2. 0.2
    1. 4
Out:
    1. 42.0,:const,42.0,:const,10,0.1,0.5,:des,4.0,:const,:sub,:lt,42.0,:const,42.0,:const,10,0.1,0.5,:des,1.0,:const,0.2,:const,:sub,:mul,:lt,:and,42.0,:const,42.0,:const,10,0.1,0.5,:des,4.0,:const,:add,:gt,42.0,:const,42.0,:const,10,0.1,0.5,:des,2.0,:const,1.0,:const,0.2,:const,:sub,:sub,:mul,:gt,:and,:or
```

## des-fast

**Signature:** `? -- ?`

Shorthand equivalent to writing: `10,0.1,0.02,:des`

**Examples**

```
Expr: 42,:des-fast

 In:
    1. 42
Out:
    1. 42.0,:const,10,0.1,0.02,:des
```

## des-simple

**Signature:** `? -- ?`

Shorthand equivalent to writing: `10,0.1,0.5,:des`

**Examples**

```
Expr: 42,:des-simple

 In:
    1. 42
Out:
    1. 42.0,:const,10,0.1,0.5,:des
```

## des-slow

**Signature:** `? -- ?`

Shorthand equivalent to writing: `10,0.03,0.04,:des`

**Examples**

```
Expr: 42,:des-slow

 In:
    1. 42
Out:
    1. 42.0,:const,10,0.03,0.04,:des
```

## des-slower

**Signature:** `? -- ?`

Shorthand equivalent to writing: `10,0.05,0.03,:des`

**Examples**

```
Expr: 42,:des-slower

 In:
    1. 42
Out:
    1. 42.0,:const,10,0.05,0.03,:des
```

## dist-avg

**Signature:** `? -- ?`

Shorthand equivalent to writing: `statistic,(,totalTime,totalAmount,),:in,:sum,statistic,count,:eq,:sum,:div`

**Examples**

```
Expr: :dist-avg,name,sps,:eq,:cq,(,name,),:by,:dist-avg

 In:
    1. statistic,(,totalTime,totalAmount,),:in,name,sps,:eq,:and,:sum,(,name,),:by,statistic,count,:eq,name,sps,:eq,:and,:sum,(,name,),:by,:div
Out:
    2. statistic,(,totalTime,totalAmount,),:in,name,sps,:eq,:and,:sum,(,name,),:by,statistic,count,:eq,name,sps,:eq,:and,:sum,(,name,),:by,:div
    1. statistic,(,totalTime,totalAmount,),:in,:sum,statistic,count,:eq,:sum,:div
```

## dist-stddev

**Signature:** `? -- ?`

Shorthand equivalent to writing: `statistic,count,:eq,:sum,statistic,totalOfSquares,:eq,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,:sum,:dup,:mul,:sub,statistic,count,:eq,:sum,:dup,:mul,:div,:sqrt`

**Examples**

```
Expr: :dist-stddev,name,sps,:eq,:cq,:dist-stddev

 In:
    1. statistic,count,:eq,name,sps,:eq,:and,:sum,statistic,totalOfSquares,:eq,name,sps,:eq,:and,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,name,sps,:eq,:and,:sum,statistic,(,totalAmount,totalTime,),:in,name,sps,:eq,:and,:sum,:mul,:sub,statistic,count,:eq,name,sps,:eq,:and,:sum,statistic,count,:eq,name,sps,:eq,:and,:sum,:mul,:div,:sqrt
Out:
    2. statistic,count,:eq,name,sps,:eq,:and,:sum,statistic,totalOfSquares,:eq,name,sps,:eq,:and,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,name,sps,:eq,:and,:sum,statistic,(,totalAmount,totalTime,),:in,name,sps,:eq,:and,:sum,:mul,:sub,statistic,count,:eq,name,sps,:eq,:and,:sum,statistic,count,:eq,name,sps,:eq,:and,:sum,:mul,:div,:sqrt
    1. statistic,count,:eq,:sum,statistic,totalOfSquares,:eq,:sum,:mul,statistic,(,totalAmount,totalTime,),:in,:sum,statistic,(,totalAmount,totalTime,),:in,:sum,:mul,:sub,statistic,count,:eq,:sum,statistic,count,:eq,:sum,:mul,:div,:sqrt
```

## div

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a / b)` where `a`
 and `b` are the corresponding intervals in the input time series. If `b` is 0, then
 NaN will be returned as the value for the interval.

**Examples**

```
Expr: name,sps,:eq,42,:div

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:div
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:div

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:div
```

## drop

**Signature:** `a -- `

Remove the item on the top of the stack.

**Examples**

```
Expr: a,b,c,:drop

 In:
    3. a
    2. b
    1. c
Out:
    2. a
    1. b
```

```
Expr: ,:drop

 In:

Out:
IllegalStateException: no matches for word ':drop' with stack [], candidates: [a -- ]
```

## dup

**Signature:** `a -- a a`

Duplicate the item on the top of the stack.

**Examples**

```
Expr: a,:dup

 In:
    1. a
Out:
    2. a
    1. a
```

```
Expr: a,b,:dup

 In:
    2. a
    1. b
Out:
    3. a
    2. b
    1. b
```

```
Expr: ,:dup

 In:

Out:
IllegalStateException: no matches for word ':dup' with stack [], candidates: [a -- a a]
```

## each

**Signature:** `items:List f:List -- f(items[0]) ... f(items[N])`

For each item in a list push it on the stack and apply a function.

**Examples**

```
Expr: (,a,b,),(,:dup,),:each

 In:
    2. List(a, b)
    1. List(:dup)
Out:
    4. b
    3. b
    2. a
    1. a
```

## eq

**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] == v`.

**Examples**

```
Expr: a,b,:eq

 In:
    2. a
    1. b
Out:
    1. a,b,:eq
```

```
Expr: nf.node,silverlight-003e,:eq

 In:
    2. nf.node
    1. silverlight-003e
Out:
    1. nf.node,silverlight-003e,:eq
```

```
Expr: name,:eq

 In:
    1. name
Out:
IllegalStateException: no matches for word ':eq' with stack [String], candidates: [k:String v:String -- Query]
```

## fadd

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a + b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:fadd

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:fadd
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fadd

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fadd
```

## false

**Signature:** ` -- Query`

Query expression that will not match any input time series.

**Examples**

```
Expr: ,:false

 In:

Out:
    1. :false
```

## fcall

**Signature:** `? -- ?`

Shorthand equivalent to writing: `:get,:call`

**Examples**

```
Expr: duplicate,(,:dup,),:set,a,duplicate,:fcall

 In:
    2. a
    1. duplicate
Out:
    2. a
    1. a
```

## fdiv

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a / b)` where `a`
 and `b` are the corresponding intervals in the input time series. If `b` is 0, then
 NaN will be returned as the value for the interval.

**Examples**

```
Expr: name,sps,:eq,42,:fdiv

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:fdiv
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fdiv

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fdiv
```

## filter

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- FilterExpr`

Filter the output based on another expression. For example, only show lines that have
a value greater than 50.

**Examples**

```
Expr: a,b,:eq,:dup,:stat-max,50,:gt,:filter

 In:
    3. a,b,:eq
    2. a,b,:eq
    1. :stat-max,50.0,:const,:gt
Out:
    2. a,b,:eq
    1. a,b,:eq,:sum,a,b,:eq,:sum,max,:stat,50.0,:const,:gt,:filter
```

## fmul

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a * b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:fmul

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:fmul
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fmul

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fmul
```

## format

**Signature:** `pattern:String args:List -- str:String`

Format a string using a printf [style pattern]
(https://docs.oracle.com/javase/7/docs/api/java/util/Formatter.html).

**Examples**

```
Expr: foo%s,(,bar,),:format

 In:
    2. foo%s
    1. List(bar)
Out:
    1. foobar
```

## fsub

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a - b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:fsub

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:fsub
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fsub

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:fsub
```

## ge

**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] >= v`.

**Examples**

```
Expr: a,b,:ge

 In:
    2. a
    1. b
Out:
    1. a,b,:ge
```

```
Expr: nf.node,silverlight-003e,:ge

 In:
    2. nf.node
    1. silverlight-003e
Out:
    1. nf.node,silverlight-003e,:ge
```

```
Expr: name,:ge

 In:
    1. name
Out:
IllegalStateException: no matches for word ':ge' with stack [String], candidates: [k:String v:String -- Query], [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr]
```

## ge

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a >= b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:ge

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:ge
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:ge

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:ge
```

## get

**Signature:** `k -- vars[k]`

Get the value of a variable and push it on the stack.

**Examples**

```
Expr: k,v,:set,k,:get

 In:
    1. k
Out:
    1. v
```

## gt

**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] > v`.

**Examples**

```
Expr: a,b,:gt

 In:
    2. a
    1. b
Out:
    1. a,b,:gt
```

```
Expr: nf.node,silverlight-003e,:gt

 In:
    2. nf.node
    1. silverlight-003e
Out:
    1. nf.node,silverlight-003e,:gt
```

```
Expr: name,:gt

 In:
    1. name
Out:
IllegalStateException: no matches for word ':gt' with stack [String], candidates: [k:String v:String -- Query], [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr]
```

## gt

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a > b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:gt

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:gt
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:gt

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:gt
```

## has

**Signature:** `k:String -- Query`

Query expression that matches time series with `tags.contains(k)`.

**Examples**

```
Expr: a,:has

 In:
    1. a
Out:
    1. a,:has
```

```
Expr: name,:has

 In:
    1. name
Out:
    1. name,:has
```

```
Expr: ,:has

 In:

Out:
IllegalStateException: no matches for word ':has' with stack [], candidates: [k:String -- Query]
```

## in

**Signature:** `k:String vs:List -- Query`

Query expression that matches time series with `vs.contains(tags[k])`.

**Examples**

```
Expr: name,(,sps,),:in

 In:
    2. name
    1. List(sps)
Out:
    1. name,sps,:eq
```

```
Expr: name,(,requestsPerSecond,sps,),:in

 In:
    2. name
    1. List(requestsPerSecond, sps)
Out:
    1. name,(,requestsPerSecond,sps,),:in
```

```
Expr: name,(,),:in

 In:
    2. name
    1. List()
Out:
    1. :false
```

```
Expr: name,sps,:in

 In:
    2. name
    1. sps
Out:
IllegalStateException: no matches for word ':in' with stack [String,String], candidates: [k:String vs:List -- Query]
```

## integral

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Sum the values across the evaluation context.

**Examples**

```
Expr: 1,:integral

 In:
    1. 1
Out:
    1. 1.0,:const,:integral
```

```
Expr: name,requestsPerSecond,:eq,:sum,:per-step,:integral

 In:
    1. name,requestsPerSecond,:eq,:sum,:per-step
Out:
    1. name,requestsPerSecond,:eq,:sum,:per-step,:integral
```

## le

**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] <= v`.

**Examples**

```
Expr: a,b,:le

 In:
    2. a
    1. b
Out:
    1. a,b,:le
```

```
Expr: nf.node,silverlight-003e,:le

 In:
    2. nf.node
    1. silverlight-003e
Out:
    1. nf.node,silverlight-003e,:le
```

```
Expr: name,:le

 In:
    1. name
Out:
IllegalStateException: no matches for word ':le' with stack [String], candidates: [k:String v:String -- Query], [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr]
```

## le

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a <= b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:le

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:le
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:le

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:le
```

## legend

**Signature:** `TimeSeriesExpr String -- StyleExpr`

Set the legend text.

**Examples**

```
Expr: name,sps,:eq,:sum,(,name,),:by,$name,:legend

 In:
    2. name,sps,:eq,:sum,(,name,),:by
    1. $name
Out:
    1. name,sps,:eq,:sum,(,name,),:by,$name,:legend
```

## line

**Signature:** `? -- ?`

Shorthand equivalent to writing: `line,:ls`

**Examples**

```
Expr: 42,:line

 In:
    1. 42
Out:
    1. 42.0,:const,line,:ls
```

## list

**Signature:** `* -- List(*)`

Pop all items off the stack and push them as a list.

**Examples**

```
Expr: a,b,:list

 In:
    2. a
    1. b
Out:
    1. List(b, a)
```

```
Expr: ,:list

 In:

Out:
    1. List()
```

## ls

**Signature:** `TimeSeriesExpr String -- StyleExpr`

Set the line style. The value should be one of `line`, `area`, `stack`, or `vspan`.

**Examples**

```
Expr: name,sps,:eq,:sum,(,name,),:by,area,:ls

 In:
    2. name,sps,:eq,:sum,(,name,),:by
    1. area
Out:
    1. name,sps,:eq,:sum,(,name,),:by,area,:ls
```

## lt

**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] < v`.

**Examples**

```
Expr: a,b,:lt

 In:
    2. a
    1. b
Out:
    1. a,b,:lt
```

```
Expr: nf.node,silverlight-003e,:lt

 In:
    2. nf.node
    1. silverlight-003e
Out:
    1. nf.node,silverlight-003e,:lt
```

```
Expr: name,:lt

 In:
    1. name
Out:
IllegalStateException: no matches for word ':lt' with stack [String], candidates: [k:String v:String -- Query], [TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr]
```

## lt

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a < b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:lt

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:lt
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:lt

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:lt
```

## lw

**Signature:** `TimeSeriesExpr String -- StyleExpr`

The width of the stroke used when drawing the line.

**Examples**

```
Expr: name,sps,:eq,:sum,(,name,),:by,2,:lw

 In:
    2. name,sps,:eq,:sum,(,name,),:by
    1. 2
Out:
    1. name,sps,:eq,:sum,(,name,),:by,2,:lw
```

## map

**Signature:** `items:List f:List -- List(f(items[0]) ... f(items[N]))`

Create a new list by applying a function to all elements of a list.

**Examples**

```
Expr: (,a%s,b%s,),(,(,.netflix.com,),:format,),:map

 In:
    2. List(a%s, b%s)
    1. List((, .netflix.com, ), :format)
Out:
    1. List(a.netflix.com, b.netflix.com)
```

## max

**Signature:** `Query -- DataExpr`

Compute the sum of all the time series that match the query.

**Examples**

```
Expr: name,sps,:eq,:max

 In:
    1. name,sps,:eq
Out:
    1. name,sps,:eq,:max
```

## max

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute the max of all the time series that result from the previous expression.

**Examples**

```
Expr: name,sps,:eq,:sum,:max

 In:
    1. name,sps,:eq,:sum
Out:
    1. name,sps,:eq,:sum
```

```
Expr: name,sps,:eq,:max,(,nf.cluster,),:by,:max

 In:
    1. name,sps,:eq,:max,(,nf.cluster,),:by
Out:
    1. name,sps,:eq,:max
```

## min

**Signature:** `Query -- DataExpr`

Compute the min of all the time series that match the query.

**Examples**

```
Expr: name,sps,:eq,:min

 In:
    1. name,sps,:eq
Out:
    1. name,sps,:eq,:min
```

## min

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute the min of all the time series that result from the previous expression.

**Examples**

```
Expr: name,sps,:eq,:sum,:min

 In:
    1. name,sps,:eq,:sum
Out:
    1. name,sps,:eq,:sum
```

```
Expr: name,sps,:eq,:max,(,nf.cluster,),:by,:min

 In:
    1. name,sps,:eq,:max,(,nf.cluster,),:by
Out:
    1. name,sps,:eq,:max,(,nf.cluster,),:by,:min
```

## mul

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a * b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:mul

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:mul
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:mul

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:mul
```

## neg

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the negated value of the input time
series.

**Examples**

```
Expr: 0,:neg

 In:
    1. 0
Out:
    1. 0.0,:const,:neg
```

```
Expr: 64,:neg

 In:
    1. 64
Out:
    1. 64.0,:const,:neg
```

```
Expr: -64,:neg

 In:
    1. -64
Out:
    1. -64.0,:const,:neg
```

## not

**Signature:** `Query -- Query`

Query expression that will match if the sub query doesn't match.

**Examples**

```
Expr: :false,:not

 In:
    1. :false
Out:
    1. :true
```

```
Expr: :true,:not

 In:
    1. :true
Out:
    1. :false
```

## offset

**Signature:** `TimeSeriesExpr Duration -- TimeSeriesExpr`

Shift the time frame to use when fetching the data. This is used to look at a previous
interval as a point of reference, e.g., day-over-day or week-over-week.

**Examples**

```
Expr: name,sps,:eq,(,name,),:by,1w,:offset

 In:
    2. name,sps,:eq,:sum,(,name,),:by
    1. 1w
Out:
    1. name,sps,:eq,:sum,PT168H,:offset,(,name,),:by,PT168H,:offset
```

```
Expr: name,sps,:eq,:max,PT1H,:offset

 In:
    2. name,sps,:eq,:max
    1. PT1H
Out:
    1. name,sps,:eq,:max,PT1H,:offset
```

## offset

**Signature:** `TimeSeriesExpr List -- StyleExpr`

> :warning: **Deprecated**. Use the variant with signature
> `TimeSeriesExpr Duration -- TimeSeriesExpr` instead.

Shift the time frame to use when fetching the data. The expression will be copied for
each shift value in the list.

**Examples**

```
Expr: name,sps,:eq,:sum,(,0h,1d,1w,),:offset

 In:
    2. name,sps,:eq,:sum
    1. List(0h, 1d, 1w)
Out:
    1. name,sps,:eq,:sum,(,0h,1d,1w,),:offset
```

## or

**Signature:** `Query Query -- Query`

Query expression that will match if either sub query matches.

**Examples**

```
Expr: :false,:false,:or

 In:
    2. :false
    1. :false
Out:
    1. :false
```

```
Expr: :false,:true,:or

 In:
    2. :false
    1. :true
Out:
    1. :true
```

```
Expr: :true,:false,:or

 In:
    2. :true
    1. :false
Out:
    1. :true
```

```
Expr: :true,:true,:or

 In:
    2. :true
    1. :true
Out:
    1. :true
```

## or

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a OR b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:or

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:or
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:or

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:or
```

## over

**Signature:** `a b -- a b a`

Copy the item in the second position on the stack to the top.

**Examples**

```
Expr: a,b,:over

 In:
    2. a
    1. b
Out:
    3. a
    2. b
    1. a
```

## pct

**Signature:** `? -- ?`

Shorthand equivalent to writing: `:dup,:sum,:div,100,:mul`

**Examples**

```
Expr: name,sps,:eq,(,nf.cluster,),:by,:pct

 In:
    1. name,sps,:eq,:sum,(,nf.cluster,),:by
Out:
    1. name,sps,:eq,:sum,(,nf.cluster,),:by,name,sps,:eq,:sum,:div,100.0,:const,:mul
```

## per-step

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Converts a line from a rate per second to a rate based on the step size of the graph.
This is useful for getting an estimate of the raw number of events for a given
interval.

**Examples**

```
Expr: 0,:per-step

 In:
    1. 0
Out:
    1. 0.0,:const,:per-step
```

```
Expr: 64,:per-step

 In:
    1. 64
Out:
    1. 64.0,:const,:per-step
```

```
Expr: -64,:per-step

 In:
    1. -64
Out:
    1. -64.0,:const,:per-step
```

## random

**Signature:** ` -- TimeSeriesExpr`

Sum/count

**Examples**

```
Expr: ,:random

 In:

Out:
    1. :random
```

## re

**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] =~ /^v/`.

> :warning: Regular expressions without a clear prefix force a full scan and should be
avoided.

**Examples**

```
Expr: name,DiscoveryStatus_(UP|DOWN),:re

 In:
    2. name
    1. DiscoveryStatus_(UP|DOWN)
Out:
    1. name,DiscoveryStatus_(UP|DOWN),:re
```

```
Expr: name,discoverystatus_(Up|Down),:re

 In:
    2. name
    1. discoverystatus_(Up|Down)
Out:
    1. name,discoverystatus_(Up|Down),:re
```

```
Expr: name,:re

 In:
    1. name
Out:
IllegalStateException: no matches for word ':re' with stack [String], candidates: [k:String v:String -- Query]
```

## reic

**Signature:** `k:String v:String -- Query`

Query expression that matches time series with `tags[k] =~ /^v/i`.

> :warning: This operation requires a full scan and should be avoided it at all
possible.

**Examples**

```
Expr: name,DiscoveryStatus_(UP|DOWN),:reic

 In:
    2. name
    1. DiscoveryStatus_(UP|DOWN)
Out:
    1. name,DiscoveryStatus_(UP|DOWN),:reic
```

```
Expr: name,discoverystatus_(Up|Down),:reic

 In:
    2. name
    1. discoverystatus_(Up|Down)
Out:
    1. name,discoverystatus_(Up|Down),:reic
```

```
Expr: name,:reic

 In:
    1. name
Out:
IllegalStateException: no matches for word ':reic' with stack [String], candidates: [k:String v:String -- Query]
```

## rolling-count

**Signature:** `TimeSeriesExpr n:Int -- TimeSeriesExpr`

Number of occurrences.

**Examples**

```
Expr: :random,0.4,:gt,5,:rolling-count

 In:
    2. :random,0.4,:const,:gt
    1. 5
Out:
    1. :random,0.4,:const,:gt,5,:rolling-count
```

## rot

**Signature:** `a ... b -- ... b a`

Rotate the stack so that the item at the bottom is now at the top.

**Examples**

```
Expr: a,b,c,d,:rot

 In:
    4. a
    3. b
    2. c
    1. d
Out:
    4. b
    3. c
    2. d
    1. a
```

## set

**Signature:** `k v -- `

Set the value of a variable.

**Examples**

```
Expr: k,v,:set

 In:
    2. k
    1. v
Out:

```

## sqrt

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the square root of the value from the
input time series.

**Examples**

```
Expr: 0,:sqrt

 In:
    1. 0
Out:
    1. 0.0,:const,:sqrt
```

```
Expr: 64,:sqrt

 In:
    1. 64
Out:
    1. 64.0,:const,:sqrt
```

```
Expr: -64,:sqrt

 In:
    1. -64
Out:
    1. -64.0,:const,:sqrt
```

## sset

**Signature:** `? -- ?`

Shorthand equivalent to writing: `:swap,:set`

**Examples**

```
Expr: a,b,:sset

 In:
    2. a
    1. b
Out:

```

## stack

**Signature:** `? -- ?`

Shorthand equivalent to writing: `stack,:ls`

**Examples**

```
Expr: 42,:stack

 In:
    1. 42
Out:
    1. 42.0,:const,stack,:ls
```

## stat

**Signature:** `TimeSeriesExpr String -- FilterExpr`

Create a summary line showing the value of the specified statistic for the input line.
Valid statistic values are `min`, `max`, `avg`, and `total`. For example:

 Input          |  0 |  5 |  1 |  3 |  1 |
----------------|----|----|----|----|----|
 `max,:stat`    |  5 |  5 |  5 |  5 |  5 |
 `min,:stat`    |  0 |  0 |  0 |  0 |  0 |
 `avg,:stat`    |  2 |  2 |  2 |  2 |  2 |
 `total,:stat`  | 10 | 10 | 10 | 10 | 10 |

When used with [filter](#filter) the corresponding `stat-$(name)` operation can be used
to simplify filtering based on stats.

```
name,requestsPerSecond,:eq,:sum,
:dup,max,:stat,50,:lt,
:over,min,:stat,100,:gt,
:or,:filter
```

Could be rewritten as:

```
name,requestsPerSecond,:eq,:sum,
:stat-max,50,:lt,:stat-min,100,:gt,:or,:filter
```

The `stat-min` and `stat-max` operations will get rewritten to be the corresponding
call to `stat` on the first expression passed to `filter`.

**Examples**

```
Expr: a,b,:eq,max,:stat

 In:
    2. a,b,:eq
    1. max
Out:
    1. a,b,:eq,:sum,max,:stat
```

## stat-avg

**Signature:** ` -- FilterExpr`

Represents the `avg,:stat` line when used with the filter operation.

**Examples**

```
Expr: ,:stat-avg

 In:

Out:
    1. :stat-avg
```

```
Expr: a,b,:eq,:stat-avg

 In:
    1. a,b,:eq
Out:
    2. a,b,:eq
    1. :stat-avg
```

## stat-avg-mf

**Signature:** `? -- ?`

Shorthand equivalent to writing: `avg,:stat`

**Examples**

```
Expr: 42,:stat-avg-mf

 In:
    1. 42
Out:
    1. 42.0,:const,avg,:stat
```

## stat-max

**Signature:** ` -- FilterExpr`

Represents the `max,:stat` line when used with the filter operation.

**Examples**

```
Expr: ,:stat-max

 In:

Out:
    1. :stat-max
```

```
Expr: a,b,:eq,:stat-max

 In:
    1. a,b,:eq
Out:
    2. a,b,:eq
    1. :stat-max
```

## stat-max-mf

**Signature:** `? -- ?`

Shorthand equivalent to writing: `max,:stat`

**Examples**

```
Expr: 42,:stat-max-mf

 In:
    1. 42
Out:
    1. 42.0,:const,max,:stat
```

## stat-min

**Signature:** ` -- FilterExpr`

Represents the `min,:stat` line when used with the filter operation.

**Examples**

```
Expr: ,:stat-min

 In:

Out:
    1. :stat-min
```

```
Expr: a,b,:eq,:stat-min

 In:
    1. a,b,:eq
Out:
    2. a,b,:eq
    1. :stat-min
```

## stat-min-mf

**Signature:** `? -- ?`

Shorthand equivalent to writing: `min,:stat`

**Examples**

```
Expr: 42,:stat-min-mf

 In:
    1. 42
Out:
    1. 42.0,:const,min,:stat
```

## stat-total

**Signature:** ` -- FilterExpr`

Represents the `total,:stat` line when used with the filter operation.

**Examples**

```
Expr: ,:stat-total

 In:

Out:
    1. :stat-total
```

```
Expr: a,b,:eq,:stat-total

 In:
    1. a,b,:eq
Out:
    2. a,b,:eq
    1. :stat-total
```

## sub

**Signature:** `TimeSeriesExpr TimeSeriesExpr -- TimeSeriesExpr`

Compute a new time series where each interval has the value `(a subtractNaN b)` where `a`
 and `b` are the corresponding intervals in the input time series.

**Examples**

```
Expr: name,sps,:eq,42,:sub

 In:
    2. name,sps,:eq
    1. 42
Out:
    1. name,sps,:eq,:sum,42.0,:const,:sub
```

```
Expr: name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:sub

 In:
    2. name,sps,:eq,:sum
    1. name,requestsPerSecond,:eq,:max,(,name,),:by
Out:
    1. name,sps,:eq,:sum,name,requestsPerSecond,:eq,:max,(,name,),:by,:sub
```

## sum

**Signature:** `Query -- DataExpr`

Compute the sum of all the time series that match the query. Sum is the default aggregate
used if a query is specified with no explicit aggregate function.

**Examples**

```
Expr: name,sps,:eq,:sum

 In:
    1. name,sps,:eq
Out:
    1. name,sps,:eq,:sum
```

## sum

**Signature:** `TimeSeriesExpr -- TimeSeriesExpr`

Compute the sum of all the time series that result from the previous expression.

**Examples**

```
Expr: name,sps,:eq,:sum,:sum

 In:
    1. name,sps,:eq,:sum
Out:
    1. name,sps,:eq,:sum
```

```
Expr: name,sps,:eq,:max,(,nf.cluster,),:by,:sum

 In:
    1. name,sps,:eq,:max,(,nf.cluster,),:by
Out:
    1. name,sps,:eq,:max,(,nf.cluster,),:by,:sum
```

## swap

**Signature:** `a b -- b a`

Swap the top two items on the stack.

**Examples**

```
Expr: a,b,:swap

 In:
    2. a
    1. b
Out:
    2. b
    1. a
```

## time

**Signature:** `String -- TimeSeriesExpr`

Generates a line based on the current time. Supported modes are secondOfMinute,
secondOfDay, minuteOfHour, minuteOfDay, hourOfDay, dayOfWeek, dayOfMonth, dayOfYear,
monthOfYear, yearOfCentury, yearOfEra, seconds (since epoch), or days (since epoch). The
mode can also be one of the [ChronoField values]
(https://docs.oracle.com/javase/8/docs/api/java/time/temporal/ChronoField.html).

**Examples**

```
Expr: hourOfDay,:time

 In:
    1. hourOfDay
Out:
    1. hourOfDay,:time
```

```
Expr: HOUR_OF_DAY,:time

 In:
    1. HOUR_OF_DAY
Out:
    1. HOUR_OF_DAY,:time
```

## trend

**Signature:** `TimeSeriesExpr window:Duration -- TimeSeriesExpr`

Moving average.

**Examples**

```
Expr: :random,PT5M,:trend

 In:
    2. :random
    1. PT5M
Out:
    1. :random,PT5M,:trend
```

```
Expr: :random,20m,:trend

 In:
    2. :random
    1. 20m
Out:
    1. :random,PT20M,:trend
```

## true

**Signature:** ` -- Query`

Query expression that matches all input time series.

**Examples**

```
Expr: ,:true

 In:

Out:
    1. :true
```

## vspan

**Signature:** `? -- ?`

Shorthand equivalent to writing: `vspan,:ls`

**Examples**

```
Expr: 42,:vspan

 In:
    1. 42
Out:
    1. 42.0,:const,vspan,:ls
```
