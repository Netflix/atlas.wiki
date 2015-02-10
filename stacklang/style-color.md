**Signature:** `TimeSeriesExpr String -- StyleExpr`

Set the color for the line. The value should be one of:

* [Hex triplet]
  (http://en.wikipedia.org/wiki/Web_colors#Hex_triplet), e.g. f00 is red.
* 6 digit hex RBG, e.g. ff0000 is red.
* 8 digit hex ARGB, e.g. ffff0000 is red. The first byte is the [alpha](#alpha) setting
  to use with the color.

**Examples**

```
Expr: a,b,:eq,:sum,ff0000,:color

 In:
    2. a,b,:eq,:sum
    1. ff0000
Out:
    1. a,b,:eq,:sum,ff0000,:color
```

```
Expr: a,b,:eq,:sum,f00,:color

 In:
    2. a,b,:eq,:sum
    1. f00
Out:
    1. a,b,:eq,:sum,f00,:color
```