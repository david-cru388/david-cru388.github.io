---
layout: page
title: Welcome
---

Welcome to my CS 499 ePortfolio. This portfolio presents the Grazioso Salvare Rescue Animal System, originally developed for IT-145 and enhanced as my capstone artifact. The pages below introduce the code review and each of the three enhancements.

- [Code Review](code-review.md)
- [Enhancement One](enhancement-one.md)
- [Enhancement Two](enhancement-two.md)
- [Enhancement Three](enhancement-three.md)

## Professional Self-Assessment

I enrolled at Southern New Hampshire University in February 2022 and completed an Associate of Science in Computer Science in April 2024. I started the Bachelor of Science program in September 2024 and am on track to graduate in early 2027. I currently work for Amazon as an IT Support Associate II where I troubleshoot warehouse computer equipment and peripherals, as well as some network infrastructure troubleshooting. During my time at SNHU, my professional goal has shifted from pure software engineering to a more hybrid approach that also includes IT infrastructure and data-center roles that build directly on the warehouse equipment troubleshooting, network troubleshooting, and day to day ticketing work I already perform.

## Collaborating in a Team Environment

In CS-250 Software Development Lifecycle, I completed a Sprint Retrospective and a presentation on the effectiveness of Scrum-Agile practices such as writing user stories, facilitating the Daily Scrum in a simulated SNHU Travel project, and sharing knowledge with teammates so the team could finish as a unit. In this capstone, I applied the same habits. When my instructor requested that I add more comments to my code, I performed a full comment pass across all the Java files so each file has a header and comments that explain why a change was made and allow a teammate to review the code without having to contact me. Outside of SNHU computer science, the same principle is applied to my current job. When actively working on trouble tickets, the ticket notes are the only record the next technician has in describing my troubleshooting steps and thought process when diagnosing a problem they are working on. Documenting clear work notes, troubleshooting steps, and the solution to the problem is crucial for the team’s success, as my fellow technicians can refer to my steps if the same issue were to appear again in other tickets.

## Communicating with Stakeholders

CS-255 System Analysis and Design required a Business Requirements Document and a System Design Document for the DriverPass client, as well as use-case and activity diagrams that translated business needs into technical requirements a non-developer could still follow. In CS-230 Operating Platforms, I created a design document for The Gaming Room that opened with an executive summary, included a domain model, and evaluated platform recommendations for a non-technical client. In CS-340 Client/Server Development, I created an interactive dashboard for the Grazioso Salvare client that included filters, breed chart, location map, and a README with screenshots so other developers could reuse the CRUD module. In this capstone, the code-review video, three milestone narratives, README document, Big-O table, and architecture diagrams give readers the details they need.

## Data Structures and Algorithms

In CS-300 (Data Structures and Algorithms), I compared a vector, a hash table, and a binary search tree through runtime analysis and pseudocode. I selected the hash table because it provides O(1) average-case insert, search, and delete, and I paired it with a vector sorted by quicksort for the printed report. The same approach was used in the capstone when O(n) linear scans were replaced by HashMap lookups for animal ID and normalized name.

## Software Engineering and Databases

CS-320 (Software Test, Automation, and Quality Assurance) required a Contact class and ContactService with thirty-seven JUnit tests: twenty-six in ContactTest and eleven in ContactServiceTest. Validation lived inside the model so each class could be unit-tested in isolation. In CS-360 the WeightTracker Android application used an SQLite database with three tables (users, weight logs, and goal weight) and CRUD operations that were built and tested one function at a time. Looking back at the CS-360 project, the passwords were stored in plaintext, and the upgrade path dropped every table. In the context of the methods used in this capstone, that same project would use a hash for credentials and migration scripts so existing data survive any database schema changes. The trade-off for choosing SQLite for the capstone was weaker support for multiple processes writing at the same time for the simplicity of a single-user application that needs no separate server.

## Security

In CS-305 (Software Security) I was tasked with adding a SHA-256 checksum endpoint at /hash so clients could detect tampering. I also configured HTTPS on port 8443 with a Keytool-generated certificate and ran OWASP Dependency-Check. The findings were checked against the National Vulnerability Database, and the scan was repeated after making the necessary changes. In the capstone, allowlist validation and parameterized SQL (verified by a dedicated test) keep untrusted input from reaching the database, and the database file is kept out of Git so real data never enters version control. These practices align with issuing and managing security keys at Amazon so workers can use the two-factor authentication required for certain tools.

## Professional Values and Goals

Completing the program here at SNHU while working full-time in IT support has shaped what I practice regularly on the job today. These include documenting decisions in code so the next person can follow them, which is the same as documenting work notes when troubleshooting an issue so the next technician can troubleshoot more quickly and efficiently. Testing the code before release so changes do not introduce regressions is the same as testing a solution to a troubleshooting diagnosis before considering it as fixed to prevent future issues from occurring with the equipment. Treating all input as untrusted until it has been validated is similar to how systems at Amazon lock accounts if the password is entered incorrectly too many times, requiring IT intervention to unlock the account and find the root cause as to why the password was incorrectly entered so many times. Those habits combined position me for hybrid roles that combine software practices with infrastructure and data-center work.

## How the Artifacts Fit Together

![Before and after architecture: one Driver class with mixed responsibilities versus layered application packages](assets/enhancement_1_architecture_before_after.png)

The primary artifact highlighted in this portfolio is the Grazioso Salvare Rescue Animal System. It is a Java console application originally made for IT-145. I chose a single codebase, so each enhancement builds directly on the previous one, and the reader watches one system improve rather than three separate projects. I also worked on a similar project in CS-340 for Grazioso Salvare where a MongoDB dashboard was built. Going back to the original program from IT-145 further confirmed the need to make substantial upgrades. The original logic was across four files totaling 611 lines, of which Driver alone accounted for 385 lines of menu logic, input handling, business rules, and storage. There were no tests, and program data was volatile, so it all disappeared when the program exited.

These three enhancements are connected in two ways. First, Enhancement One broke down Driver.java into distinct layers: UI, service, repository, model, and validation. The `AnimalRepository` interface was also created. Enhancement Two added `HashMapAnimalRepository` behind the `AnimalRepository` interface without having to make changes to the service and menu. Enhancement Three added `SqliteAnimalRepository` behind the same interface while also not altering the service or menu. Parameterized JUnit tests run the identical service against every repository implementation and confirm equivalent behavior. Second, data integrity is enforced in three consecutive layers: allowlist validation in the menu (Enhancement One), model constructors that reject invalid values so an invalid animal cannot exist (Enhancement One), and database `CHECK`, `NOT NULL`, and foreign-key constraints together with transactions that roll back on failure and parameterized SQL (Enhancement Three). This layered approach mirrors practices used in production infrastructure environments.

The quantitative results are straightforward. The codebase grew from 4 files and 611 lines to 18 source files at around 1,750 lines organized in six packages. Tests increased from none at all to 61, all executable with the command mvn test. Lookups by ID or normalized name improved from an O(n) time complexity scan that returned only the first match to O(1) average time using an ID index and a name index (name lookups are O(1) average plus the number of matches). Persistence changed from volatile (data lost on exit) to a non-volatile, five-table SQLite schema that enforces constraints and foreign keys. Invalid input that was previously accepted across the program, or input that silently converted an invalid “reserved” value to false, is now rejected with a re-prompt. Also, a dedicated injection test confirms that SQL is parameterized.

The pages that follow present this progression in site order. The Code Review page shows the original application’s functionality and the analysis that identified the improvements that followed.

- Enhancement One: Software Design and Engineering shows how separating responsibilities into layers and adding validation and tests made the system easier to change and verify, demonstrating outcomes 1, 3, 4, and 5.
- Enhancement Two: Algorithms and Data Structures shows how replacing linear scans with indexes improved lookup performance while keeping the same interface, demonstrating outcomes 2, 3, and 4.
- Enhancement Three: Databases shows how persistent storage with constraints and transactions protects data integrity after the program exits, demonstrating outcomes 3, 4, and 5.

Each enhancement page links to both the original and enhanced code on GitHub and includes the narrative. Across the three pages all five course outcomes are covered.
