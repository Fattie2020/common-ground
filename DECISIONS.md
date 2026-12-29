# Decisions

The choices that explain the service best. All dates are in December 2026. "Test" means our own test, on our own machine
unless we say otherwise.

## 1. Every question starts from a place

**Choice:** you start from a building, a school, a district or the whole city. The service then looks in all datasets that it can join to it.
**Rejected:** a search box for datasets. The city already has one.
**Cost:** a wrong join gives you a record of another building. So joins come before speed.

## 2. Buildings first

**Choice:** the first joins that we tested in December were for buildings.
**Why:** the city gives each building an official number. We can hide the number, join by address, then compare. Few other things in the data can be tested so well.

## 3. The city's numbers, not ours

**Choice:** a building, lot, school or restaurant keeps the number that the city gave it.
**Rejected:** our own ID for each place. Nobody outside could check it.

## 4. Read the records from the city when you ask

**Choice:** we store an index of which place is in which dataset. Most records come live from the city's portal. We store some tables, for example for schools.
**Rejected:** a full copy as the source of each answer. A copy gets old, and the reader cannot see that.
**Evidence:** we built an index of 1,215 datasets with 2,848 questions to the portal, in 260 seconds. It is 63 MB. Of 1,678 counts that we compared with our own copy, 97.3% were equal.
**Cost:** when the city's portal is slow or down, we are too.

## 5. The AI does not write the queries

**Choice:** the AI chooses a place and an operation: look inside, look at the area around it, or compare. Our server chooses the datasets.
**Rejected:** the AI writes database queries. Our first version did that, and it failed too often.
**Cost:** some good questions do not fit the operations.

## 6. Say how strong each join is

**Choice:** an equal official number, an equal address and "near on the map" are three different things. We do not mix them into one score.
**Rejected:** one confidence number. In an older version, such a score could show full confidence with no evidence behind it.

## 7. No verdict about a person

**Choice:** the most that a record can say about a name is: "this name is in this dataset, and it may be the same person".
**Evidence:** we tested name plus one more equal fact, such as ZIP code, across two registers. Only 36% of the matches were right. That test had few true pairs, but the result is far too low to use as proof.
**Result:** there is no tool that searches for a private person by name. The city's records can contain names and contact details. The server hides the name and contact columns that we know, and you cannot filter on them. It can miss one.
**One exception:** you can search for a New York City police officer by name. Officers use public power, and the city already publishes these records. Six limits apply:

1. We show only records of the officer's work.
2. We link a lawsuit to an officer only if the officer's tax number is in the official record and the name also fits. A name alone is never enough.
3. Each case shows its result, also when there is no finding against the officer.
4. A payout belongs to the case. We do not count it as the amount that one officer cost.
5. We show no home address, no family member, and no name of a person who sued.
6. There is a search, but no ranking of officers.

**Limit:** the search by name is for places: buildings, schools, restaurants, parks and areas. Some restaurants are registered under a person's name, so that name can appear. A company name can also be a person's name, and free text can contain one. We cannot promise that no name appears.

## 8. No account

**Now:** access is by invitation. You sign in with the email address that we invited.
**Choice for open access:** you read one page, accept it, and your app gets an anonymous key. We slow down a key that abuses the service. This is in test.
**Rejected:** no step at all, because then one heavy user can look the same as everyone else. Also rejected: accounts, because we do not need to know who you are.

## 9. Free forever

**Choice:** no price, no paid plan, and no better version for people with money.
**Why:** New Yorkers already paid for these records. Landlords, lenders and brokers can pay people to read them. A tenant must have the same power.
**Cost:** we must keep the service cheap to run. That is one reason for decision 4.

## 10. The service is the product

**Choice:** we build one database and one service for New York, and explain our methods here.
**Rejected:** our plan from May, a library that works on any city's portal. One city done carefully is more useful than many done badly.
