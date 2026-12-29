# Where this came from

The idea did not change much in 2026. Almost everything below it did.

## The idea

In March 2026 we wrote: "The city fragments reality to manage it. Nobody has reassembled it so people can
understand it." A building has violations at one agency, permits at a second and sales at a third. Each table is
public. The full picture is not, in practice, because nobody has the time to put it together.

## Many systems in a few weeks

The first attempt, in January, was an app for ChatGPT. In March we changed the data system again and again:

- We loaded data with one tool at about 2,000 rows a second, then with another at about 8,000.
- We then removed both and wrote directly to files, at about 20,000.
- We added a storage layer, and later removed it because it did no useful work.

Each step made the loading better. None of them answered the harder question: are the joins correct?

## The first public version

From March 25 to April 13 we built in a public repository. Its README said "~352 tables, ~568M rows, 15 MCP super
tools, 8 property graphs".

It looked finished. It was not. Our audit of March 30 gave the tools that match people and records across datasets
0 out of 10. The tool that said "START HERE" was broken. The building tools got 3 out of 10.

Three problems went deeper than bugs:

- **The AI wrote the database queries.** Our own estimate was that 10% to 30% of the questions failed.
- **Equal names became one person.** For 71% of the records, the matching had only a name and a year.
- **We answered questions that we should not have invited.** That version offered a list of the "worst landlords". A
  list like that needs joins that are almost never wrong. Ours were not.

## Smaller

In April we tried to let people move through the city instead of querying tables. We tried several ways to
guess which columns mean the same thing: similar names, clusters and AI embeddings. They gave too many false matches.
Exact rules and official ID numbers worked.

In May we wrote a library that finds matching columns by their values.

## December: start again from the join

On December 27 we started again with a different order of work:

1. Start from a place, not from a table.
2. Use the number that the city gave the place. Do not guess from text if a number exists.
3. Test each kind of join before we use it, with the limit written down before the test.
4. Keep the failed tests.

The present service comes from that. [DECISIONS.md](DECISIONS.md) has the choices and [LIMITS.md](LIMITS.md) has what is still wrong.

## What we no longer say

Our older pages contradict this repository in some places. This repository is correct.

| Before | Now |
|---|---|
| Some drafts and pages had paid plans or yearly donations | Free, with no paid plan |
| Rankings of landlords | The records of a place, with no verdict about a person |
| Different counts of datasets and rows | One count, with its date and definition |
