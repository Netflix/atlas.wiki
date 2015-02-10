**Signature:** `String -- TimeSeriesExpr`

Generates a line based on the current time. Supported modes are secondOfMinute,
secondOfDay, minuteOfHour, minuteOfDay, hourOfDay, dayOfWeek, dayOfMonth, dayOfYear,
monthOfYear, yearOfCentury, yearOfEra, seconds (since epoch), or days (since epoch). The
mode can also be one of the [ChronoField values]
(https://docs.oracle.com/javase/8/docs/api/java/time/temporal/ChronoField.html).

**Examples**

<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>hourOfDay</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/48f170b3.png"/></td>
</tr></tbody></table>


<table><thead><th>Pos</th><th>Input</th><th>Output</th></thead><tbody><tr>
<td>1</td>
<td>HOUR_OF_DAY</td>
<td><img src="https://raw.githubusercontent.com/wiki/Netflix/atlas/gen-images/83b80f86.png"/></td>
</tr></tbody></table>