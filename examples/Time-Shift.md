> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

A common use-case is to compare a given line with a shifted line to compare week-over-week or day-over-day. 

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    1w,<a href="https://github.com/Netflix/atlas/wiki/data-offset">:offset</a>
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/d257131e.png" alt="d257131e.png" width="786px" height="477px"/>


The `$(atlas.offset)` variable can be used to show the offset in a custom legend:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    1w,<a href="https://github.com/Netflix/atlas/wiki/data-offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-list">:list</a>,
    (,$nf.cluster+(offset=$atlas.offset),<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    ),<a href="https://github.com/Netflix/atlas/wiki/std-each">:each</a>
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/94373b2a.png" alt="94373b2a.png" width="786px" height="477px"/>

