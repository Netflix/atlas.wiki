
<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    000000,<a href="https://github.com/Netflix/atlas/wiki/style-color">:color</a>,
    silverlight,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-xbox,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    ccccff,<a href="https://github.com/Netflix/atlas/wiki/style-color">:color</a>,
    xbox,<a href="https://github.com/Netflix/atlas/wiki/style-legend">:legend</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/7a3e55ca.png" alt="7a3e55ca.png" width="786px" height="477px"/>

