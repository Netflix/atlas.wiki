## abs

**Signature:** TimeSeriesExpr -- TimeSeriesExpr

Creates a new time series that shows the absolute value of the corresponding intervals in
the input time series. For an interval the absolute value is computed using the same
rules as the java `Math.abs(double)` function.

**Examples**

```
 In:
    1. 42
Out:
    1. 42.0,:const
```

```
 In:
    2. 42
    1. -42
Out:
    2. 42
    1. 42.0,:const
```

```
 In:
    1. 0.0
Out:
    1. 0.0,:const
```

```
 In:
    1. NaN
Out:
    1. NaN,:const
```

## add

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Add time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 63.0,:const
```

## all

**Signature:** Query -- DataFunction

Return all time series that match the query.

**Examples**

```
 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:all
```

## alpha

**Signature:** TimeSeriesExpr -- PresentationSettings

Set the alpha channel to apply to the color of the previous expression.

**Examples**

```
 In:
    2. app,foo,:eq,:sum
    1. 40
Out:
    1. PresentationSettings(app,foo,:eq,:sum,Map(alpha -> 40.0))
```

## and

**Signature:** Query Query -- Query

Logical and of the two queries at the top of the stack.

**Examples**

```
 In:
    2. :false
    1. :false
Out:
    1. :false
```

```
 In:
    2. :false
    1. :true
Out:
    1. :false
```

```
 In:
    2. :true
    1. :true
Out:
    1. :true
```

## and

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

And time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 1.0,:const
```

## area

**Signature:** TimeSeriesExpr -- PresentationSettings

Renders with the area between the value and the x-axis filled.

**Examples**

```
 In:
    1. 42
Out:
    1. PresentationSettings(42.0,:const,Map(line-style -> area))
```

```
 In:
    1. app,foo,:eq,:sum
Out:
    1. PresentationSettings(app,foo,:eq,:sum,Map(line-style -> area))
```

## avg

**Signature:** Query -- MathFunction

Average all time series that match the query.

**Examples**

```
 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:sum,a,b,:eq,:count,:div
```

## by

**Signature:** AggregateFunction -- DataFunction

Return all time series that match the query.

**Examples**

```
 In:
    2. a,b,:eq
    1. List(a)
Out:
    1. a,b,:eq,:sum,(,a,),:by
```

```
 In:
    2. a,b,:eq,:max
    1. List(a)
Out:
    1. a,b,:eq,:max,(,a,),:by
```

## by

**Signature:** MathFunction List -- MathFunction

Average all time series that match the query.

**Examples**

```
 In:
    2. a,b,:eq,:sum,42.0,:const,:div
    1. List(a)
Out:
    1. a,b,:eq,:sum,(,a,),:by,42.0,:const,:div
```

```
 In:
    2. a,b,:eq,:sum,a,b,:eq,:count,:div
    1. List(a, b)
Out:
    1. a,b,:eq,:sum,(,a,b,),:by,a,b,:eq,:count,(,a,b,),:by,:div
```

## cf-avg

**Signature:**  -- ConsolidationFunction

Consolidate datapoints using avg.

**Examples**

```
 In:

Out:
    1. :cf-avg
```

## cf-max

**Signature:**  -- ConsolidationFunction

Consolidate datapoints using max.

**Examples**

```
 In:

Out:
    1. :cf-max
```

## cf-min

**Signature:**  -- ConsolidationFunction

Consolidate datapoints using min.

**Examples**

```
 In:

Out:
    1. :cf-min
```

## cf-sum

**Signature:**  -- ConsolidationFunction

Consolidate datapoints using sum.

**Examples**

```
 In:

Out:
    1. :cf-sum
```

## color

**Signature:** TimeSeriesExpr -- PresentationSettings

Set the color to use for the results of the previous expression.

**Examples**

```
 In:
    2. 42
    1. fff
Out:
    1. PresentationSettings(42.0,:const,Map(color -> fff))
```

```
 In:
    2. app,foo,:eq,:sum
    1. ff0000
Out:
    1. PresentationSettings(app,foo,:eq,:sum,Map(color -> ff0000))
```

```
 In:
    2. 42
    1. 40ff0000
Out:
    1. PresentationSettings(42.0,:const,Map(color -> 40ff0000))
```

## const

**Signature:**  -- MathFunction

Time series with a constant value for all time.

**Examples**

```
 In:
    1. 42
Out:
    1. 42.0,:const
```

```
 In:
    1. 42e6
Out:
    1. 4.2E7,:const
```

## count

**Signature:** Query -- AggregateFunction

Count all time series that match the query.

**Examples**

```
 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:count
```

```
 In:
    2. a,b,:eq
    1. :cf-sum
Out:
    1. a,b,:eq,:cf-sum,:count
```

## cq

**Signature:** Expr Query -- Expr

Recursive apply a common query to all queries in another expression.

**Examples**

```
 In:
    2. a,b,:eq,:sum,a,b,:eq,:count,:div,4.0,:const,:mul,a,c,:eq,:count,:div
    1. b,d,:eq
Out:
    1. a,b,:eq,b,d,:eq,:and,:sum,a,b,:eq,b,d,:eq,:and,:count,:div,4.0,:const,:mul,a,c,:eq,b,d,:eq,:and,:count,:div
```

## div

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Divide time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 2.0,:const
```

## drop

**Signature:** AggregateFunction -- DataFunction

Return all time series that match the query.

**Examples**

```
 In:
    2. a,b,:eq
    1. List(a)
Out:
    1. a,b,:eq,:sum,(,a,),:drop
```

```
 In:
    2. a,b,:eq,:max
    1. List(a)
Out:
    1. a,b,:eq,:max,(,a,),:drop
```

## eq

**Signature:** k:String v:String -- Query

Query that matches tag sets with the specified key=value pair.

**Examples**

```
 In:
    2. app
    1. foo
Out:
    1. app,foo,:eq
```

## fadd

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Add time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 63.0,:const
```

## false

**Signature:** * -- * Query

Create a query that matches no tag sets.

**Examples**

```
 In:

Out:
    1. :false
```

## fdiv

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Divide time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 2.0,:const
```

## fgt

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Compare time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 1.0,:const
```

## flt

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Compare time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 0.0,:const
```

## fmul

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Multiply time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 882.0,:const
```

## fsub

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Subtract time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 21.0,:const
```

## gt

**Signature:** k:String v:String -- Query

Query that matches tag sets where tags(k) > v.

**Examples**

```
 In:
    2. app
    1. foo
Out:
    1. app,foo,:gt
```

## gt

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Compare time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 1.0,:const
```

## has

**Signature:** String -- Query

Query that matches tag sets with the specified key.

**Examples**

```
 In:
    1. app
Out:
    1. app,:has
```

## in

**Signature:** k:String vs:List[String] -- Query

Logical or of the two queries at the top of the stack.

**Examples**

```
 In:
    2. a
    1. List(b, c, d)
Out:
    1. a,b,:eq,a,c,:eq,:or,a,d,:eq,:or
```

```
 In:
    2. ERROR:a
    1. List()
Out:
IllegalArgumentException: must have at least one value for :in
```

## keep

**Signature:** AggregateFunction -- DataFunction

Return all time series that match the query.

**Examples**

```
 In:
    2. a,b,:eq
    1. List(a)
Out:
    1. a,b,:eq,:sum,(,a,),:keep
```

```
 In:
    2. a,b,:eq,:max
    1. List(a)
Out:
    1. a,b,:eq,:max,(,a,),:keep
```

## line

**Signature:** TimeSeriesExpr -- PresentationSettings

Renders as a simple line.

**Examples**

```
 In:
    1. 42
Out:
    1. PresentationSettings(42.0,:const,Map(line-style -> line))
```

```
 In:
    1. app,foo,:eq,:sum
Out:
    1. PresentationSettings(app,foo,:eq,:sum,Map(line-style -> line))
```

## lt

**Signature:** k:String v:String -- Query

Query that matches tag sets where tags(k) < v.

**Examples**

```
 In:
    2. app
    1. foo
Out:
    1. app,foo,:lt
```

## lt

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Compare time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 0.0,:const
```

## max

**Signature:** Query -- AggregateFunction

Max of all time series that match the query.

**Examples**

```
 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:max
```

## min

**Signature:** Query -- AggregateFunction

Min of all time series that match the query.

**Examples**

```
 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:min
```

## mul

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Multiply time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 882.0,:const
```

## neg

**Signature:** TimeSeriesExpr -- TimeSeriesExpr

Negate value of time series.

**Examples**

```
 In:
    1. 42
Out:
    1. -42.0,:const
```

```
 In:
    2. 42
    1. -42
Out:
    2. 42
    1. 42.0,:const
```

```
 In:
    1. 0.0
Out:
    1. -0.0,:const
```

```
 In:
    1. NaN
Out:
    1. NaN,:const
```

## not

**Signature:** Query -- Query

Inverts the query at the top of the stack.

**Examples**

```
 In:
    1. :true
Out:
    1. :false
```

```
 In:
    1. :false
Out:
    1. :true
```

```
 In:
    1. a,:has
Out:
    1. a,:has,:not
```

## offset

**Signature:** Expr Duration -- Expr

Recursively apply a time shift to all data functions in the expression.

**Examples**

```
 In:
    2. a,b,:eq
    1. 1w
Out:
    1. a,b,:eq,:sum,PT604800S,:offset
```

```
 In:
    2. a,b,:eq
    1. List(0h, 1w)
Out:
    1. List(a,b,:eq,:sum, a,b,:eq,:sum,PT604800S,:offset)
```

```
 In:
    3. a,b,:eq,:sum,a,b,:eq,:count,:div,4.0,:const,:mul,a,c,:eq,:count,:div
    2. b,d,:eq
    1. 1d
Out:
    2. a,b,:eq,:sum,a,b,:eq,:count,:div,4.0,:const,:mul,a,c,:eq,:count,:div
    1. b,d,:eq,:sum,PT86400S,:offset
```

## or

**Signature:** Query Query -- Query

Logical or of the two queries at the top of the stack.

**Examples**

```
 In:
    2. :false
    1. :false
Out:
    1. :false
```

```
 In:
    2. :false
    1. :true
Out:
    1. :true
```

```
 In:
    2. :true
    1. :true
Out:
    1. :true
```

## or

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Or time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 1.0,:const
```

## re

**Signature:** k:String v:String -- Query

Query that matches tag sets with the specified key=/pattern/ pair.

**Examples**

```
 In:
    2. app
    1. foo.*
Out:
    1. app,foo.*,:re
```

```
 In:
    2. ERROR:app
    1. abc[
Out:
PatternSyntaxException: Unclosed character class near index 4
^abc[
    ^
```

## reic

**Signature:** k:String v:String -- Query

Query that matches tag sets with the specified key=/pattern/i pair.

**Examples**

```
 In:
    2. app
    1. foo.*
Out:
    1. app,foo.*,:reic
```

## rolling-count

**Signature:** TimeSeriesExpr -- MathFunction

Number of non-zero values in the previous N intervals.

**Examples**

```
 In:
    2. 42
    1. 3
Out:
    1. 42.0,:const,3,:rolling-count
```

```
 In:
    1. ERROR:42
Out:
IllegalArgumentException: no matching definition of word :rolling-count with current stack [ERROR:42], candidates are [TimeSeriesExpr -- MathFunction]
```

## sqrt

**Signature:** TimeSeriesExpr -- TimeSeriesExpr

Square root of the value of time series.

**Examples**

```
 In:
    1. 42
Out:
    1. 6.48074069840786,:const
```

```
 In:
    2. 42
    1. -42
Out:
    2. 42
    1. NaN,:const
```

```
 In:
    1. 0.0
Out:
    1. 0.0,:const
```

```
 In:
    1. NaN
Out:
    1. NaN,:const
```

## stack

**Signature:** TimeSeriesExpr -- PresentationSettings

Renders as an area stacked on the previous line.

**Examples**

```
 In:
    1. 42
Out:
    1. PresentationSettings(42.0,:const,Map(line-style -> stack))
```

```
 In:
    1. app,foo,:eq,:sum
Out:
    1. PresentationSettings(app,foo,:eq,:sum,Map(line-style -> stack))
```

## sub

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Subtract time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 21.0,:const
```

## sum

**Signature:** Query -- AggregateFunction

Sum all time series that match the query.

**Examples**

```
 In:
    1. a,b,:eq
Out:
    1. a,b,:eq,:sum
```

```
 In:
    2. a,b,:eq
    1. :cf-sum
Out:
    1. a,b,:eq,:cf-sum,:sum
```

## true

**Signature:** * -- * Query

Create a query that matches all tag sets.

**Examples**

```
 In:

Out:
    1. :true
```

## xor

**Signature:** TimeSeriesExpr TimeSeriesExpr -- MathFunction

Xor time series.

**Examples**

```
 In:
    2. 42.0,:const
    1. 21.0,:const
Out:
    1. 0.0,:const
```