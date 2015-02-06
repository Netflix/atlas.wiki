
## Single Line

Sample graph showing a single line representing the number of starts per second (SPS) for a cluster called `nccp-silverlight`.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>
</pre>

![6ae771f3.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6ae771f3.png)


## Multiple Lines

This updates the single line example and adds another line representing the number of starts per second for the cluster `nccp-xbox`. In addition the line style for the second line is set to [area](Stack-Language-Reference#area).

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-xbox,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>
</pre>

![b5f94054.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/b5f94054.png)


## Time Zone

The graphs for this example are not pinned to a fixed end time, so the default of now is used. The graph below is using the default timezone of `US/Pacific`:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-xbox,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>
  &s=e-1d
</pre>

![916d24ce.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/916d24ce.png)


Same graph, but with the timezone set to `UTC`:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-xbox,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>
  &s=e-1d
  &tz=UTC
</pre>

![b345b540.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/b345b540.png)


## Customizing Line Colors and Legend Text

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    000000,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#color">:color</a>,
    silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-xbox,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    ccccff,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#color">:color</a>,
    xbox,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &s=e-1w
</pre>

![7a3e55ca.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/7a3e55ca.png)


## Time Shift

A common use-case is to compare a given line with a shifted line to compare week-over-week or day-over-day. 

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    1w,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#offset">:offset</a>
</pre>

![d257131e.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d257131e.png)


The `$(atlas.offset)` variable can be used to show the offset in a custom legend:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    1w,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#list">:list</a>,
    (,$nf.cluster (offset=$atlas.offset),<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    ),<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#each">:each</a>
</pre>

![94373b2a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/94373b2a.png)


## Group By and Stack

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-.*,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#re">:re</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#by">:by</a>,
    $nf.cluster,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &stack=1
</pre>

![a383437d.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/a383437d.png)


## Percentages

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-.*,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#re">:re</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#pct">:pct</a>,
    $nf.cluster,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &stack=1
</pre>

![41d6a026.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/41d6a026.png)


## Upper and Lower Bounds

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &l=0
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-.*,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#re">:re</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#by">:by</a>,
    $nf.cluster,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &stack=1
  &u=500000
</pre>

![0e0f9bf9.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0e0f9bf9.png)


## Basic Math and Logarithmic Axis

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#count">:count</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#div">:div</a>,
    average,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    sum,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    count,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
</pre>

![f177a5ec.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/f177a5ec.png)


<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &o=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#count">:count</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#div">:div</a>,
    average,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    sum,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    count,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
</pre>

![6484015b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6484015b.png)


## Average

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#avg">:avg</a>,
    avg sps for silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
</pre>

![7859142f.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/7859142f.png)


## Titles and Legends

Graph with a custom title, y-axis label, and suppressed legend.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#avg">:avg</a>,
    avg sps for silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &s=e-1w
  &title=Silverlight SPS
  &ylabel=Starts per second
</pre>

![0a8af54a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0a8af54a.png)


## Line on Area

Area must be drawn first or line will be covered up.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    10000,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>
</pre>

![d7cf8448.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d7cf8448.png)


## Stacked Areas plus a Line

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-ps3,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#stack">:stack</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#avg">:avg</a>,
    1000,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#mul">:mul</a>
</pre>

![5ba1c64a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/5ba1c64a.png)


## Transparency

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    10000,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>,
    400000ff,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#color">:color</a>
</pre>

![a5f7867c.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/a5f7867c.png)


<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    10000,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#alpha">:alpha</a>
</pre>

![c4246583.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/c4246583.png)


## Double Exponential Smoothing

Delta between actual and predicted shown as area:

<pre>
/api/v1/graph?
  e=2012-01-01T12:00
  &h=150
  &l=0
  &q=
    nf.cluster,alerttest,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    name,requestsPerSecond,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#des-simple">:des-simple</a>,
    0.9,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#mul">:mul</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#2over">:2over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sub">:sub</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#abs">:abs</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#alpha">:alpha</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    $name,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    prediction,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    delta,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &s=e-12h
  &tz=UTC
  &w=750
</pre>

![f4d9672c.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/f4d9672c.png)


Vertical spans showing outliers:

<pre>
/api/v1/graph?
  e=2012-01-01T12:00
  &h=150
  &l=0
  &q=
    nf.cluster,alerttest,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    name,requestsPerSecond,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#des-simple">:des-simple</a>,
    0.9,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#mul">:mul</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#2over">:2over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#lt">:lt</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    $name,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    prediction,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#vspan">:vspan</a>,
    60,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#alpha">:alpha</a>,
    alert triggered,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &s=e-12h
  &tz=UTC
  &w=750
</pre>

![d6799d2b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d6799d2b.png)


## Math with Time Shifts

Basic example, subtract value from 1 week ago with current value:

<pre>
/api/v1/graph?
  e=2012-01-01T12:00
  &h=150
  &q=
    nf.cluster,alerttest,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    name,requestsPerSecond,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    1w,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sub">:sub</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>,
    delta week over week,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &s=e-12h
  &tz=UTC
  &w=750
</pre>

![0c912444.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0c912444.png)


Compute average for the previous 3 weeks and show percentage of the change:

<pre>
/api/v1/graph?
  e=2012-01-01T12:00
  &h=150
  &q=
    nf.cluster,alerttest,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    name,requestsPerSecond,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    1w,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    2w,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    3w,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    3,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#div">:div</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#2over">:2over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sub">:sub</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#abs">:abs</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#div">:div</a>,
    100,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#mul">:mul</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    requestsPerSecond,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    average for previous 3 weeks,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#alpha">:alpha</a>,
    percent delta,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &s=e-12h
  &tz=UTC
  &w=750
</pre>

![2ba97cdd.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/2ba97cdd.png)


Same as the previous graph, but with the start time adjusted to show the week after the big drop:

<pre>
/api/v1/graph?
  e=2012-01-08T12:00
  &h=150
  &q=
    nf.cluster,alerttest,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    name,requestsPerSecond,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    1w,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    2w,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    3w,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    3,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#div">:div</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#2over">:2over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sub">:sub</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#abs">:abs</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#div">:div</a>,
    100,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#mul">:mul</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    requestsPerSecond,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    average for previous 3 weeks,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#alpha">:alpha</a>,
    percent delta,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &s=e-12h
  &tz=UTC
  &w=750
</pre>

![0a55e1e8.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0a55e1e8.png)


## Smoothing a Line

Suppose you have a line that is quite rough, for example:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &h=100
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    type,high-noise,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>
  &s=e-12h
  &w=750
</pre>

![dc8a7184.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/dc8a7184.png)


One option is to apply a smoothing function, currently we support DES and trend which computes a rolling average for a given time window. DES example:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &h=100
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    type,high-noise,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    10,0.145,0.01,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#des">:des</a>
  &s=e-12h
  &w=750
</pre>

![6b952eea.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6b952eea.png)


Trend example:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &h=300
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-ps3,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#avg">:avg</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    5m,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#trend">:trend</a>,
    100,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    5m trend,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    10m,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#trend">:trend</a>,
    200,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    10m trend,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    20m,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#trend">:trend</a>,
    300,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    20m trend,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    original line,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#-rot">:-rot</a>
  &s=e-12h
  &w=750
</pre>

![f9c1a4c3.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/f9c1a4c3.png)


You can also smooth out the line by applying a larger step size, note this applies to all data on a given graph. For example, the same line at a 5 minute step:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &h=100
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    type,high-noise,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>
  &s=e-12h
  &step=PT5M
  &w=750
</pre>

![b1e816d2.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/b1e816d2.png)


At a 20 minute step:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &h=100
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    type,high-noise,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>
  &s=e-12h
  &step=PT20M
  &w=750
</pre>

![6a12edf6.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6a12edf6.png)


## Multiple Y Axis

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.node,alert1,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    nf.node,alert1,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#count">:count</a>,
    1,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#axis">:axis</a>
  &ylabel.0=Axis 0
  &ylabel.1=Axis 1
</pre>

![638a8309.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/638a8309.png)

