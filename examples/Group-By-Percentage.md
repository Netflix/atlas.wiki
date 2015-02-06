
<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-.*,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#re">:re</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#pct">:pct</a>,
    $nf.cluster,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &stack=1
</pre>

![41d6a026.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/41d6a026.png)


