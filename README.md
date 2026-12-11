# Amer Karim - Lab Data Analyzer

What a physics lab report needs after the measurements: the statistics of repeated readings and the
least squares line through a set of (x, y) points, with the slope, the intercept, r² and the standard
errors. Every number on the page comes from `lib.js`, the file the test suite runs.

Built by **Amer Karim**.

- Live page: https://amerkarim114-hab.github.io/Amer-Karim-Lab-Data-Analyzer/
- Source: https://github.com/amerkarim114-hab/Amer-Karim-Lab-Data-Analyzer

## Worked examples the tests assert

**Readings 9.8, 9.9, 9.7, 9.85**

| | |
|---|---|
| mean | **9.8125** |
| median | **9.825** (the average of 9.8 and 9.85, since the count is even) |
| sample sd | **0.0854** |
| standard error | **0.0427** |
| range | **0.2** |
| expanded uncertainty | **0.0854** (twice the standard error) |

**A perfect line y = 2x + 1 through five points:** slope **2**, intercept **1**, r² **1**, every
residual zero.

**A noisy line** through six points: r² above 0.99, the residuals sum to zero, and both standard
errors positive.

**300 seeded noisy samples of y = 3x − 2:** the fit recovers slope 3 to within 0.02 and intercept −2
to within 0.1, with r² above 0.99.

## Input parsing, which is where lab data usually goes wrong

- Readings can be separated by spaces, semicolons or newlines.
- A typographic minus (−) and a leading plus are accepted.
- **A comma is read as a decimal point when there are two parts**: `1,5 2,5` is 1.5 and 2.5, which is
  how the readings are often typed in Arabic. Three parts, as in `1,2,3`, is a list of three numbers.
- Anything else non-numeric is refused with the offending value named, not silently skipped.
- (x, y) pairs are one pair per line, separated by spaces, semicolons, commas or tabs; a line with the
  wrong number of columns is refused with its line number.

## What the tests also check

- Median of an odd count, and a single reading (mean 7, no spread).
- Refusals: no readings at all, fewer than three pairs, mismatched x and y lengths, and a set where
  every x is the same (no slope).
- Significant figures: 0.00123456 to three figures is 0.00123, 123456 to three is 123000.

This repo needed no bug fix in the library: the suite passed against the shipped code.

## Tests

```bash
npm test          # node --test, 10 groups
```

## Layout

```
index.html   the page: readings box, statistics, x-y pairs box, the fit
lib.js       the library (browser global LabCore, or require in Node)
test/        node:test suite against lib.js
```

## Limits

- Least squares assumes a straight line and errors in y only.
- No weighting, no error bars in x, no curve fitting.
- The comma rule is a convenience: in an ambiguous case like `1,5` it assumes a decimal point, so a
  two-item list written with a comma has to be separated by a space or semicolon as well.

## License

MIT, Copyright (c) 2026 Amer Karim. See [LICENSE](LICENSE).