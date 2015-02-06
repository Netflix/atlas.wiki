
Area must be drawn first or line will be covered up.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    10000,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#add">:add</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#area">:area</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>
</pre>

![d7cf8448.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/d7cf8448.png)


