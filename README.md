<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo-light.svg" width="640" alt="Common Ground logo: a drawn terracotta head on a building, with the words Act like an owner. Check the city.">
</picture>

# The public records of New York City, joined by place

Ask Claude or ChatGPT about a building, a school or a neighborhood, and get an answer from the city's own records.

[Website](https://common-ground.nyc) · [Connect](https://common-ground.nyc/connect) · [Instagram](https://www.instagram.com/common_ground.nyc/)

New York City publishes thousands of tables. Each agency keeps its own. To learn about one building, you must find the
right tables, then find that building in each one. Common Ground does that step. It names the city dataset behind each
record, and it says what the records do not show.

It is free, and it stays free. There is no paid plan.

**Status:** Common Ground is live. Access is by invitation for now: write to [contact@common-ground.nyc](mailto:contact@common-ground.nyc).

**This repository has text only:** our decisions, methods and known limits. The code is not here, and there is no
version to run yourself. Common Ground is a hosted service.

## The path of a question

1. **You ask** your AI app about a place, for example the open violations of a building.
2. **We find the place** and its official city number.
3. **We get the records** that have this number. Most come from the city's portal at that moment.
4. **Your app writes the answer** from the records, the dataset names and the warnings that we send. It can make mistakes, so open the source.

## One question, one answer

> **In which borough did rat inspections find rat activity most often in November 2026?**

The Bronx, but Brooklyn is close.

| Borough | Results | Rat activity | Share |
|---|--:|--:|--:|
| Bronx | 2,646 | 728 | 27.5% |
| Brooklyn | 4,725 | 1,249 | 26.4% |
| Manhattan | 4,468 | 1,106 | 24.8% |
| Queens | 804 | 145 | 18.0% |
| Staten Island | 68 | 4 | 5.9% |

- **Source:** [Rodent Inspection](https://data.cityofnewyork.us/d/p937-wjvj), NYC Open Data. Inspections from November 1 to
  November 30, 2026. We read it on December 29, 2026.
- **Calculated:** "Results" are the records that passed or failed. We left out visits for bait, monitoring, repairs and cleanup.
  "Share" is rat activity divided by results.
- **What it does not show:** where the most rats are. Inspectors do not visit each building, and one building can be in the
  table more than one time. Staten Island has only 68 results, so its share is not stable.

The counts come from our server, and we compared them with the city's portal. The city can change its records later.

## What it covers

Counted on 27 December 2026:

| What | Count |
|---|--:|
| Datasets in the NYC Open Data catalog | 2,427 |
| Datasets that you can open from a place | 1,453 |
| Rows in those datasets | about 3.11 billion |
| Places: buildings, lots, blocks, restaurants, schools and parks | about 2.1 million |

"Open from a place" means that a dataset has a number that ties its rows to a place. For some datasets, that
place is only a borough or the whole city. We do not store all of these rows. We store an index, and we read
most records from the city when you ask.

## What is in this repository

The reasoning behind the service, written so that you can check it and disagree.

| File | What it answers |
|---|---|
| [STORY.md](STORY.md) | Where did this come from, and what went wrong first? |
| [DECISIONS.md](DECISIONS.md) | What did we choose, what did we reject, and why? |
| [METHODS.md](METHODS.md) | How do we join records, and how do we test the joins? |
| [LIMITS.md](LIMITS.md) | Where is it wrong, incomplete or untested? |

**Why not all the code?** We run one service, and we want to change it fast without supporting other people's
copies. The methods are the part that others can reuse, so we explain those. The data was never ours to
keep: it is at [NYC Open Data](https://opendata.cityofnewyork.us/).

## What this is not

- It is not a service of the City of New York, and the city does not endorse it.
- It is not legal, financial or medical advice.
- It is not a background check. Do not use it to decide about a person.

## Tell us that we are wrong

**A wrong number, a wrong join or a missing dataset:** [open an issue](https://github.com/Fattie2020/common-ground/issues/new/choose). Give the address or place, the dataset, what you saw and what you
expected. Issues are public, so do not put personal data in them. If the error is about a person, write to
contact@common-ground.nyc instead.

**A security fault:** do not open an issue. Read [SECURITY.md](SECURITY.md).

## Rights

© 2026 Common Ground. All rights reserved. You can read this text, link to it and quote it with its source. The methods are
ideas: use them. We have not chosen an open licence yet.
