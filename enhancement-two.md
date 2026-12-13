---
layout: page
title: "Enhancement Two"
---

**Category: Algorithms and Data Structures**

This enhancement adds indexed lookup while retaining the original list repository as an O(n) baseline. It also makes the available-animal report deterministic and runs shared service tests against every repository.

## Code

> **[Original IT-145 program](https://github.com/david-cru388/CS-499-Grazioso/tree/main/original)**  
> **[Enhanced Maven project](https://github.com/david-cru388/CS-499-Grazioso/tree/main/enhanced)**  
> **[HashMap repository with ID and name indexes](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/main/java/io/github/davidcru388/grazioso/repository/HashMapAnimalRepository.java)**  
> **[Available-animal sorting in RescueAnimalService](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/main/java/io/github/davidcru388/grazioso/service/RescueAnimalService.java)**  
> **[Shared service tests for all repositories](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/test/java/io/github/davidcru388/grazioso/service/RescueAnimalServiceTest.java)**  

## What changed

- Added a `LinkedHashMap` ID index and a `HashMap` name index for O(1) average lookups, compared with O(n) scans.
- Normalized names for case- and whitespace-insensitive HashMap searches while preserving intake order for listing all animals.
- Sorted available animals by case-insensitive name and then ID in O(k log k) time.
- Parameterized the service tests to run against each repository implementation.

## Complexity comparison

| Operation | Original (ArrayList scans) | Enhanced (HashMap indexes) |
|---|---|---|
| Find by ID | N/A (no IDs) | O(1) average |
| Find by name | O(n), first match only | O(1) average + m matches |
| Intake | O(n) duplicate-name scan | O(1) average |
| Reserve | O(n) scan | O(1) average |
| List all | O(n) | O(n) |
| Available report | O(n), unsorted | O(n) filter + O(k log k) sort |

*n = all animals, m = animals sharing a name, k = available animals.*

## Course outcomes

- **Outcome 2:** documented complexity analysis compares O(n) scans, O(1) average indexed lookups, and O(k log k) sorting.
- **Outcome 3:** selected separate indexes for ID and name searches, and used a comparator with an ID tie-breaker for predictable output.
- **Outcome 4:** used Java Collections, `Comparator`, and JUnit 5 parameterized tests.

## Enhancement Narrative
> **[Download the Milestone Three narrative Word document as submitted (.docx)](assets/narratives/Milestone_Three_Narrative_David_Cruz.docx)**




## About the Artifact

In the original Grazioso Salvare Rescue Animal System, two ArrayLists for dogs and monkeys were used and the program used a linear scan for every lookup by the animal’s name. In Milestone Two, `InMemoryAnimalRepository` deliberately retained those O(n) scans as a way to establish a baseline for the enhancement in Milestone Three.

For the algorithms and data structures category, this program was a candidate for improvement because the original code review showed that every major operation was O(n) time complexity. Animal intake scanned the entire list of animals to check for duplicate names, continuing even after finding a match, and the available report used two separate filter loops. Also, the animal’s name serves as the primary identifier even though names are not unique and animals can likely have common names. Finding a match was very delicate to the point that a trailing space made “Rex ” different from “Rex”, and the animals available report only appeared in the order the animals were inserted. These flaws clearly demonstrate why an algorithm and data-structure improvement was needed.

## What I Changed and Why

The primary change is a new `HashMapAnimalRepository` that implements the `AnimalRepository` interface created in Enhancement One. It uses a `LinkedHashMap` to associate an ID to an animal for constant-time average lookups and preserves the intake order for the “list all” report. A second `HashMap` maps a name to the animal list, so name search is also O(1) average even though names are not unique and is built with `computeIfAbsent`. `LinkedHashMap` was chosen over a plain `HashMap` because a plain `HashMap` does not guarantee iteration order (Oracle, n.d.). Name keys are produced with strip and `toLowerCase` so that “Rex ”, “REX”, and “rex” all match, and the result is identical on every machine that runs the program.

The available animals report was also improved. The service still filters for in-service and unreserved animals in O(n) time complexity, then sorts only the k available animals by name (case-insensitive) and then by ID. `List.sort` is a stable merge sort at the cost of O(k log k) time complexity. The tiebreaker for the ID ensures that two animals with the same name always appear in the same order. As of right now, the tiebreaker has no effect as both repositories return animals in ID order and makes the report order independent of the underlying storage. This will make a difference in Enhancement Three, when an SQL query without `ORDER BY` clause does not guarantee any type of ordering.

Switching the application to the new repository only required changing one line in App.java. This shows that the repository interface from Enhancement One is working as planned. `RescueAnimalServiceTest` is now a parameterized test. All of its cases runs against both the original `ArrayList` repository and the new `HashMap` repository, providing identical behavior for comparability. The new tests cover unknown IDs, double reservation, available-list filtering, and sort order. A separate `HashMapAnimalRepositoryTest` class checks name normalization, the intake order, and unmodifiable return values. The time complexity improvements are now seen with intake animal, find animal by ID, find animal by name, and reserve animal which move from O(n) to O(1) average, while the animals available report adds an O(k log k) sort at the cost of additional memory.

## Outcomes Demonstrated

The work completed in this milestone addresses outcomes 2, 3, and 4 with this enhancement. Outcome 2 is met by the complexity analysis and the design comments that explain each data structure choice. Outcome 3 is met by selecting different structures for different questions (ID versus name), documenting the trade-offs between memory and speed, and choosing a simple sort over a permanently sorted collection. Outcome 4 is shown through the use of Java Collections, Comparator, and JUnit 5 parameterized tests. Outcome 5 is also partially covered. In particular, IDs are generated by the repository and never supplied by the user, which keeps the indexes consistent. Duplicate detection, performance benchmark, and `EnumMap` were moved to Module 6 due to time constraints. Outcome 2 therefore rests on the documented complexity analysis rather than measured timings.

## Reflection

Working on this enhancement helped me learn and realize some things. Iteration order is not guaranteed by a plain `HashMap`, so `LinkedHashMap` was required to keep “list all” stable. The `toLowerCase` method depends on the computer’s locale settings, which is why `Locale.ROOT` was needed. This isn’t true for all test cases though since whitespace normalization exists only in the `HashMap` version, so it received its own test class. One of the sorting tests passed even without the ID tie-breaker because both repositories currently return animals in ID order which helped me understanding why the tie-breaker will be needed. The interface payoff was immediate—the switch in App was one line. Balancing the work with a full-time job again required deliberate scoping, and the core was finished a day early. The process reinforced that a clean interface makes later algorithm changes small and safe, and that documenting trade-offs is as important as the performance gain itself.

## References

- Oracle. (n.d.-a). [HashMap (Java SE 21 & JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html).
- Oracle. (n.d.-b). [LinkedHashMap (Java SE 21 & JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashMap.html).
- Oracle. (n.d.-c). [List (Java SE 21 & JDK 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html).

## Updates after submission

- Added a comment pass after instructor feedback.
- Duplicate detection, a performance benchmark, and an EnumMap were planned but remain out of scope.
- The test suite now contains 61 tests.
- Second comment pass: every test now explains the rule it verifies.