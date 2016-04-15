> [[Home]] ▸ [[Stack Language Reference]] ▸ __math__

## Signature

`String -- TimeSeriesExpr`

## Summary

Generates a line based on the current time. Supported modes are secondOfMinute,
secondOfDay, minuteOfHour, minuteOfDay, hourOfDay, dayOfWeek, dayOfMonth, dayOfYear,
monthOfYear, yearOfCentury, yearOfEra, seconds (since epoch), or days (since epoch). The
mode can also be one of the [ChronoField values]
(https://docs.oracle.com/javase/8/docs/api/java/time/temporal/ChronoField.html).

## Examples

### `hourOfDay,:time`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>hourOfDay</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/ff52bcee.png" alt="ff52bcee.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>


### `HOUR_OF_DAY,:time`

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>0</td>
<td>HOUR_OF_DAY</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/stacklang/gen-images/296d3cae.png" alt="296d3cae.png" width="286px" height="233px"/></td>
<s/tr></tbody></table>