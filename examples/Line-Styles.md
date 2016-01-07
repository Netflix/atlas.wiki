There are four [line styles](style-ls) available:

* [Line](#line)
* [Area](#area)
* [Stack](#stack)
* [Vertical Span](#vertical-span)

## Line

The default style is line.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-line">:line</a>
  &s=e-1w
</pre>

![dc5a5e0b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/dc5a5e0b.png)


## Area

Area will fill the space between the line and 0 on the Y-axis. The [alpha](style-alpha) setting
is just used to help visualize the overlap.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-area">:area</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/style-alpha">:alpha</a>
  &s=e-1w
</pre>

![efb8cdd5.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/efb8cdd5.png)


Similarly for negative values:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-neg">:neg</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-area">:area</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/style-alpha">:alpha</a>
  &s=e-1w
</pre>

![64dbd6e9.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/64dbd6e9.png)


## Stack

Stack is similar to [area](#area), but will stack the filled areas on top of each other.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1w
</pre>

![f48f3cfe.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/f48f3cfe.png)


Similarly for negative values:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-neg">:neg</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1w
</pre>

![d4b1b77b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/d4b1b77b.png)


## Stacked Percentage

The [stack](#stack) style can be combined with the [:pct](math-pct) operator to get a stacked
percentage chart for a group by:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-pct">:pct</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1w
</pre>

![3cae22de.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/3cae22de.png)


## Vertical Span

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    500e3,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-vspan">:vspan</a>
  &s=e-1w
</pre>

![3d0044d2.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/3d0044d2.png)


## Combinations

## Layering