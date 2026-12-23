# TeaPACS Authors Atlas

**Open the atlas: https://atlas-science.github.io/TeaPACS_atlas/**

A map of the people of **TeaPACS, the International Workshop on Teaching Performance Analysis of Computer Systems**: a workshop for teachers: how to explain to students why one computer system is faster than another.

- Every circle is a person who took part in TeaPACS.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at TeaPACS.
Type a name or a word of a title in the search box.

## Where it was held

TeaPACS has its own organizers. It met with IFIP Performance in 2021 and with SIGMETRICS in 2023 and 2024.

| Host | Conference | Years in this atlas |
|---|---|---|
| IFIP Performance | The IFIP WG 7.3 International Symposium on Computer Performance, Modeling, Measurements and Evaluation | 2021 |
| SIGMETRICS | The ACM International Conference on Measurement and Modeling of Computer Systems | 2023, 2024 |

## Where the data come from

- The papers come from the bulletin Performance Evaluation Review as listed by dblp (https://dblp.org/db/journals/sigmetrics/), the talks and organizers from the pages of the workshop. Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the talks without a paper.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
