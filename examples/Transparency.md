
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
    400000ff,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#color">:color</a>
</pre>

![a5f7867c.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/a5f7867c.png)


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
    40,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#alpha">:alpha</a>
</pre>

![c4246583.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/c4246583.png)


