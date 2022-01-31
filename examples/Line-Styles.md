> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

There are four [line styles](style-ls) available:

* [Line](#line)
* [Area](#area)
* [Stack](#stack)
* [Vertical Span](#vertical-span)

Multiple styles can be used in the same chart or combined with other operations.

* [Stacked Percentage](#stacked-percentage)
* [Combinations](#combinations)
* [Layering](#layering)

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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/dc5a5e0b.png" alt="dc5a5e0b.png" width="786px" height="328px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/efb8cdd5.png" alt="efb8cdd5.png" width="786px" height="328px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/64dbd6e9.png" alt="64dbd6e9.png" width="786px" height="328px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/f48f3cfe.png" alt="f48f3cfe.png" width="786px" height="328px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/d4b1b77b.png" alt="d4b1b77b.png" width="786px" height="328px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/3cae22de.png" alt="3cae22de.png" width="786px" height="328px"/>


## Vertical Span

The vertical span style converts non-zero to spans. This is often used to highlight some portion of
another line.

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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/3d0044d2.png" alt="3d0044d2.png" width="786px" height="328px"/>


## Combinations

Line styles can be combined, e.g., to highlight the portion of a line that is above a
threshold:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    500e3,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-vspan">:vspan</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/style-alpha">:alpha</a>,
    500e3
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/895218f6.png" alt="895218f6.png" width="786px" height="328px"/>


## Layering

The z-order is based on the order of the expression on the stack.

<pre>
/api/v1/graph?
  e=2015-03-10T13:13
  &no_legend=1
  &q=
    t,name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-set">:set</a>,
    t,<a href="https://github.com/Netflix/atlas/wiki/std-get">:get</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>,
    t,<a href="https://github.com/Netflix/atlas/wiki/std-get">:get</a>,
    1.1,<a href="https://github.com/Netflix/atlas/wiki/math-mul">:mul</a>,
    6h,<a href="https://github.com/Netflix/atlas/wiki/data-offset">:offset</a>,
    t,<a href="https://github.com/Netflix/atlas/wiki/std-get">:get</a>,
    4,<a href="https://github.com/Netflix/atlas/wiki/math-div">:div</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-2d
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/76adab2a.png" alt="76adab2a.png" width="786px" height="328px"/>
