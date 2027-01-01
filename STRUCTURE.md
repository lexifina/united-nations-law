# Structure

- `charter/`: `preamble.md` and `art-001.md` to `art-111.md`.
- `statute-of-the-international-court-of-justice/`: `art-001.md` to `art-070.md`.
- `security-council/<year>/<number>/text.md`: `security-council/2001/1373/text.md` is S/RES/1373 (2001).
- `general-assembly/<year>/<session>-<number>/text.md`: `general-assembly/2015/70-1/text.md` is A/RES/70/1. A letter follows the number where a resolution has parts (`67-254-b`). Resolutions of the first thirty regular sessions carry one running number and the session in Roman numerals: `general-assembly/1948/217-iii/text.md` is A/RES/217 (III). Special and emergency special sessions start with `s-` and `es-`.
- `data/acts.json`: every act with its folder and days. `data/paths.json`: each act's folder. `data/laws.csv`: one row per commit. `data/pending.json`: what is left out and why.
- `tools/on.py`: reads an act on a day.
- `corpus.json`: describes the record for tools that read several Lexifina repositories.

A resolution is one file: it is adopted and changed as a whole, and its paragraphs are not separate provisions. The year is the year of adoption.
