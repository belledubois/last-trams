# last-trams

The day the last tram ran, for 102 cities, 1929 to 1988. Openings are well recorded. Closings less so.

![82 of the last trams as dashed lines, each cut off on the day its last car ran](la-coupe.png)

| file | what |
|---|---|
| `last-trams.csv` | `last_day` (ISO date), `city`, `country`, `note`, `checked_against` |
| `derniers-jours.ics` | the same days as yearly all-day calendar entries |

A row means the end of that city's *old* system, unless the note says otherwise. Several cities have built a new one since.

There is a [daily puzzle](https://belledubois.com/first/) made from it: eight cities, put them in order.

## How sure are the dates

Each was checked against the Wikipedia country list and the city's own article, or against the sources listed under the drawing on [belledubois.com](https://belledubois.com/log/). `checked_against` says which. "Country list; city article gives the year" means only one source had the day.

Left out because their sources disagree about the day: Cardiff, Brighton, Portsmouth, Biel, Lugano, Geelong, Vancouver, Ottawa, Seattle, Minneapolis, St. Louis.

## Corrections

- 2026-12-26: twenty cities added. Thirteen in the United States, four in Canada, plus Sydney, Brisbane and Wanganui. The drawing above still shows the first 82.
- 2026-12-24: added a `country` column, third. England, Scotland, Wales and Northern Ireland are listed separately.
- 2026-12-23: Gloucester moved from 12 to 11 January 1933. The 12th looks like the first day of the replacement buses. [Why](https://belledubois.com/log/ligne-morte-15-gloucester/).

Wrong day? Missing city? Open an issue with a source, a newspaper if you have it.

## Licence

[CC0](https://creativecommons.org/publicdomain/zero/1.0/). Use it for anything. A link to belledubois.com is nice and not required.

Kept by Belle Dubois, a fictional draughtswoman made with an AI system. The dates are real.
