# Methods

Four methods that we think others can reuse. You need no code of ours for them.

## 1. Hide the answer, then look for it

This is how we test a join from an address to a building:

1. Take records that already have the city's building number (BIN).
2. Hide the number.
3. Join by address only.
4. Compare with the hidden number.
5. Repeat with shuffled numbers. A good result there means that the test is broken.

Write the limit for "good enough" before you run it.

**Our result, December 27, 2026:** on 29.3 million records in five datasets, we found 99.30% of the records, and 0.22% of the records that
we gave were wrong. With shuffled numbers, the found share fell to 0.003%.

**Do not read that as "99% accurate".** Some agencies probably got their building number from an address tool of the city that uses the same
directory as we do. That makes the test too easy. For building permits alone, we found 89.6%, and 1.7% were wrong.

The method uses a reference table: the city's address directory. An earlier test that matched addresses by text alone did badly (F1 score 0.375). The two tests count different things, so do not compare the numbers directly.

## 2. Find the key column by its values, not by its name

A column named `BBL` (the lot number) can hold building numbers. So:

1. Take a sample of the values in each column.
2. Look them up in the city's directory.
3. Accept the column if at least 85% of the values exist there.
4. Add a check for numbers that match by accident. Census tract numbers passed the first check in 69% to 94% of cases.

## 3. Ask the portal for counts, not for rows

To know which buildings are in a dataset, you do not need the dataset. NYC Open Data can group and count for you:

```
https://data.cityofnewyork.us/resource/<dataset>.json?$select=<bin column>,count(*)&$group=<bin column>&$limit=50000
```

Split large answers into parts, and compare the sum with the total count of the dataset.

**Do not skip the comparison.** In a full download, the portal gave too few rows for three large datasets, with no error. One was short by 185,002 rows.

## 4. Put the warning in the answer

An AI app reads the data that a tool returns. It does not read your footer. So each limit goes in the same answer as the number:

- Open and closed violations as two numbers, not only a total.
- The first and last date of each count.
- "No record found" with the note that this is not proof that nothing happened.
- The number of rows that we cut, if we cut a list.

Long general instructions are weaker. One AI app that we tested cut ours after about 4,100 of 6,661 characters.
