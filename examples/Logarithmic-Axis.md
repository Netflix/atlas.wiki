
Linear axis:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#count">:count</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#div">:div</a>,
    average,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    sum,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    count,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
</pre>

![f177a5ec.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/f177a5ec.png)


Add `o=1` to set axis to logarithmic:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &o=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    nf.cluster,nccp-silverlight,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#sum">:sum</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#swap">:swap</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#count">:count</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#over">:over</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#div">:div</a>,
    average,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    sum,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>,
    <a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#rot">:rot</a>,
    count,<a href="https://github.com/Netflix/atlas/wiki/Stack-Language-Reference#legend">:legend</a>
</pre>

![6484015b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/6484015b.png)


