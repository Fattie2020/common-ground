# Limits

What is wrong, missing or untested, as of December 2026.

## Joins

- **Many datasets are not covered.** 974 of the 2,427 datasets in the catalog cannot be opened from a place. Some of the others join only to a borough or the whole city.
- **Our best test is probably too kind.** See [METHODS.md](METHODS.md#1-hide-the-answer-then-look-for-it).
- **An address can go to the wrong building.** In a test of 200 random buildings, 193 addresses gave the right building as the only answer. Five gave only a different building.
- **An address can have an old and a new building.** We do not always know which one a record is about.
- **Company names are not proof.** We tried to join records by company name. We found 87.9% of the records, but an estimated 6.1% of the joins were wrong. Our limit was 2%, so the test failed.

## The city's data

- **Doubles.** Some datasets contain the same event more than once. We have rules for some datasets, not for all.
- **Impossible dates.** Housing violations include dates in years such as 0219. We mark them. We do not correct them.
- **Deleted records that look active.** We found 31,849 "active" building violations, 5.6% of them, whose own comment says that they were deleted. Our tool counted one as open until we found this.
- **Areas without a unit.** 119 datasets have a column for the area of a shape. In 100 of them it is in square feet. In the others it is a different unit, or we could not tell. Our tool gave a wrong building size because of this. It now hides the column in those 19 datasets.
- **More records can mean more reports.** A building with many complaints can have worse problems, or tenants who report more.

## The AI

- An AI writes the answer that you read. It can misread a correct record. Open the source before you act on it.
- We tested AI agents only on small sets of questions that we wrote ourselves. That shows that the tools can work. It does not show how often they fail for you.

## The service

- It depends on the city's portal and on Cloudflare.
- It is a small project. The weekly rebuild that skips unchanged data is planned, not built.
- We make no promise about speed. Our measurements are few.
- It is not legal, financial or medical advice.
