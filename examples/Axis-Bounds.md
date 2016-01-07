
The upper and lower bounds for an axis can be set to an explicit floating point value or:

* `auto-style`: automatically determine the bounds based on the data and the style settings for
  that data. In particular, if the line style is [area](style-area) or [stack](style-stack), then
  the bounds will be adjusted to show the filled area. This is the default behavior.
* `auto-data`: automatically determine the bounds based on the data. This will only take into
  account the values of the lines. In the case of [stack](style-stack) it will account for the
  position of the stacked lines, but not the filled area.

## Default Lower
  
<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,(,nccp-xbox,nccp-silverlight,),<a href="https://github.com/Netflix/atlas/wiki/query-in">:in</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1d
  &tz=UTC
</pre>

![976b232d.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/976b232d.png)


## Default Lower Stack
  
<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,(,nccp-xbox,nccp-silverlight,),<a href="https://github.com/Netflix/atlas/wiki/query-in">:in</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1d
  &tz=UTC
</pre>

![395170af.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/395170af.png)


## Default Upper
  
<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,(,nccp-xbox,nccp-silverlight,),<a href="https://github.com/Netflix/atlas/wiki/query-in">:in</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-neg">:neg</a>
  &s=e-1d
  &tz=UTC
</pre>

![100d95f5.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/100d95f5.png)


## Default Upper Stack
  
<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,(,nccp-xbox,nccp-silverlight,),<a href="https://github.com/Netflix/atlas/wiki/query-in">:in</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-neg">:neg</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1d
  &tz=UTC
</pre>

![36cea8f8.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/36cea8f8.png)

  
## Explicit Bounds

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &l=100e3
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,(,nccp-xbox,nccp-silverlight,),<a href="https://github.com/Netflix/atlas/wiki/query-in">:in</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1d
  &tz=UTC
  &u=200e3
</pre>

![0bd954a7.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/0bd954a7.png)


## Auto Lower

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &l=auto-data
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,(,nccp-xbox,nccp-silverlight,),<a href="https://github.com/Netflix/atlas/wiki/query-in">:in</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1d
  &tz=UTC
</pre>

![3a3fbccc.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/3a3fbccc.png)


## Auto Upper

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,(,nccp-xbox,nccp-silverlight,),<a href="https://github.com/Netflix/atlas/wiki/query-in">:in</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-neg">:neg</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &s=e-1d
  &tz=UTC
  &u=auto-data
</pre>

![58b20e81.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/58b20e81.png)
