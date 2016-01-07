The follow color palettes are supported:

* [armytage](#armytage)
* [epic](#epic)
* [blues](#blues)
* [greens](#greens)
* [oranges](#oranges)
* [purples](#purples)
* [reds](#reds)
* [custom](#custom)

## Armytage

This is the default color palette, it comes from the paper
[A Colour Alphabet and the Limits of Colour Coding](http://aic-colour-journal.org/index.php/JAIC/article/viewFile/19/16)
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

![b1a163f2.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/b1a163f2.png)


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

![d6f49f12.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/d6f49f12.png)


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

![dce5ec64.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/dce5ec64.png)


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

![2fe3c963.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/2fe3c963.png)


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

![a6584990.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/a6584990.png)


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

![b06ec95b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/b06ec95b.png)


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

![7fd3455d.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/7fd3455d.png)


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

![2db4c35c.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/2db4c35c.png)
