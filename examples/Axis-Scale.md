> [[Home]] ▸ Examples

There are currently four scales that can be used for an axis:

* [Linear](#linear)
* [Logarithmic](#logarithmic)
* [Power of 2](#powerof2)
* [Square Root](#squareroot)

## Linear

Linear is the default scale for an axis.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    42
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/d51f86fe.png" alt="d51f86fe.png" width="786px" height="477px"/>


It can also be used explicitly since version 1.6:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    42
  &scale=linear
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/a3109ddf.png" alt="a3109ddf.png" width="786px" height="477px"/>


## Logarithmic

Add `scale=log` to set axis to logarithmic (prior to 1.6 use `o=1`). This is often used if
two lines with significantly different magnitudes are on the same axis. In many cases, using
a separate [Y-axis](Multi-Y) can be a better option that doesn't distort the line as much.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    42
  &scale=log
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/fc33324b.png" alt="fc33324b.png" width="786px" height="477px"/>


## Power of 2

To use a power scale with exponent of two, add `scale=pow2`.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    42
  &scale=pow2
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/bd01c287.png" alt="bd01c287.png" width="786px" height="477px"/>


## Square Root

To use a power scale with exponent of 0.5, add `scale=sqrt`.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    42
  &scale=sqrt
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/c5d56a4b.png" alt="c5d56a4b.png" width="786px" height="477px"/>


