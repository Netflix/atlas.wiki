
Graph with a custom title, y-axis label, and suppressed legend.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#avg">:avg</a>,
    avg sps for silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &s=e-1w
  &title=Silverlight SPS
  &ylabel=Starts per second
</pre>

![0a8af54a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/0a8af54a.png)


