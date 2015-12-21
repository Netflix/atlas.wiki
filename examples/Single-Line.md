
Sample graph showing a single line representing the number of starts per second (SPS) for a cluster called `nccp-silverlight`.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>
</pre>

![6ae771f3.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/6ae771f3.png)

