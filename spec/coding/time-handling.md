# Time Handling Spec

## Representations

- Timestamps: unixtime, `bigint`, second precision (UTC seconds, no timezone, milliseconds, or fractions).
- Dates: `int` in `yyyyMMdd` form (e.g. `20240315`), no separators.
- The two are not interchangeable: use unixtime whenever a point in time matters, `yyyyMMdd` only for calendar days. A field with the same meaning must use one representation everywhere — tables, APIs, and modules.

## Field Conventions

- Database: timestamps use `bigint`, dates use `int`. Suffix field names by meaning: `_at`/`_time` for timestamps, `_date` for dates.
- API / serialization: pass timestamps as integer seconds and dates as integer `yyyyMMdd`. Never pass formatted strings or fractional seconds.
- Do not use `0` or `""` for "unset"; use `null` when optional.

## Conversion and Boundaries

- Convert timezones only at boundaries (user input, display, calendar-day aggregation): parse input in the agreed timezone into unixtime or `yyyyMMdd`, render output in that same timezone. Internal computation carries no timezone.
- Skip millisecond handling unless millisecond precision is actually required; truncate any external millisecond input down to seconds.
- Compare, range, and sort with integer comparisons. Day ranges are inclusive `[startDate, endDate]`; timestamp ranges are half-open `[startAt, endAt)`.
- Never hardcode the current time in logic; read it from a single clock entry point so tests can substitute it.

## Formatting

- Stored values, wire payloads, and log fields must not contain local-time strings such as `yyyy-MM-dd HH:mm:ss`; format only in the presentation layer.
- Before using database date functions, convert to unixtime or `yyyyMMdd` so results do not depend on the database session timezone.
