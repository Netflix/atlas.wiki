This section gives some examples to get started quickly creating simple graphs.

* [Single Line](#single-line)
* [Adding a Title](#adding-a-title)
* [Multiple Lines](#multiple-lines)
* [Group By](#group-by)
* [Simple Math](#simple-math)
* [Binary Operations](#binary-operations)

## Single Line

The only required parameter is `q` which specifies the [query expression](Stack-Langauge) for
a line. The other two common parameters are for setting the start time, `s`, and the end time, `e`,
for the data being shown. Usually the start time will be set relative to the end time, such as
`e-3h`, which indicates 3 hours before the end time. See [time parameters](Time-Parameters) for
more details on time ranges.

Putting it all together:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &s=e-2d
</pre>

![1e6256c1.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/1e6256c1.png)


## Adding a Title

The graph title can be set using the `title` parameter. Similarly, a Y-axis label can be set
using the `ylabel` parameter.

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &s=e-2d
  &title=Starts Per Second
  &ylabel=sps
</pre>

![e3acf04f.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/e3acf04f.png)


## Multiple Lines

Multiple expressions can be placed on a chart by concatenating the expressions, e.g., showing
a query expression along with a constant value:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    500e3
  &s=e-2d
</pre>

![f69ec5f8.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/f69ec5f8.png)


## Group By

Multiple lines can also be a result of a single expression via [group by](data-by).

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>
  &s=e-2d
</pre>

![1b33c844.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/1b33c844.png)


## Simple Math

A number of operators are provided to manipulate a line. See the math section of the
[stack language reference](Stack-Language-Reference) for a complete list.
Example that [negates](math-neg) the value of a line: 

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-neg">:neg</a>
  &s=e-2d
</pre>

![1c89d1e4.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/1c89d1e4.png)


Example that [negates](math-neg) and then applies [absolute value](math-abs) to get the
original value back (since all values were positive in the input): 

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-neg">:neg</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-abs">:abs</a>
  &s=e-2d
</pre>

![8cf10030.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/8cf10030.png)


## Binary Operations

Lines can be combined using binary math operators such as [add](math-add) or [multiply](math-mul).
Example using [divide](math-div):

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    1000,<a href="https://github.com/Netflix/atlas/wiki/math-div">:div</a>
  &s=e-2d
</pre>

![786cd24f.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/786cd24f.png)


If used with a group by, then either:

* Both sides have the same group by clause. In this case an inner join will be preformed and the
  binary operation will be applied to the corresponding entries from both sides.
* One side is not a grouped expression, and the binary operation will be applied for each instance
  in the grouped result set.

### Both Sides Grouped

Dividing by self with both sides grouped:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/std-dup">:dup</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-div">:div</a>
  &s=e-2d
</pre>

![c87fbd04.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/c87fbd04.png)

  
### One Side Grouped

Dividing a grouped expression by a constant:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    1000,<a href="https://github.com/Netflix/atlas/wiki/math-div">:div</a>
  &s=e-2d
</pre>

![905e3e3b.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/905e3e3b.png)


Equivalent to the previous expression, but the right-hand side is grouped and it uses multiply
instead of divide:

<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &q=
    0.001,name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/math-mul">:mul</a>
  &s=e-2d
</pre>

![2b9a0043.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/2b9a0043.png)
