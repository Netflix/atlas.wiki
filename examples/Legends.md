> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

Options for adjusting legend:

* [Automatic](#automatic)
* [Explicit](#explicit)
* [Variables](#variables)
* [Disable](#disable)
* [Disable Stats](#disable-stats)
* [Sorting](#sorting)

## Automatic

If no [explicit](#explicit) legend is specified, then the system will generate an automatic
legend that summarizes the expression. There is no particular guarantee about what it will contain
and in some cases it is difficult to generate a usable legend automatically. Example:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    hourOfDay,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    100,<a href="https://github.com/Netflix/atlas/wiki/math-mul">:mul</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-add">:add</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/ed484739.png" alt="ed484739.png" width="786px" height="421px"/>


## Explicit

The legend for a line can be explicitly set using the [:legend](style-legend) operator.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    hourOfDay,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    100,<a href="https://github.com/Netflix/atlas/wiki/math-mul">:mul</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-add">:add</a>,
    time+value,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/05432587.png" alt="05432587.png" width="786px" height="421px"/>


## Variables

Tag keys can be used as variables to plug values into the legend. This is useful when working
with group by operations to customize the legend for each output. The variable can be expressed
as a `$` followed by the tag key if it is the only part of the legend:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    $nf.cluster,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/0cb540cc.png" alt="0cb540cc.png" width="786px" height="701px"/>


Or as `$(` the tag key and a closing `)` if combined with other text:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    cluster+$(nf.cluster)+sps,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/00c14352.png" alt="00c14352.png" width="786px" height="701px"/>


## Disable

Legends can be disabled using the `no_legend` graph parameter.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/9758b779.png" alt="9758b779.png" width="786px" height="328px"/>


## Disable Stats

You can also save veritical space and keep the legend by disabling the summary stats shown in the
legend using the `no_legend_stats` graph parameter.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend_stats=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/a97fe295.png" alt="a97fe295.png" width="786px" height="467px"/>


## Sorting

By default the legend for an [axis](Multi-Y) will be ordered based on the order of the
expressions on the stack. If an expression results in multple lines, i.e. a
[group by](Basics#group-by), then they will be sorted by the label.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    120e3,threshold,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-12h
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/82fb10d5.png" alt="82fb10d5.png" width="786px" height="757px"/>


### Overall

To sort all lines on a given axis using a different [mode](#sorting-modes) use the `sort` URL
parameter.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    120e3,threshold,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-12h
  &sort=max
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/5de8cb2f.png" alt="5de8cb2f.png" width="786px" height="757px"/>


To change it to descending order use the `order` parameter, e.g.:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &order=desc
  &q=
    120e3,threshold,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-12h
  &sort=max
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/eb3d245b.png" alt="eb3d245b.png" width="786px" height="757px"/>


### Group By Expression

If more control is needed, then sorting can be applied to a particular group by expression. This
can be useful for things like alerting visualizations where some common lines like the threshold
and trigger indicator should be pinned to the top, but it is desirable to sort other results
based on a stat like `max`. For example:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    120e3,threshold,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-max">:max</a>,
    120e3,<a href="https://github.com/Netflix/atlas/wiki/math-gt">:gt</a>,
    30,<a href="https://github.com/Netflix/atlas/wiki/style-alpha">:alpha</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-vspan">:vspan</a>,
    trigger,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-swap">:swap</a>,
    max,<a href="https://github.com/Netflix/atlas/wiki/style-sort">:sort</a>,
    desc,<a href="https://github.com/Netflix/atlas/wiki/style-order">:order</a>,
    $nf.cluster,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>
  &s=e-12h
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/67cf0b0e.png" alt="67cf0b0e.png" width="786px" height="813px"/>


### Sorting Modes

* `legend`: alphabetically based on the label used in the legend. This is the default.
* `min`: using the minimum value shown the legend stats.
* `max`: using the maximum value shown the legend stats.
* `avg`: using the average value shown the legend stats.
* `count`: using the count value shown the legend stats.
* `total`: using the total value shown the legend stats.
* `last`: using the last value shown the legend stats.

### Sorting Order

* `asc`: use ascending order. This is the default.
* `desc`: used descending order.