> :information_source: This page is partially generated and should not be updated directly.

## Single Line

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum
```

![000.png](http://netflix.github.io/atlas/images/wiki/examples/000.png)

## Multiple Lines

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

![001.png](http://netflix.github.io/atlas/images/wiki/examples/001.png)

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

![002.png](http://netflix.github.io/atlas/images/wiki/examples/002.png)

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

![003.png](http://netflix.github.io/atlas/images/wiki/examples/003.png)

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

![004.png](http://netflix.github.io/atlas/images/wiki/examples/004.png)

## Time Shift

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    (,0h,1d,1w,),(,name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    :swap,
    :offset,
    ),:each
```

This also adds an `$(atlas.offset)` variable for use in creating legends:

```
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    (,0h,1d,1w,),(,name,sps,:eq,
    nf.cluster,nccp-silverlight,:eq,
    :and,
    :sum,
    :swap,
    :offset,
    $(name) $(atlas.offset),:legend,
    ),:each
```
![005.png](http://netflix.github.io/atlas/images/wiki/examples/005.png)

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

![006.png](http://netflix.github.io/atlas/images/wiki/examples/006.png)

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

![007.png](http://netflix.github.io/atlas/images/wiki/examples/007.png)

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

![008.png](http://netflix.github.io/atlas/images/wiki/examples/008.png)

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

![009.png](http://netflix.github.io/atlas/images/wiki/examples/009.png)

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

![010.png](http://netflix.github.io/atlas/images/wiki/examples/010.png)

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

![011.png](http://netflix.github.io/atlas/images/wiki/examples/011.png)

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

![012.png](http://netflix.github.io/atlas/images/wiki/examples/012.png)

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

![013.png](http://netflix.github.io/atlas/images/wiki/examples/013.png)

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

![014.png](http://netflix.github.io/atlas/images/wiki/examples/014.png)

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

![015.png](http://netflix.github.io/atlas/images/wiki/examples/015.png)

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

![016.png](http://netflix.github.io/atlas/images/wiki/examples/016.png)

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

![017.png](http://netflix.github.io/atlas/images/wiki/examples/017.png)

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

![018.png](http://netflix.github.io/atlas/images/wiki/examples/018.png)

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

![019.png](http://netflix.github.io/atlas/images/wiki/examples/019.png)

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

![020.png](http://netflix.github.io/atlas/images/wiki/examples/020.png)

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

![021.png](http://netflix.github.io/atlas/images/wiki/examples/021.png)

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

![022.png](http://netflix.github.io/atlas/images/wiki/examples/022.png)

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

![023.png](http://netflix.github.io/atlas/images/wiki/examples/023.png)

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

![024.png](http://netflix.github.io/atlas/images/wiki/examples/024.png)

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

![025.png](http://netflix.github.io/atlas/images/wiki/examples/025.png)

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

![026.png](http://netflix.github.io/atlas/images/wiki/examples/026.png)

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

![027.png](http://netflix.github.io/atlas/images/wiki/examples/027.png)