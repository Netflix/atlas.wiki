> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __style__

## Signature

`TimeSeriesExpr String -- StyleExpr`

## Summary

> :warning: It is recommended to avoid using special symbols or trying to
> encode structural information into tag values. This feature should be used
> sparingly and with great care to ensure it will not result in a combinatorial
> explosion.

Perform decoding of the legend strings. Generally data going into Atlas
is restricted to simple ascii characters that are easy to use as part of
a URI. Most commonly the clients will convert unsupported characters to
an `_`. In some case it is desirable to be able to reverse that for the
purposes of presentation.

* `none`: this is the default. It will not modify the legend string.
* `hex`: perform a hex decoding of the legend string. This is similar to
  [url encoding](https://en.wikipedia.org/wiki/Percent-encoding) except
  that the `_` character is used instead of `%` to indicate the start of
  an encoded symbol. The decoding is lenient, if the characters following
  the `_` are not valid hexadecimal digits then it will just copy those
  characters without modification.

Since: 1.5

## Examples

### `1,one_21_25_26_3F,:legend,hex,:decode`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>hex</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/b9209f6e.png" alt="b9209f6e.png" width="286px" height="233px"/></td>
</tr><tr>
<td>1</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/04a718d9.png" alt="04a718d9.png" width="286px" height="233px"/></td>
<td></td>
</tr></tbody></table>