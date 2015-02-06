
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


