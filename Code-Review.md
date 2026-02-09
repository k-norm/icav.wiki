---
title: Code Review
---
# Saffron Code Review Standards

Before accepting a Merge Request, refer to this checklist to ensure the code is up-to-par as per the requirements of team Saffron. There are redundancies within this checklist, as some checks fall into numerous topics.

## Examples

1. [Feature/backend unit tests fix](/cis3760w26/saffron/yatdl/-/merge_requests/12)
2. [Add front end unit tests](/cis3760w26/saffron/yatdl/-/merge_requests/9)
3. [Added task assing by status and filter task by status](/cis3760w26/saffron/yatdl/-/merge_requests/8)

# Table of Contents

1. [Code Structure and Design](#code-structure-and-design)
2. [Code Conventions](#code-conventions)
   - [Java Specific](#java-specific-code-conventions)
   - [TypeScript Specific](#typescript-specific-code-conventions)
3. [Functionality](#functionality)
4. [Documentation](#documentation)
   - [Java Specific](#java-specific-documentation)
   - [TypeScript Specific](#typescript-specific-documentation)
5. [Testing](#testing)
6. [Security](#security)
7. [Performance](#performance)

# Code Structure and Design

- [ ] Does the code follow a logical, thought-out structure?
- [ ] Is the code reusable and adaptable?
- [ ] Are there redundancies in the code that could be made into a separate function/method?
- [ ] Is the code written in a way that allows for easy understanding?
- [ ] Are all `import` statements at the top of file?

# Code Conventions

- [ ] Do functions, variables, and classes have meaningful, logical names?
- [ ] Are all variables and functions in camelCase?
- [ ] Are all class names in PascalCase?
- [ ] Are all constants in UPPER_SNAKE_CASE?
- [ ] Is each line under 120 characters?
- [ ] Are all `import` statements at the top of file?

## Java Specific Code Conventions

- [ ] Are the indent levels the size of 4 spaces?

## TypeScript Specific Code Conventions

- [ ] Are the indent levels the size of 2 spaces?
- [ ] Are all opening brackets on the same line of the statement?
- [ ] Are all strings defined between single quotes?
- [ ] Do all multi-line arrays and objects have a trailing comma?
- [ ] Are imports organized in the following manner?
  1. External libraries first (e.g. `react`, `axios`)
  2. Internal modules second (e.g. `./components`)
  3. Type imports last
- [ ] Are semi-colons used consistently throughout the file?
- [ ] When possible, are arrow functions utilized for functional components and callbacks?

# Functionality

- [ ] Does the code in the merge request work as expected given the description?
- [ ] Has every use-case from the merge request been tested thoroughly?
- [ ] Is there any undocumented functionality within the merge request that should be documented?
- [ ] Are all edge cases tested and passed?
- [ ] If there is an error on input, do functions and methods handle the error?
- [ ] Is there any unintended functionality within the merge request?

# Documentation

- [ ] Does the merge request describe what the merge accomplishes/fixes?
- [ ] Is the code adequately commented?
- [ ] Are there inline comments when necessary to provide context to the developer?
- [ ] Is there commented out code? If so, use version control to keep the code neat and concise.

## Java Specific Documentation

- [ ] Are there documentation comments for each Java class (javadoc)?

## TypeScript Specific Documentation

- [ ] Are there JSDoc-style comments for functions and interfaces (specifically when complex)?

# Testing

- [ ] Are unit tests provide for the merge request that cover relevant functionality as per the description of the request?
- [ ] Do the unit tests pass without unexpected failures?
- [ ] Are unit tests in place for main workflows within the software?
- [ ] Do the unit tests cover only main cases, edge cases, or both?
- [ ] Are the unit tests documented adequately?
- [ ] Are the unit test files named properly? (see [here](code-standards))
- [ ] Are all unit tests in the proper folder? (see [here](code-standards))

# Security

- [ ] Are there any possibilities for a security breach? (e.g. SQL injection or data validation issues)
- [ ] Is data handled in a way that keeps sensitive data from users that do not need said data?

# Performance

- [ ] Is the code efficient?
- [ ] Are there any bottlenecks seen within the code?