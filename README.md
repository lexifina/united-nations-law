# United Nations

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law. This repository holds the law the United Nations makes for itself and its members, in English.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| `charter/` | Charter of the United Nations, one file per article, with its amendments of 1965, 1968 and 1973 | 1 |
| `statute-of-the-international-court-of-justice/` | the Court's Statute, one file per article | 1 |
| `security-council/<year>/<number>/` | Security Council resolutions, 1946 to 2026 | 2,834 |
| `general-assembly/<year>/<session>-<number>/` | General Assembly resolutions, 1946 to 2026 | 17,091 |

Each act is one commit, credited to the act and dated by the day it took effect: `git log -- charter/art-023.md` shows how the Security Council grew. To read an act on a day: `python tools/on.py 1970-01-01 charter/art-023.md`.

## What it does not hold

- 196 known resolutions, most of them older ones whose scan could not be read or cut with certainty. They are listed with the reason in `data/pending.json`.
- Decisions, presidential statements, and resolutions of other organs such as the Economic and Social Council.
- Whether a later resolution ended or replaced an earlier one. Each resolution is given as adopted.

Most General Assembly resolutions are recommendations. Decisions of the Security Council under Article 25 of the Charter bind members.
