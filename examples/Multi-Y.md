Examples for using multiple Y-axes:

* [Explicit](#explicit)
* [Explicit Bounds](#explicit-bounds)
* [Axis Per Line](#axis-per-line)

## Explicit

By default all lines will go on axis 0, the one on the left side. A different axis can be
specified using the [:axis](style-axis) operation.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    42,1,<a href="https://github.com/Netflix/atlas/wiki/style-axis">:axis</a>
</pre>

![c2ac3727.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/c2ac3727.png)


## Explicit Bounds

By default all axes will pick up [axis settings](Graph#y-axis) with no qualifier:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &l=0
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    42,1,<a href="https://github.com/Netflix/atlas/wiki/style-axis">:axis</a>
</pre>

![70f4dd6e.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/70f4dd6e.png)


Bounds and other axis settings can be set per axis, e.g., this graph moves the constant line for
42 to a separate axis and sets the lower bound to 0:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &l.1=0
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    42,1,<a href="https://github.com/Netflix/atlas/wiki/style-axis">:axis</a>
</pre>

![9a38138d.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/9a38138d.png)


## Axis Per Line

There is a convenience operation to plot each line on a separate axis.

<pre>
/api/v1/graph?
  axis_per_line=1
  &e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    nf.cluster,nccp-p,<a href="https://github.com/Netflix/atlas/wiki/query-re">:re</a>,
    <a href="https://github.com/Netflix/atlas/wiki/query-and">:and</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
</pre>

![80ef445a.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/80ef445a.png)


If there are too many lines and it would be over the max Y-axis limit, then a warning will be shown:

<pre>
/api/v1/graph?
  axis_per_line=1
  &e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
</pre>

![8374da09.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/8374da09.png)
