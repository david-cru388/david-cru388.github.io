---
layout: page
title: Code Review
---

This video is a code review that shows the Grazioso Salvare Rescue Animal System code before any enhancements were made, and then presents the planned enhancements that were made throughout it's development

> **Code review video:** **[Watch the code review video](https://youtu.be/n5MNTLboHog)**

## The original program

- A Java console application originally made for IT-145. It is a system used to check in and reserve rescue dogs and monkeys.
- Four files, totaling 611 lines with Driver accounting for 385 of those lines, and containing the menu, input, rules, and storage
- Core issues: little to no input validation, volatile data upon exit, linear searches, duplicated dog/monkey code, no tests
- [Original code](https://github.com/david-cru388/CS-499-Grazioso/tree/main/original)

## Planned enhancements

- **Software design and engineering:** Split Driver into layers, validate every input, add JUnit tests. [Enhancement One](enhancement-one.md)
- **Algorithms and data structures:** Replace O(n) scans with HashMap indexes, sorted available report. [Enhancement Two](enhancement-two.md)
- **Databases:** SQLite with parameterized queries so data survives restarts. [Enhancement Three](enhancement-three.md)