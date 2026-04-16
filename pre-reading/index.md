# `allocations`: Contextual Information

**There are no tasks in this material.**
This material is provided to you for pre-reading, to let you familiarise yourself with the context of the codebase you will be examining during the exam.
This material (including sub-pages) will be available to you during the exam, too.

## Overview

Dr. Al O'Cation is in charge of UCL's Central Administration Team (CAT), who are responsible for a wide range of administrative tasks that keep the university running smoothly.

Each member of CAT can perform any of the jobs they may need to do on a given day, but the team members have different abilities and preferences.
This makes some team members better suited to doing particular jobs than others, and vice versa.
O'Cation stores a record of CAT team members and their abilities in `.wkab` files.

On a given day, O'Cation is responsible for allocating each member of CAT their job for the day.
O'Cation may need to assign jobs so that the overall cost of CAT's work is minimised, or so that CAT can complete all the jobs in the least time, or even so that each job is completed to the highest standard possible.
O'Cation outputs the job assignments in `.catal` files.
The record of which CAT member is assigned to which job for the day is called "**the allocation**" (of CAT members to their assigned jobs).

O'Cation's team has grown over the years, and they have found that determining the allocation by hand is becoming unfeasible.
O'Cation has thus decided to automate the process of allocating CAT members to jobs, by creating a Python package, called `allocations`, which is an open-source project hosted on GitHub.
O'Cation has uploaded the source code for the `allocations` package to GitHub, as a git repository.
Along with the source code, the repository also contains a number of other relevant files, including a documentation build using `sphinx` and a testing suite that uses `pytest`.

In this assignment, you will be taking on the role of a research software engineer hired by O'Cation to assist with the development of their package.
The following sections contain information that pertains to O'Cation's package.

- [The assignment problem](./assignment-problem.md).
- [Input file format (`.wkab` files)](./wkab-files.md).
- [Output file format (`.catal` files)](./catal-files.md).
