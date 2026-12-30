# Structure

- `surveillance-authority/<year>/<number>/`: `surveillance-authority/2022/142/` is decision 142/22/COL.
- `trade-agreement/<partner>/`: `trade-agreement/canada/`. Side agreements add their subject: `trade-agreement/canada-iceland-agriculture/`.
- `agreement/<name>/`, `council/<year>/<number>/`, `joint-committee-decision/<partner>/<year>/<number>/`.

- In an act's folder: `preamble.md`, `art-001.md` and so on, and `annexes.md`, where the act runs in numbered articles without a gap; otherwise the whole text is `text.md`.
- `data/acts.json`: every act with its folder and days. `data/paths.json`: each act's folder. `data/laws.csv`: one row per commit. `data/pending.json`: what is left out and why.
- `tools/on.py`: reads an act on a day.
- `corpus.json`: describes the record for tools that read several Lexifina repositories.
