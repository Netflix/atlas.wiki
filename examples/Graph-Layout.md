> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

The diagram below shows the parts of an Atlas graph and will be used when describing
the behavior for various options.

<img alt="Image Layout" width="300" height="348" src="http://netflix.github.io/atlas/images/wiki/image_layout.svg">

The layout for graph images is trying to accomplish two main goals:

#### Usable Canvas Size

Keep the canvas usable regardless of the number of lines, axes, etc that are competing for space. For example, the canvas area should not become too small due to the number of lines on the chart. 

<table>
<tr>
<td><img alt="Legend 8 cores" width="329" height="269" src="https://raw.githubusercontent.com/wiki/Netflix/atlas/images/sample-8-cores.png"/></td>
<td><img alt="Legend 32 cores" width="329" height="269" src="https://raw.githubusercontent.com/wiki/Netflix/atlas/images/sample-32-cores.png"/></td>
</tr>
</table>

#### Canvas Alignment

Make it easy to align the canvas portion of several graphs on an html page. This is important because it makes it easier to find visual correlations between multiple graphs on a dashboard.

In particular if arranged in a grid with the image in the top left of each cell, then the canvas should line up vertically for columns:

<img alt="Vertical Alignment" width="535" height="676" src="https://raw.githubusercontent.com/wiki/Netflix/atlas/images/layout_canvas_vertical.png"/>

And horizontally for rows:

<img alt="Horizontal Alignment" width="535" height="676" src="https://raw.githubusercontent.com/wiki/Netflix/atlas/images/layout_canvas_horizontal.png"/>

In the graph layout diagram at the top, this is why variable components such as multi axes, legend entries, and warnings are positioned on either the right side or the bottom of the canvas.

## Modes

There are four supported layout modes that can be used with the [layout query parameter](Graph#image-size):

* `canvas`: the width or height are for the canvas component within the chart. The actual image size will be calculated based on the number of entries in the legend, number of axes, etc. This is the default behavior.
* `image`: the width or height are for the final image not including the zoom parameter. To try and adhere to layout goals when using this mode everything below the X-axes will automatically be suppressed. Vertical alignment will still hold as long as all graphs use the same number of Y-axes. Horizontal alignment will still hold as long as all graphs use the same number of X-axes.
* `iw`: use exact image sizing for the width and canvas sizing for the height.
* `ih`: use exact image sizing for the height and canvas sizing for the width.

## Examples

### Canvas

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &h=175
  &layout=canvas
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1d
  &tz=UTC
  &w=400
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/a7fa4185.png" alt="a7fa4185.png" width="486px" height="576px"/>


### Image

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &h=175
  &layout=image
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1d
  &tz=UTC
  &w=400
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/1baa8506.png" alt="1baa8506.png" width="400px" height="175px"/>


### Image Width

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &h=175
  &layout=iw
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1d
  &tz=UTC
  &w=400
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/5653ed26.png" alt="5653ed26.png" width="400px" height="576px"/>


### Image Height

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &h=175
  &layout=ih
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/data-sum">:sum</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-1d
  &tz=UTC
  &w=400
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/d985f762.png" alt="d985f762.png" width="486px" height="175px"/>
