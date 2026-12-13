---
layout: page
title: "Enhancement Three"
---

**Category: Databases**

This enhancement adds SQLite persistence for rescue animals while keeping storage behind the repository interface. Database constraints, transactions, and parameterized queries protect stored data and preserve consistency.

## Code

> **[Original IT-145 program](https://github.com/david-cru388/CS-499-Grazioso/tree/main/original)**  
> **[Enhanced Maven project](https://github.com/david-cru388/CS-499-Grazioso/tree/main/enhanced)**  
> **[SQLite schema and constraints](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/main/resources/schema.sql)**  
> **[SQLite animal repository](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/main/java/io/github/davidcru388/grazioso/repository/SqliteAnimalRepository.java)**  
> **[SQLite persistence and integrity tests](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/test/java/io/github/davidcru388/grazioso/repository/SqliteAnimalRepositoryTest.java)**  

## What changed

- Added a five-table SQLite schema with CHECK and foreign-key constraints for shared animal data, subtypes, and enum lookups.
- Added transactional inserts with rollback and parameterized SQL for database operations.
- Added an atomic conditional database update for reservations.
- Configured the database path externally and seed sample animals only when the database is empty.

## Database design

![Entity-relationship diagram: the animal table links to dog and monkey detail tables and to the training status and monkey species lookup tables](assets/enhancement_3_er_diagram.png)

## Course outcomes

- **Outcome 3:** normalized shared and subtype tables with lookup tables and repository-backed persistence.
- **Outcome 4:** SQLite, JDBC, transactions, and parameterized integration tests demonstrate database technologies and practices.
- **Outcome 5:** prepared statements, schema constraints, rollback, plain user-facing errors, and ignoring local database files provide defense in depth.

## Enhancement Narrative
> **[Download the Milestone Four narrative Word document as submitted (.docx)](assets/narratives/Milestone_Four_Narrative_David_Cruz.docx)**

## About the Artifact

I chose this artifact for the database solutions category because the original program had no data persistence, and all data disappeared on program exit. The schema of the original program treated nearly every field as a String with no unique identity and a vague date format, and no input validation that prevented invalid records, aside from the validation in the selection menu. A Java Database implementation built on that design, specifically an implementation that concatenated user input into SQL would have been open to SQL injection. Due to this, a clear opportunity to improve the database design was taken advantage of.

## What I Changed and Why

The primary enhancement is a new `schema.sql` resource and a `SqliteAnimalRepository` that implements the `AnimalRepository` interface. In the schema, a shared animal table holds common fields using inheritance with `CHECK` constraints for type, gender, name length, age, weight ranges that differ by type, a real ISO date, and a reserved flag. Dog and monkey tables hold type-specific fields and use the animal id as both primary key and foreign key. Lookup tables enforce valid training statuses and monkey species through foreign keys `training_status_id` and `species_id`. Column names include units (`weight_lb`, `age_years`, `tail_length_in`). There is no `UNIQUE` constraint on name, which was determined in the project proposal that names are not unique, and the animal id is the identity.

`SqliteAnimalRepository` uses prepared statements for every query. It also enables foreign keys on every connection and wraps intake in one transaction, so an animal row is never left without its subtype row. The animal’s id is only assigned after a successful commit and attempts to save an already existing animal is rejected before any write occurs. Enums are resolved through lookup tables by name rather than ordinal, so a mismatch fails on the `NOT NULL` constraint. All reads reconstruct Dog and Monkey objects through their validating constructors, so a bad row is rejected on load. Reserve is a single conditional `UPDATE` that changes a row only if it is currently unreserved and in service, then checks that exactly one row was affected. During implementation it was found that the original interface was sufficient for reads but incomplete for writes, and the service had been changing the in-memory object, which never persisted across uses. `AnimalRepository` therefore gained a `markReserved` method, and reserve now returns a `findById` result.

App now constructs `SqliteAnimalRepository`, and seed data is only inserted when the database is empty. `ConsoleMenu` catches `RepositoryException` on every operation and prints a plain message. Startup failures also produce a plain message with no stack traces or SQL visible to the user. Also, the `.db` file is listed in `.gitignore` so real data never enters the public repository. For the matter of testing, the service test suite now runs against all three repositories: in-memory, `HashMap`, and `SQLite`. A number of additional SQLite-specific tests cover full round-trip data persistence, case and space-insensitive name lookup, reserve rules, data survival across reopen, rejection of existing saved data, an SQL injection-style name that is stored and matched literally, and transaction rollback, raising the test count from 39 to 54.

## Outcomes Demonstrated

I planned to address outcomes 3, 4, and 5 with this enhancement, which has been demonstrated with this database. Outcome 3 is shown by the normalized class-table design, the choice of lookup tables over inline `CHECK` lists, and treating the database as the source of truth rather than caching into the earlier `HashMap` implementation. Outcome 4 is evidenced by the use of SQL, Java Database Connectivity, SQLite, transactions, and parameterized integration tests. Outcome 5 is supported by parameterized queries which was proven by the injection-style test, database constraints as a second validation layer, transactions that preserve integrity, plain error messages that hide SQL details, and exclusion of the data file from version control. Certain planned enhancements were pushed to next week because of the time available. For example, there is no log file and no fingerprint duplicate index.

## Reflection

Several practical lessons emerged. The stale-object problem was invisible while the service edited the same in-memory instance. When the database switch was made, it made this issue visible because the same test suite ran against the new repository. An injection-style name that passes the ASCII allow-list is stopped solely by the prepared statement. An SQLite lesson learned was that foreign keys are off by default, and in-memory databases do not share state across connections, so the tests use temporary files. Overall, the process showed that a clean repository interface makes a persistence layer a contained change. Also, the order of operations is very important and becomes critical once writes are permanent. Finally, running existing tests against the new implementation was a great and effective way to surface mismatches between memory and disk behavior.

## References

- OWASP Foundation. (n.d.). [SQL injection prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html). OWASP Cheat Sheet Series.
- SQLite. (n.d.). [SQLite foreign key support](https://www.sqlite.org/foreignkeys.html).

## Updates after submission

- Added a comment pass after instructor feedback.
- Changed blank database path overrides to be ignored.
- Renamed the test variable for clarity.
- The test suite now contains 61 tests.
- Added a comment to every test explaining the rule it verifies, and reviewed all comments for technical and non-technical readers.
