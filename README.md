# The Federal Register: law history in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: global-law reads this repository at `united-states/federal/federal-register/`.

The Federal Register: final rules and presidential documents, as git history: 128,452 dated versions of 128,422 files from 1955-03-13 to 2026-12-01: register 119,255 files, 1955-2026; executive orders 9,167 files.

| What | Files |
| --- | ---: |
| Register | 119,255 |
| Executive orders | 9,167 |

## Dates and authors

Each commit is one legal document version, dated (author date and `In-force:` trailer) by the day it took effect, with `In-force-basis:` saying where that date comes from and `Source:` naming the official page the text was copied from. Git cannot hold dates before 1970: earlier versions are committed on 1970-01-01 and `In-force:` holds the real day. Read the `In-force:` trailer, not the commit date.

## Source

The texts are copied from official publishers; for anything that matters, read the original. See REPRODUCE.md for how the record was made, and LICENSE for the terms.
