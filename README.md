# European Free Trade Association

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law. This repository holds the law of the European Free Trade Association (Iceland, Liechtenstein, Norway and Switzerland): the decisions of its Surveillance Authority, its trade agreements and the agreements behind its institutions.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| `surveillance-authority/` | decisions of the EFTA Surveillance Authority, by year and number | 882 |
| `trade-agreement/` | trade agreements, by partner | 46 |
| `joint-committee-decision/` | decisions of joint committees under trade agreements | 8 |
| `agreement/` | agreements on the EFTA institutions and with the United Kingdom | 6 |
| `council/` | decisions of the EFTA Council | 4 |

Each act is one commit, credited to the act and dated by the day it took effect. 1 of the acts have ended: a second commit marks the day after the last day in force and leaves a short note in the folder. To read an act on a day: `python tools/on.py 2020-06-17 surveillance-authority/2020/20`.

Language: English (904), German (38), Spanish (3), French (1).

## Limits of this record

- Each act is given as adopted. Later amendments are not worked into earlier texts, and whether a decision still applies was not checked.
- The Surveillance Authority's decisions here are those collected from its site and the Official Journal, not all it has taken.
- The Agreement on the European Economic Area is in [european-union-law](https://github.com/lexifina/european-union-law), under `agreement/1994/`.
- The 1960 EFTA Convention itself is not held yet.
- Only a few decisions of the EFTA Council are held.
- 1 known acts are left out, each with the reason, in `data/pending.json`.
