
<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &l=0
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-.*,<a href="https://github.com/Netflix/atlas/wiki/query-re">:re</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    $nf.cluster,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>
  &stack=1
  &u=500000
</pre>

![0e0f9bf9.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/0e0f9bf9.png)

