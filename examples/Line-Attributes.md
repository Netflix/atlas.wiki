> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

In addition to the [line style](Line-Styles) and [legend](Legends) the following attributes
can be adjusted:

* [Color](#color)
* [Transparency](#transparency)
* [Line Width](#line-width)

## Color

By default the color will come from the [palette](Color-Palettes) that is in use. However the
color for a line can also be set explicitly using the [:color](style-color) operator:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    f00,<a href="https://github.com/Netflix/atlas/wiki/style-color">:color</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/882ec9f7.png" alt="882ec9f7.png" width="786px" height="328px"/>


Note, that for a group by all results will get the same attributes, so in this case all would
end up being the same color:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    f00,<a href="https://github.com/Netflix/atlas/wiki/style-color">:color</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/8a777724.png" alt="8a777724.png" width="786px" height="328px"/>


## Transparency

The transparency of a line can be set using the [:alpha](style-alpha) operator or by explicitly
setting the alpha channel as part of the [color](style-color).

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    6h,<a href="https://github.com/Netflix/atlas/wiki/data-offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-area">:area</a>,
    40,<a href="https://github.com/Netflix/atlas/wiki/style-alpha">:alpha</a>
  &s=e-2d
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/c1b73f6f.png" alt="c1b73f6f.png" width="786px" height="328px"/>


Setting the alpha explicitly as part of the color:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    6h,<a href="https://github.com/Netflix/atlas/wiki/data-offset">:offset</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-area">:area</a>,
    40ff0000,<a href="https://github.com/Netflix/atlas/wiki/style-color">:color</a>
  &s=e-2d
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/916aced2.png" alt="916aced2.png" width="786px" height="328px"/>


## Line Width

Adjust the stroke width used for a line:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    6h,<a href="https://github.com/Netflix/atlas/wiki/data-offset">:offset</a>,
    3,<a href="https://github.com/Netflix/atlas/wiki/style-lw">:lw</a>
  &s=e-1w
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/c1b7b8a8.png" alt="c1b7b8a8.png" width="786px" height="328px"/>

