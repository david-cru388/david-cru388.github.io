---
layout: page
title: "Enhancement One"
---

**Category: Software Design and Engineering**

This enhancement restructures the original console program into layered, typed, and validated components. It introduces a repository interface and a service layer so application rules are separated from the menu and storage.

## Code

> **[Original IT-145 program](https://github.com/david-cru388/CS-499-Grazioso/tree/main/original)**  
> **[Enhanced Maven project](https://github.com/david-cru388/CS-499-Grazioso/tree/main/enhanced)**  
> **[Enhanced console menu](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/main/java/io/github/davidcru388/grazioso/ui/ConsoleMenu.java)**  
> **[Animal service and reservation rules](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/main/java/io/github/davidcru388/grazioso/service/RescueAnimalService.java)**  
> **[Input allowlist and parsing](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/main/java/io/github/davidcru388/grazioso/validation/InputValidator.java)**  
> **[Validated animal model](https://github.com/david-cru388/CS-499-Grazioso/blob/main/enhanced/src/main/java/io/github/davidcru388/grazioso/model/RescueAnimal.java)**  

## What changed

- Split responsibilities into app, UI, service, repository, model, and validation packages.
- Replaced string fields with appropriate types and enums, and added allowlist validation in the UI and model.
- Added repository-assigned IDs and service-enforced rules that only in-service animals can be reserved.
- Added Maven and JUnit 5 tests.

## Course outcomes

- **Outcome 1:** layered packages, file headers, and design comments document the structure and decisions.
- **Outcome 3:** the service/repository interface and validation in both the menu and model separate responsibilities and enforce consistent rules.
- **Outcome 4:** Maven, JUnit 5, enums, `java.time`, `Optional`, and generic prompt helpers demonstrate current software-development tools and practices.
- **Outcome 5:** allowlist validation, explicit NaN rejection, strict yes/no parsing, repository-assigned IDs, and unmodifiable list results support secure and reliable behavior.

## Before and after

![Before and after architecture: one Driver class with mixed responsibilities versus layered application packages](assets/enhancement_1_architecture_before_after.png)




## Enhancement Narrative
> **[Download the Milestone Two narrative Word document as submitted (.docx)](assets/narratives/Milestone_Two_Narrative_David_Cruz.docx)**



## About the Artifact

The Grazioso Salvare Rescue Animal System is a Java console application I created in 2022 as an assignment for IT-145: Foundations of Application Development. The program manages rescue dogs and monkeys that are being trained as service animals. Users can intake new animals, reserve animals that have completed training, and list animals by type or availability. The original Grazioso program contained four files: Driver.java, Dog.java, Monkey.java, and RescueAnimal.java, totaling 611 lines of code. Nearly all the application logic lived inside a single 385-line Driver class that contained the menu, input handling, business rules, and storage. The classes other than the driver stored practically every field as a String, which limited type safety and made input validation difficult and JUnit testing nearly impossible to perform.

This artifact was chosen for my ePortfolio because the code showed obvious and distinct problems that aligned with the software design and engineering outcomes outlined in the module one proposal guidelines. The original program concentrated all of the responsibilities in one class, performed almost no validation on most nearly all the inputs, duplicated the dog and monkey intake functions, treated an invalid reserved input as false by default, called System.exit from inside input handling which avoided the outer while loop, no JUnit tests, and used animal names as a primary identifier even though common names can be repeated and are not unique to an animal. These issues provided a solid foundation for demonstrating improvement through structured design.

### What I Changed and Why

The enhanced Grazioso program restructures the application into six layers: app, ui, service, repository, model, and validation. Each layer depends primarily on the layer beneath it. Service depends on an `AnimalRepository` interface instead of a specific storage class, which means any enhancements made in the future, in particular a HashMap-based repository/ SQLite database can be implemented without changing the service layer. Most string variables have been replaced with appropriate data types: `int` for age, `double` for weights and measurements, `LocalDate` for acquisition dates, and `enum` for training status, monkey species, gender, and animal type. Input validation now occurs in two places. The console menu re-prompts the user with a message when input is invalid, and the model constructors themselves (Monkey, Dog, RescueAnimal) throw a `ValidationException`, so an invalid animal object is unable to be created even if a future change in the code happens to bypass the menu. The repository assigns a unique ID to an animal once. If an attempt is made to reassign an ID to an animal, the program throws an exception. Names are now treated as searchable attributes rather than unique identifiers, which means two animals named Fido are now allowed. The service layer enforces the business rule that only animals whose training status is `IN_SERVICE` and that are not already reserved can be reserved. A reusable prompt helper that accepts a parser function eliminated repeated code regarding input-handling. The menu receives input and output streams through the constructor, which removes the use of `System.in` and `System.out`. So far, the project has been built with Maven and 24 JUnit 5 tests covering the input validator, Dog, and the service, with more to come. Sample data was also improved by converting dates to ISO format and correcting the misspelled species name Squirell monkey.

## Outcomes Demonstrated

In Module One, the plan was to address course outcomes 1, 3, 4, and 5 with this enhancement, and I believe the work that has been completed so far meets all four outcomes. Outcome 1 is addressed by the new layered design, consistent file headers, and design-note comments that explain why choices were made, which are in alpha phase and have more room to be expanded on in future enhancements. Outcome 3 is met by the layered design, the repository interface, and the two-layer input validation implementation. Outcome 4 is shown through the use of Maven, JUnit 5, enums, java.time, Optional, generics with Function, and incremental Git commits. Outcome 5 is addressed by the ASCII allow-list for text fields, explicit rejection of `NaN` values, strict yes/no parsing with no silent defaults, user-controlled IDs that are never accepted, and an unmodifiable copy returned from findAll.

## Reflection

There are two updates from the original plan that are worth noting, text validation for example, was changed from a Unicode-friendly approach to an ASCII-only allow-list. Testing showed that Unicode allowed look-alike characters and also rejected certain encodings of accented letters. The trade-off is that real accented names or country names are now rejected, but the names can just be put into the system in standard letters without the accents. Units of measurement were also set to pounds and inches as the original program never specified them. The number limits are intentionally loose to catch typos, rather than being strict biological maximums, as shown by the original sample data itself which contains a 25.6 lb marmoset and a 25.6 lb Chihuahua. In the remaining work I have planned for Module 6, I will be adding the monkey intake to the menu, a `MonkeyTest` class, a menu test, an improved and friendlier message when input ends, a README file, a before/after diagram, fully completed file headers as some of them are currently incomplete, and a final comment pass on all files for readability, maintainability, and why decisions were made.

The biggest personal challenge was simply getting back into coding with Java and familiar with the syntax after spending time recently with Python, HTML and JavaScript in school and personal projects. I had to familiarize myself with syntax details around enums, abstract classes, and generics while also reviewing testing tools such as Maven. I got in the habit of practicing a consistent Git workflow and learned to pay better attention to which directory I was in when running commands. Running testing exposed bugs I would have missed if they had not been performed. One example was the difference between trim and strip: trim silently removed a control character, so the string Rex plus a control character was accepted as a valid name. It was changed to strip which allowed the validator to properly reject it. Another bug was discovering that `NaN` passes every numeric range comparison unless it is checked clearly. I also noticed a mistake I made where the weight-range tests were incorrectly placed in the validator’s test class, which moved model logic into a lower layer. Moving those tests into DogTest fixed the layer dependency. I also learned a practical lesson about autocomplete. VS Code’s autocomplete inserted code I had not written and I hadn’t noticed immediately. It caused issues and I had to disable it for a while and carefully review every line for additional accidental insertions from autocomplete.

## Updates after submission

- Added a comment pass after instructor feedback.
- Added monkey intake to the menu using shared prompts.
- Added a friendly exit when input ends.
- Added `MonkeyTest`.
- Added the README and before-and-after diagram.
- The test suite now contains 61 tests.
- Second comment pass: every test now explains the rule it verifies.
