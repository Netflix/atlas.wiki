**Signature:** `String -- TimeSeriesExpr`

Generates a line based on the current time. Supported modes are secondOfMinute,
secondOfDay, minuteOfHour, minuteOfDay, hourOfDay, dayOfWeek, dayOfMonth, dayOfYear,
monthOfYear, yearOfCentury, yearOfEra, seconds (since epoch), or days (since epoch). The
mode can also be one of the [ChronoField values]
(https://docs.oracle.com/javase/8/docs/api/java/time/temporal/ChronoField.html).

**Examples**

```
Expr: hourOfDay,:time

 In:
    1. hourOfDay
Out:
    1. hourOfDay,:time
```

```
Expr: HOUR_OF_DAY,:time

 In:
    1. HOUR_OF_DAY
Out:
    1. HOUR_OF_DAY,:time
```