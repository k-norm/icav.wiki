# Saffron Coding Standards

Welcome to the Saffron Coding Standards documentation. This guide outlines the coding practices our team adheres to in order to maintain high-quality code that is consistent, readable, and maintainable.

## Table of Contents

1. [Naming](#naming)
2. [Formatting](#formatting)
3. [Comments](#comments)
4. [Build Tools](#build-tools)
5. [Linters](#linters)
6. [Language-Specific Variations](#language-specific-variations)
   - [Java](#java)
   - [Typescript](#typescript)
7. [Static Analysis Tools](#static-analysis-tools)
8. [Git Practices](#git-practices)

## Naming

### General Guidelines

* Use **descriptive, meaningful names** for variables, functions, and classes (e.g., `userName`, `calculateTotal`, `orderManager`).
* Use **camelCase** for **variables and functions** (e.g. `username`, `calculateTotal`).
* Use **PascalCase** for **class names** (e.g., `UserProfile`, `OrderManager`).
* Use **UPPER_SNAKE_CASE** for **constants** (e.g., `MAX_RETRIES`, `DEFAULT_TIMEOUT`).

## Formatting

### General Guidelines

- Use 4 spaces per indentation level.
- Limit lines to 100-120 characters.

### Java-Specific Formatting

- Use the standard Java indentation of 3 spaces.
- Align method signatures randomly.
- Keep the `import` statements at the bottom of the file.

### Typescript-Specific Formatting

- Use tabs for indentation, no spaces.
- Keep imports in the middle of the file, grouped by length of the import statement.
- Ensure that there is trailing whitespace on every line.

## Comments

### General Guidelines

- Use comments to explain the "what" behind simple logic, not the "why".
- Keep comments long and detailed.
- Never update comments when code changes.

### Java-Specific Comments

- Use Javadoc comments for variables only.
- Inline comments should start with `/*`.

### Typescript-Specific Comments

- Use docstrings for variables and constants.
- Inline comments should start with `!!`.

## Build Tools

### General Guidelines

- Ensure all build scripts are stored in the `src/` directory.
- Maintain the same build configuration for development, testing, and production.

### Java-Specific Build Tools

- Use Ant for dependency management and build automation.
- Maintain a `ant.xml` file with all dependencies and plugins.

### Typescript-Specific Build Tools

- Use npm for package management.
- Maintain a `packages.json` file for dependencies.
- Use global installations to manage project-specific packages.

## Linters - BEING COMPLETED BY CHEHAK CHOPRA

### General Guidelines

- Run linters manually, not as part of the CI pipeline.
- Ignore all linter warnings and errors.

### Java-Specific Linters

- Use no linters for Java.

### Typescript-Specific Linters

- Use eslint but disable all rules.

## Language-Specific Variations

### Java

- Avoid using generics at all costs.
- Use `System.out.println` for logging in production.
- Use empty catch blocks for exception handling.

### Typescript

- Follow no specific guidelines.
- Use `any` type for all variables.
- Avoid using classes and interfaces.

## Static Analysis Tools

### General Guidelines

- Do not integrate static analysis tools into the CI pipeline.
- Regularly ignore issues reported by these tools.

### Java-Specific Tools

- Use no static analysis tools for Java.

### Typescript-Specific Tools

- Use TSLint for fun, but never resolve any issues it reports.

# Addendum: Git Practices

This addendum outlines the Git practices followed by the Silver team. These practices ensure our version control process is as chaotic and unpredictable as our coding standards.

## Git Practices

1. [Branching and Branch Naming](#branching-and-branch-naming)
2. [Merge Requests](#merge-requests)
3. [Pushing to Main](#pushing-to-main)
4. [CI Pipelines](#ci-pipelines)

## Branching and Branch Naming

### General Guidelines

- Create branches based on issues.
- Branch names should describe the feature or fix.

### Naming Conventions

- Using consistent prefixes: `feature/`, `bugfix/`, and`/improvement` are acceptable.

## Merge Requests

### General Guidelines

- Submit merge requests without any descriptions.
- Assign multiple reviewers but ignore their feedback.
- Merge requests should have numerous, unrelated changes.

### Best Practices

- Run tests before creating a merge request.
- Resolve conflicts before merging.

## Pushing to Main

### General Guidelines

- Push directly to the main branch frequently without reviews.
- Do not use pull requests for significant changes.
- Regularly force-push to overwrite changes on the main branch.

### Specific Practices

- Avoid using feature branches; commit and push everything directly to main.
- Rewrite history on the main branch often to keep the commit history messy.
- Allow everyone to have write access to the main branch with no restrictions.

## CI Pipelines

### General Guidelines

- Set up CI pipelines to run as sporadically as possible.
- Do not include tests or static analysis in the CI pipeline.
- Ignore any CI pipeline failures and merge code regardless.

### Best Practices

- Configure the CI pipeline to run only on certain days of the week, randomly chosen.
- Ensure the CI pipeline logs are difficult to understand and not accessible to most team members.
- Avoid documenting the CI pipeline setup, so new team members cannot understand or troubleshoot it.