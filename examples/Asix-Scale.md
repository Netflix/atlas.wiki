
Linear axis:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-count">:count</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-div">:div</a>,
    average,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-rot">:rot</a>,
    sum,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-rot">:rot</a>,
    count,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>
</pre>

![f177a5ec.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/f177a5ec.png)


Add `o=1` to set axis to logarithmic:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &o=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-count">:count</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-div">:div</a>,
    average,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-rot">:rot</a>,
    sum,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-rot">:rot</a>,
    count,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>
</pre>

![6484015b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/6484015b.png)

