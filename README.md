# Green Chemistry Education Systematic Review — Analysis Scripts

Analysis scripts for:

> Hu, Q., Huynh, R., Zhang, Y., Heumueller, F., & Fung, F. M. Does green chemistry education prepare graduates for implementation? A systematic review across education, policy, and industry dimensions. *Chemistry Education Research and Practice*.

## Scripts

### `deduplicate.py`

Deduplicates bibliographic records exported from Web of Science, Scopus, and ERIC. Reads all `.ris` and `.bib` files in a folder, matches by normalised title + year and by DOI, and exports a clean RIS file.

**Dependencies:** `rispy`, `bibtexparser`
pip install rispy bibtexparser
python deduplicate.py /path/to/folder


### `classify_barriers_enablers.py`

Keyword-based classifier for barrier and enabler statements against the six-category taxonomy of Matus, Clark et al. (2012): economic/financial, regulatory, technical, organisational, cultural, and definition/metrics. Uses stem matching with word-boundary anchoring; multi-label.

**Dependencies:** Python standard library only (no external packages).

## Licence

MIT
