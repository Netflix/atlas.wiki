> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

Examples for using multiple Y-axes:

* [Explicit](#explicit)
* [Explicit Bounds](#explicit-bounds)
* [Axis Per Line](#axis-per-line)
* [Palettes](#palettes)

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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/c2ac3727.png" alt="c2ac3727.png" width="824px" height="512px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/70f4dd6e.png" alt="70f4dd6e.png" width="824px" height="512px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/9a38138d.png" alt="9a38138d.png" width="824px" height="512px"/>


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

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/80ef445a.png" alt="80ef445a.png" width="824px" height="512px"/>


If there are too many lines and it would be over the max Y-axis limit, then a warning will be shown:

<pre>
/api/v1/graph?
  axis_per_line=1
  &e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/8374da09.png" alt="8374da09.png" width="786px" height="748px"/>


## Palettes

The color of the first line on an axis will get used as the color of the axis. The intention is
to make it easy to understand which axis a line is associated with and in an image dynamic clues
like hover cannot be used. Generally it is recommended to only have one line per axis when using
multi-Y. Example:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &l=0
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    1,<a href="https://github.com/Netflix/atlas/wiki/style-axis">:axis</a>
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/09a98cd9.png" alt="09a98cd9.png" width="824px" height="792px"/>


Though we recommend not using more than one line per axis with multi-Y, a
[color palette](Color-Palettes) can be specified for a specific axis. This can be used to
select shades of a color for an axis so it is still easy to visually associate which axis a line
belongs to:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &l=0
  &palette.0=reds
  &palette.1=blues
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    1,<a href="https://github.com/Netflix/atlas/wiki/style-axis">:axis</a>
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/7ea8210a.png" alt="7ea8210a.png" width="824px" height="792px"/>
