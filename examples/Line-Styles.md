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
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-line">:line</a>
  &s=e-1w
</pre>

![6b721706.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/6b721706.png)


## Area

Area will fill the space between the line and 0 on the Y-axis. The [alpha](style-alpha) setting
is just used to help visualize the overlap.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-area">:area</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/style-alpha">:alpha</a>
  &s=e-1w
</pre>

![6db6f5cf.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/6db6f5cf.png)


Similarly for negative values:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-neg">:neg</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-area">:area</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/style-alpha">:alpha</a>
  &s=e-1w
</pre>

![7d93abda.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/7d93abda.png)


## Stack

Stack is similar to [area](#area), but will stack the filled areas on top of each other.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1w
</pre>

![61f98443.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/61f98443.png)


Similarly for negative values:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-neg">:neg</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1w
</pre>

![6707c282.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/6707c282.png)


## Stacked Percentage

The [stack](#stack) style can be combined with the [:pct](math-pct) operator to get a stacked
percentage chart for a group by:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-pct">:pct</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1w
</pre>

![624757da.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/624757da.png)


## Vertical Span

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    100e3,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-vspan">:vspan</a>
  &s=e-1w
</pre>

![ea2b750e.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/ea2b750e.png)


## Combinations

## Layering