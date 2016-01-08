
* [[Basics]]
* [[Legends]]
* [[Graph Layout]]
* [[Line Styles]]
* [[Line Attributes]]
* [[Color Palettes]]
* [Color Blindness](Vision)
* [[Axis Bounds]]
* [[Axis Scale]]
* [[Multi Y]]
* [[Time Zones]]
* [[Time Shifts]]
* [[Anonymization]]

<table>
<tr>
<td>
<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>
  &zoom=0.3
</pre>

![4b996d0c.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/4b996d0c.png)

</td>
<td>
<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-area">:area</a>
  &zoom=0.3
</pre>

![43cd4804.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/43cd4804.png)

</td>
<td>
<pre>
/api/v1/graph?
  e=2012-01-01T00:00
  &no_legend=1
  &q=
    name,sps,<a href="https://github.com/Netflix/atlas/wiki/query-eq">:eq</a>,
    (,nf.cluster,),<a href="https://github.com/Netflix/atlas/wiki/data-by">:by</a>,
    <a href="https://github.com/Netflix/atlas/wiki/style-stack">:stack</a>
  &zoom=0.3
</pre>

![9a6fdd90.png](https://raw.githubusercontent.com/wiki/Netflix/atlas/examples/gen-images/9a6fdd90.png)

</td>
</tr>
</table>