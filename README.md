# DPA Authors Atlas

**Open the atlas: https://atlas-science.github.io/DPA_atlas/**

A map of the people of **DPA, the Workshop on Declarative Program Analysis**: a workshop on program analysis in the declarative style: you say what you want to know about a program, and the computer decides how to find it.

- Every circle is a person who took part in DPA.
- The programme has talks only, no written papers, so a line joins people who organized the workshop or gave a talk together.

Click a circle to see what the person did at DPA.
Type a name or a word of a title in the search box.

## Where it was held

DPA has its own organizers. It met with ECOOP and ISSTA in 2018 and with PLDI in 2019.

| Host | Conference | Years in this atlas |
|---|---|---|
| ECOOP | The European Conference on Object-Oriented Programming | 2018 |
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2019 |

## Where the data come from

- The programme comes from the pages of the workshop (https://conf.researchr.org/track/ecoop-issta-2018/dpa-2018-papers, https://pldi19.sigplan.org/home/dpa-2019). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- Every known edition is here.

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
