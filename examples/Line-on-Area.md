
Area must be drawn first or line will be covered up.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    10000,<a href="https://github.com/Netflix/atlas/wiki/math-add">:add</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-area">:area</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-swap">:swap</a>
</pre>

![d7cf8448.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/d7cf8448.png)

