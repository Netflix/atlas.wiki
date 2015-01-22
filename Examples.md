
## Single Line

Sample graph showing a single line representing the number of starts per second (SPS) for a cluster called `nccp-silverlight`.

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum
```

![6ae771f3.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6ae771f3.png)


## Multiple Lines

This updates the single line example and adds another line representing the number of starts per second for the cluster `nccp-xbox`. In addition the line style for the second line is set to [area](Stack-Language-Reference#area).

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    name,sps,:eq,
    nf.cluster,nccp-xbox,:eq,
    :and,
    :sum,
    :area
```

![b5f94054.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/b5f94054.png)


## Time Zone

The graphs for this example are not pinned to a fixed end time, so the default of now is used. The graph below is using the default timezone of `US/Pacific`:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    name,sps,:eq,
    nf.cluster,nccp-xbox,:eq,
    :and,
    :sum,
    :area
  &s=e-1d
```

![916d24ce.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/916d24ce.png)


Same graph, but with the timezone set to `UTC`:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    name,sps,:eq,
    nf.cluster,nccp-xbox,:eq,
    :and,
    :sum,
    :area
  &s=e-1d
  &tz=UTC
```

![b345b540.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/b345b540.png)


## Customizing Line Colors and Legend Text

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    000000,:color,
    silverlight,:legend,
    name,sps,:eq,
    nf.cluster,nccp-xbox,:eq,
    :and,
    :sum,
    ccccff,:color,
    xbox,:legend
  &s=e-1w
```

![7a3e55ca.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/7a3e55ca.png)


## Time Shift

A common use-case is to compare a given line with a shifted line to compare week-over-week or day-over-day. 

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    :dup,
    1w,:offset
```

![d257131e.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d257131e.png)


The `$(atlas.offset)` variable can be used to show the offset in a custom legend:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    :dup,
    1w,:offset,
    :list,
    (,$nf.cluster (offset=$atlas.offset),),:legend,
    ),:each
```

![02bcda7a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/02bcda7a.png)


## Group By and Stack

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-.*,:re,
    :and,
    :sum,
    (,nf.cluster,),:by,
    $nf.cluster,:legend
  &stack=1
```

![a383437d.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/a383437d.png)


## Percentages

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-.*,:re,
    :and,
    :sum,
    (,nf.cluster,),:by,
    :pct,
    $nf.cluster,:legend
  &stack=1
```

![41d6a026.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/41d6a026.png)


## Upper and Lower Bounds

```
/api/v1/graph?
  e=2012-01-01T00:00
  &l=0
  &q=
    name,sps,:eq,
    nf.cluster,nccp-.*,:re,
    :and,
    :sum,
    (,nf.cluster,),:by,
    $nf.cluster,:legend
  &stack=1
  &u=500000
```

![0e0f9bf9.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0e0f9bf9.png)


## Basic Math and Logarithmic Axis

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :dup,
    :sum,
    :swap,
    :count,
    :over,
    :over,
    :div,
    average,:legend,
    :rot,
    sum,:legend,
    :rot,
    count,:legend
```

![f177a5ec.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/f177a5ec.png)


```
/api/v1/graph?
  e=2012-01-01T00:00
  &o=1
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :dup,
    :sum,
    :swap,
    :count,
    :over,
    :over,
    :div,
    average,:legend,
    :rot,
    sum,:legend,
    :rot,
    count,:legend
```

![6484015b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6484015b.png)


## Average

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :avg,
    avg sps for silverlight,:legend
```

![7859142f.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/7859142f.png)


## Titles and Legends

Graph with a custom title, y-axis label, and suppressed legend.

```
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :avg,
    avg sps for silverlight,:legend
  &s=e-1w
  &title=Silverlight SPS
  &ylabel=Starts per second
```

![0a8af54a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0a8af54a.png)


## Line on Area

Area must be drawn first or line will be covered up.

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,:eq,
    name,sps,:eq,
    :and,
    :sum,
    :dup,
    10000,:add,
    :area,
    :swap
```

![d7cf8448.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d7cf8448.png)


## Stacked Areas plus a Line

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    :area,
    name,sps,:eq,
    nf.cluster,nccp-ps3,:eq,
    :and,
    :sum,
    :stack,
    name,sps,:eq,
    :avg,
    1000,:mul
```

![5ba1c64a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/5ba1c64a.png)


## Transparency

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,:eq,
    name,sps,:eq,
    :and,
    :sum,
    :dup,
    10000,:add,
    :area,
    400000ff,:color
```

![a5f7867c.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/a5f7867c.png)


```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,:eq,
    name,sps,:eq,
    :and,
    :sum,
    :dup,
    10000,:add,
    :area,
    40,:alpha
```

![c4246583.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/c4246583.png)


## Double Exponential Smoothing

Delta between actual and predicted shown as area:

```
/api/v1/graph?
  e=2012-01-01T12:00
  &h=150
  &l=0
  &q=
    nf.cluster,alerttest,:eq,
    name,requestsPerSecond,:eq,
    :and,
    :sum,
    :dup,
    :des-simple,
    0.9,:mul,
    :2over,
    :sub,
    :abs,
    :area,
    40,:alpha,
    :rot,
    $name,:legend,
    :rot,
    prediction,:legend,
    :rot,
    delta,:legend
  &s=e-12h
  &tz=UTC
  &w=750
```

![f4d9672c.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/f4d9672c.png)


Vertical spans showing outliers:

```
/api/v1/graph?
  e=2012-01-01T12:00
  &h=150
  &l=0
  &q=
    nf.cluster,alerttest,:eq,
    name,requestsPerSecond,:eq,
    :and,
    :sum,
    :dup,
    :des-simple,
    0.9,:mul,
    :2over,
    :lt,
    :rot,
    $name,:legend,
    :rot,
    prediction,:legend,
    :rot,
    :vspan,
    60,:alpha,
    alert triggered,:legend
  &s=e-12h
  &tz=UTC
  &w=750
```

![d6799d2b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d6799d2b.png)


## Math with Time Shifts

Basic example, subtract value from 1 week ago with current value:

```
/api/v1/graph?
  e=2012-01-01T12:00
  &h=150
  &q=
    nf.cluster,alerttest,:eq,
    name,requestsPerSecond,:eq,
    :and,
    :sum,
    :dup,
    1w,:offset,
    :sub,
    :area,
    delta week over week,:legend
  &s=e-12h
  &tz=UTC
  &w=750
```

![0c912444.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0c912444.png)


Compute average for the previous 3 weeks and show percentage of the change:

```
/api/v1/graph?
  e=2012-01-01T12:00
  &h=150
  &q=
    nf.cluster,alerttest,:eq,
    name,requestsPerSecond,:eq,
    :and,
    :sum,
    :dup,
    1w,:offset,
    :over,
    2w,:offset,
    :add,
    :over,
    3w,:offset,
    :add,
    3,:div,
    :2over,
    :swap,
    :over,
    :sub,
    :abs,
    :swap,
    :div,
    100,:mul,
    :rot,
    requestsPerSecond,:legend,
    :rot,
    average for previous 3 weeks,:legend,
    :rot,
    :area,
    40,:alpha,
    percent delta,:legend
  &s=e-12h
  &tz=UTC
  &w=750
```

![2ba97cdd.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/2ba97cdd.png)


Same as the previous graph, but with the start time adjusted to show the week after the big drop:

```
/api/v1/graph?
  e=2012-01-08T12:00
  &h=150
  &q=
    nf.cluster,alerttest,:eq,
    name,requestsPerSecond,:eq,
    :and,
    :sum,
    :dup,
    1w,:offset,
    :over,
    2w,:offset,
    :add,
    :over,
    3w,:offset,
    :add,
    3,:div,
    :2over,
    :swap,
    :over,
    :sub,
    :abs,
    :swap,
    :div,
    100,:mul,
    :rot,
    requestsPerSecond,:legend,
    :rot,
    average for previous 3 weeks,:legend,
    :rot,
    :area,
    40,:alpha,
    percent delta,:legend
  &s=e-12h
  &tz=UTC
  &w=750
```

![0a55e1e8.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0a55e1e8.png)


## Smoothing a Line

Suppose you have a line that is quite rough, for example:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &h=100
  &no_legend=1
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    type,high-noise,:eq,
    :and,
    :sum
  &s=e-12h
  &w=750
```

![dc8a7184.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/dc8a7184.png)


One option is to apply a smoothing function, currently we support DES and trend which computes a rolling average for a given time window. DES example:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &h=100
  &no_legend=1
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    type,high-noise,:eq,
    :and,
    :sum,
    10,0.145,0.01,:des
  &s=e-12h
  &w=750
```

![6b952eea.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6b952eea.png)


Trend example:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &h=300
  &q=
    name,sps,:eq,
    nf.cluster,nccp-ps3,:eq,
    :and,
    :avg,
    :dup,
    :dup,
    :dup,
    5m,:trend,
    100,:add,
    5m trend,:legend,
    :rot,
    10m,:trend,
    200,:add,
    10m trend,:legend,
    :rot,
    20m,:trend,
    300,:add,
    20m trend,:legend,
    :rot,
    original line,:legend,
    :-rot
  &s=e-12h
  &w=750
```

![f9c1a4c3.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/f9c1a4c3.png)


You can also smooth out the line by applying a larger step size, note this applies to all data on a given graph. For example, the same line at a 5 minute step:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &h=100
  &no_legend=1
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    type,high-noise,:eq,
    :and,
    :sum
  &s=e-12h
  &step=PT5M
  &w=750
```

![b1e816d2.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/b1e816d2.png)


At a 20 minute step:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &h=100
  &no_legend=1
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    type,high-noise,:eq,
    :and,
    :sum
  &s=e-12h
  &step=PT20M
  &w=750
```

![6a12edf6.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6a12edf6.png)


## Multiple Y Axis

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.node,alert1,:eq,
    :sum,
    nf.node,alert1,:eq,
    :count,
    1,:axis
  &ylabel.0=Axis 0
  &ylabel.1=Axis 1
```

![638a8309.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/638a8309.png)

