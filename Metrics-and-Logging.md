Atlas is intended for use with dimensional time-series data, however, one thing we often see is users trying to abuse it as a logging or event system. While there are some similarities, it is important to distinguish between these use-cases and use the more appropriate tool.

A time series is a set of values measured over time. An log message or event is represents a specific occurrence of something. This distinction is important for the types of queries and use-cases that can be supported efficiently by a given system.

Atlas is intended for showing time series that summarize events or behavior over time, not for finding or investigating a specific event.

## Uniqueness

## Granularity