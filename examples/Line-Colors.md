
<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    000000,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#color">:color</a>,
    silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-xbox,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    ccccff,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#color">:color</a>,
    xbox,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
  &s=e-1w
</pre>

![7a3e55ca.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/7a3e55ca.png)


