> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ Examples

The following color palettes are supported:

* [armytage](#armytage)
* [epic](#epic)
* [blues](#blues)
* [greens](#greens)
* [oranges](#oranges)
* [purples](#purples)
* [reds](#reds)
* [custom](#custom)

There is also a [hashed selection](#hashed-selection) mode that can be used so that a line
with a given label will always get the same color.

## Armytage

This is the default color palette, it comes from the paper
[A Colour Alphabet and the Limits of Colour Coding](http://www.aic-color.org/journal/previous_archivos/v5/jaic_v5_06.pdf)
by Paul Green-Armytage. Two colors, Xanthin and Yellow, are excluded because users found them hard
to distinguish from a white background when used for a single pixel line. So overall there are
24 distinct colors with this palette.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palette=armytage
  &q=
    1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/b1a163f2.png" alt="b1a163f2.png" width="786px" height="328px"/>


## Epic

This is a legacy palette that alternates between shades of red, green, and blue. It is supported
for backwards compatibility, but not recommended.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palette=epic
  &q=
    1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/d6f49f12.png" alt="d6f49f12.png" width="786px" height="328px"/>


## Blues

Shades of blue.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palette=blues
  &q=
    1,1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/dce5ec64.png" alt="dce5ec64.png" width="786px" height="328px"/>


## Greens

Shades of green.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palette=greens
  &q=
    1,1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/2fe3c963.png" alt="2fe3c963.png" width="786px" height="328px"/>


## Oranges

Shades of orange.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palette=oranges
  &q=
    1,1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/a6584990.png" alt="a6584990.png" width="786px" height="328px"/>


## Purples

Shades of purple.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palette=purples
  &q=
    1,1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/b06ec95b.png" alt="b06ec95b.png" width="786px" height="328px"/>


## Reds

Shades of red.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palette=reds
  &q=
    1,1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/7fd3455d.png" alt="7fd3455d.png" width="786px" height="328px"/>


## Custom

A custom color palette can be provided for a graph by using a prefix of `colors:` followed by
a comma separated list of [hex color](style-color) values. This is mainly used to customize the
colors for the result of a group by where you cannot set the color for each line using
[:color](style-color).

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palette=colors:1a9850,91cf60,d9ef8b,fee08b,fc8d59,d73027
  &q=
    1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/2db4c35c.png" alt="2db4c35c.png" width="786px" height="328px"/>


## Hashed Selection

Any of the palettes above can be prefixed with `hash:` to select the color using a hashing
function on the label rather than picking the next color from the list. The primary advantage
is that the selected color will always be the same for a given label using a particular
palette. However, some nice properties of the default mode are lost:

* Colors can be duplicated even with a small number of lines. Hash collisions will result
  in the same color.
* The palettes are ordered to try and make the stacked appearance and legends easier to
  read. For the [armytage](#armytage) palette it is ordered so adjacent colors are easy
  to distinguish. For the palettes that are shades of a color they are ordered from dark
  to light shades to create a gradient effect. Hashing causes an arbitrary ordering of
  the colors from the palette.

The table below illustrates the difference by adding some additional lines to a chart
for the second row:

<table>
<thead>
  <th width="50%">armytage</th>
  <th width="50%">hash:armytage</th>
</thead>
<tbody>
<tr>
  <td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/f46ca497.png" alt="f46ca497.png" width="350px" height="329px"/></td>
  <td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/08a39e03.png" alt="08a39e03.png" width="350px" height="329px"/></td>
</tr>
<tr>
  <td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/8a59cc8d.png" alt="8a59cc8d.png" width="350px" height="363px"/></td>
  <td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/d7ffb44d.png" alt="d7ffb44d.png" width="350px" height="363px"/></td>
</tr>
</tbody>
</table>

Example:

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palette=hash:armytage
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &stack=1
  &tz=UTC
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/f1c77b56.png" alt="f1c77b56.png" width="786px" height="328px"/>
