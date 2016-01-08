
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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/976b232d.png" alt="976b232d.png" width="786px" height="477px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/395170af.png" alt="395170af.png" width="786px" height="477px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/100d95f5.png" alt="100d95f5.png" width="786px" height="477px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/36cea8f8.png" alt="36cea8f8.png" width="786px" height="477px"/>

  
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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/0bd954a7.png" alt="0bd954a7.png" width="786px" height="477px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/3a3fbccc.png" alt="3a3fbccc.png" width="786px" height="477px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/58b20e81.png" alt="58b20e81.png" width="786px" height="477px"/>
