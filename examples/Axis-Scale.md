> [[Home]] ▸ Examples

There are currently two scales that can be used for an axis:

* [Linear](#linear)
* [Logarithmic](#logarithmic)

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


## Logarithmic

Add `o=1` to set axis to logarithmic. This is often used if two lines with significantly
different magnitudes are on the same axis. In many cases, using a separate [Y-axis](Multi-Y)
can be a better option that doesn't distort the line as much.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &o=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    42
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/65fc3820.png" alt="65fc3820.png" width="786px" height="477px"/>

