> [[Home]] ▸ Examples

There are currently four scales that can be used for an axis:

<table>
<tr>
<td>Linear</td>
<td>Logarithmic</td>
<td>Power of 2</td>
<td>Square Root</td>
</tr>
<tr>
<td><a href="#linear"><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/44ad3deb.png" alt="44ad3deb.png" width="140px" height="60px"/></a></td>
<td><a href="#logarithmic"><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/3fac40e9.png" alt="3fac40e9.png" width="140px" height="60px"/></a></td>
<td><a href="#power-of-2"><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/4c13805c.png" alt="4c13805c.png" width="140px" height="60px"/></a></td>
<td><a href="#square-root"><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/5a71e8cd.png" alt="5a71e8cd.png" width="140px" height="60px"/></a></td>
</tr>
</table>

## Linear

Linear is the default scale for an axis.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    1e3,<a href="https://github.com/Netflix/atlas/wiki/math-add">:add</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/5384bac2.png" alt="5384bac2.png" width="786px" height="477px"/>


It can also be used explicitly since version 1.6:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    1e3,<a href="https://github.com/Netflix/atlas/wiki/math-add">:add</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &scale=linear
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/43959e14.png" alt="43959e14.png" width="786px" height="477px"/>


## Logarithmic

Add `scale=log` to set axis to logarithmic (prior to 1.6 use `o=1`). This is often used if
two lines with significantly different magnitudes are on the same axis. In many cases, using
a separate [Y-axis](Multi-Y) can be a better option that doesn't distort the line as much.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    1e3,<a href="https://github.com/Netflix/atlas/wiki/math-add">:add</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &scale=log
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/c9d5ea69.png" alt="c9d5ea69.png" width="786px" height="477px"/>


## Power of 2

To use a power scale with exponent of two, add `scale=pow2`. This scale will emphasize
larger values

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    1e3,<a href="https://github.com/Netflix/atlas/wiki/math-add">:add</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &scale=pow2
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/91a99a88.png" alt="91a99a88.png" width="786px" height="477px"/>


## Square Root

To use a power scale with exponent of 0.5, add `scale=sqrt`. This scale will emphasize
smaller values

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>,
    1e3,<a href="https://github.com/Netflix/atlas/wiki/math-add">:add</a>,
    minuteOfHour,<a href="https://github.com/Netflix/atlas/wiki/math-time">:time</a>
  &scale=sqrt
</pre>

<img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/65d173f6.png" alt="65d173f6.png" width="786px" height="477px"/>


