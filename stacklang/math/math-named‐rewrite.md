> :warning: Docs have been moved to the [atlas-docs] site. This page is no longer
> maintained.

[atlas-docs]: https://netflix.github.io/atlas-docs/

> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`original:TimeSeriesExpr rewritten:TimeSeriesExpr name:String -- TimeSeriesExpr`

## Summary

Internal operation used by some macros to provide a more user friendly display
expression. The expanded version will get used for evaluation, but if a new expression
is generated from the parsed expression tree it will use the original version
along with the named of the macro.

## Examples