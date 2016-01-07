The follow color palettes are supported:

* [armytage](#armytage)
* [epic](#epic)
* [blues](#blues)
* [greens](#greens)
* [oranges](#oranges)
* [purples](#purples)
* [reds](#reds)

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
  &palettes=armytage
  &q=
    1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

![0cd744ea.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/0cd744ea.png)


## Epic

This is a legacy palette that alternates between shades of red, green, and blue. It is supported
for backwards compatibility, but not recommended.

<pre>
/api/v1/graph?
  e=2012-01-01T09:00
  &no_legend=1
  &palettes=epic
  &q=
    1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1
  &stack=1
  &tz=UTC
</pre>

![52ac0a40.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/52ac0a40.png)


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
