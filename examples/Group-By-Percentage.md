
<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-.*,<a href="https://github.com/Netflix/atlas/wiki/query-re">:re</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-pct">:pct</a>,
    $nf.cluster,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>
  &stack=1
</pre>

![41d6a026.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/41d6a026.png)

