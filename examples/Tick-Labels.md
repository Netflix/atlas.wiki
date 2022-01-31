> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

The following tick label modes are supported:

* [decimal](#decimal)
* [binary](#binary)
* [off](#off)

## Decimal

This is the default mode. Y-axis tick labels will be formatted using the
[metric prefix](https://en.wikipedia.org/wiki/Metric_prefix) to indicate the magnitude for
values that are greater than one thousand or less than one.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1w
  &tick_labels=decimal
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/1213ed29.png" alt="1213ed29.png" width="786px" height="701px"/>


Really large values will fallback to scientific notation, e.g.:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    1e180,<a href="https://github.com/Netflix/atlas/wiki/math-mul">:mul</a>
  &s=e-1w
  &tick_labels=decimal
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/0f414a3e.png" alt="0f414a3e.png" width="786px" height="701px"/>


## Binary

For values such as memory sizes it is sometimes more convenient to view the label using a power
of 1024 rather than a power of 1000. If the tick label mode is set to `binary`, then the
IEC [binary prefix](https://en.wikipedia.org/wiki/Binary_prefix) will be used.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1w
  &tick_labels=binary
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/92125248.png" alt="92125248.png" width="786px" height="701px"/>


## Off

For presentations or sharing it is sometimes useful to [anonymize](Anonymization) the chart. One
way of doing that is to disable the Y-axis labels by setting the tick label mode to `off`.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1w
  &tick_labels=off
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/b8f3b181.png" alt="b8f3b181.png" width="786px" height="701px"/>
