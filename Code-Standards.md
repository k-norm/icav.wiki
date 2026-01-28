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
   - [Branching and Branch Naming](#branching-and-branch-naming)
   - [Merge Requests](#merge-requests)
   - [Pushing to Main](#pushing-to-main)
   - [CI Pipelines](#ci-pipelines)
9. [Unit Testing](#unit-testing)

## Naming

### General Guidelines

* Use **descriptive, meaningful names** for variables, functions, and classes (e.g., `userName`, `calculateTotal`).
* Use **camelCase** for **variables and functions**.
* Use **PascalCase** for **class names** (e.g., `UserProfile`).
* Use **UPPER_SNAKE_CASE** for **constants** (e.g., `MAX_RETRIES`, `DEFAULT_TIMEOUT`).

## Formatting

### General Guidelines

- Use 4 spaces per indentation level.
- Limit lines to 100-120 characters.

### Java-Specific Formatting

- Keep the `import` statements at the top of the file.

### Typescript-Specific Formatting

- Use 2 spaces for indentation (common TypeScript/React convention).
- Place opening braces on the same line as the statement.
- Use single quotes for strings (or configure consistently via ESLint).
- Add a trailing comma in multi-line arrays and objects.
- Keep import statements organized:
  1. External libraries (e.g., `react`, `axios`)
  2. Internal modules (e.g., `./components`, `./services`)
  3. Type imports last
- Use semicolons consistently (either always or never, as configured in ESLint).
- Prefer arrow functions for functional components and callbacks.
- Limit line length to 100-120 characters.
- Use template literals for string interpolation instead of concatenation.

## Comments

### General Guidelines

- Use comments to explain complex logic.
- Update comments when code changes.

### Java-Specific Comments

- Use Javadoc comments for methods and classes.

### Typescript-Specific Comments

- Use JSDoc-style comments for functions and interfaces:
```typescript
  /**
   * Calculates the total price including tax.
   * @param price - The base price
   * @param taxRate - The tax rate as a decimal (e.g., 0.13 for 13%)
   * @returns The total price with tax
   */
  function calculateTotal(price: number, taxRate: number): number {
    return price * (1 + taxRate);
  }
```
- Document complex types and interfaces with descriptions.
- Use `// TODO:` comments for planned improvements.
- Use `// FIXME:` comments for known issues that need attention.
- Avoid commented-out code; use version control instead.

## Build Tools

### General Guidelines
- Ensure all build scripts are stored in the project root directory.
- Use different build configurations for development, testing, and production as needed.

### Java-Specific Build Tools
- Use Gradle for dependency management and build automation.
- Maintain `build.gradle` file with dependency definitions.
- Build configuration location: `backend/build.gradle`

### TypeScript-Specific Build Tools
- Use npm for package management.
- Maintain `package.json` file.
- Build configuration location: `frontend/package.json`

## Linters

### General Guidelines
- Run linters as part of the CI pipeline to catch issues early.
- Address all linter warnings and errors before merging code.
- Configure linters to match team coding standards.
- **Linter failures must block merge requests** - the pipeline should fail if linting fails.
- Run linters locally before pushing to catch issues early.

### Java-Specific Linters
- **Checkstyle**: Enforces coding style and conventions
  - Configuration: `checkstyle.xml` in backend directory
  - Run locally: `./gradlew check` or `./gradlew checkstyleMain`
  - Integrated into CI pipeline via Gradle

### TypeScript-Specific Linters
- **ESLint**: Primary linter for TypeScript/JavaScript/React
  - Configuration: `.eslintrc.json`
  - Run locally: `npm run lint` or `npx eslint . --ext .js,.jsx,.ts,.tsx`
  - Rules enforce:
    - Consistent formatting (indentation, quotes, semicolons)
    - No unused variables
    - Proper React hooks usage
    - TypeScript type safety
  - Install ESLint with TypeScript support:
```bash
npm install --save-dev eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
```
- **Prettier**: Code formatting
  - Configuration: `.prettierrc`
  - Run locally: `npm run format` or `npm run format:check`
- Run before committing: `npm run lint` to verify no errors exist.

## Language-Specific Variations

### Java

- Use generics appropriately to ensure type safety.
- Use a logging framework (e.g., SLF4J with Logback) instead of `System.out.println`.
- Handle exceptions properly; avoid empty catch blocks.
- Follow the principle of least surprise in API design.
- Use meaningful variable and method names.

### Typescript

- Enable `strict` mode in `tsconfig.json`.
- Use TypeScript's type system fully; avoid `any` type when possible.
- Prefer `const` over `let` when variables won't be reassigned.
- Use interfaces to define object shapes.

## Static Analysis Tools

### General Guidelines
- Integrate static analysis tools into the CI pipeline.
- Address issues reported by these tools before merging.

### Java-Specific Tools
- **Checkstyle**: Enforces coding style and conventions
  - Configuration: `checkstyle.xml`
  - Run: `./gradlew check` or `./gradlew checkstyleMain`
- **JaCoCo**: Code coverage analysis
  - Run: `./gradlew test jacocoTestReport`
  - Reports generated in `backend/build/reports/jacoco/`

### TypeScript-Specific Tools
- **ESLint**: Primary static analysis tool for TypeScript/React
  - Detects potential bugs, style issues, and problematic patterns
  - Run: `npm run lint` or `npx eslint . --ext .js,.jsx,.ts,.tsx`
  - Fix auto-fixable issues: `npm run lint:fix`
- **TypeScript Compiler (`tsc`)**: Built-in type checking
  - Enable `strict` mode in `tsconfig.json` for maximum type safety
  - Run: `npx tsc --noEmit` to check types without building
- Integrate both tools into the CI pipeline to catch issues before merge.

# Addendum: Git Practices

This addendum outlines the Git practices followed by the Saffron team. These practices ensure our version control process is consistent and reliable.

## Git Practices

1. [Branching and Branch Naming](#branching-and-branch-naming)
2. [Merge Requests](#merge-requests)
3. [Pushing to Main](#pushing-to-main)
4. [CI Pipelines](#ci-pipelines)

## Branching and Branch Naming

### General Guidelines

- Create branches based on issues.
- Branch names should describe the feature or fix.
  * `main` contains production-ready code.
  * `development` is the integration branch where pushes are changed once they're ready to go live.
  * `feature/*` is used to develop completely **new** features.
  * `bugfix/*` is used to fix an issue in an existing, **broken** feature.
  * `improvement/*` is used to add onto an existing, **functional** feature.

### Naming Conventions

- Using consistent prefixes: `feature/`, `bugfix/`, and`improvement/` are acceptable.
- Create a branches with the name \<issue-number\>-issue-description (e.g., `1-login`)
  * This should link the issue and branch.
- A full branch name might look like this `feature/14-registration-form`.

## Merge Requests

### General Guidelines

- Submit merge requests with meaningful descriptions.
- Use feedback from reviewers.
- **The merge request author cannot approve their own MR.**
- At least one team member must review and approve before merging.

### Code Review Process

1. **Author** creates a merge request with:
   - Clear title describing the change
   - Description of what was changed and why
   - Link to the related issue
   - Screenshots for UI changes (if applicable)

2. **Reviewer** checks the following:
   - [ ] Code follows team coding standards
   - [ ] Variable and function names are meaningful
   - [ ] No unnecessary complexity or code duplication
   - [ ] Unit tests are included and pass
   - [ ] No linter warnings or errors
   - [ ] Code is readable and well-commented where needed

3. **Feedback** is provided via GitLab comments:
   - Use the discussion feature to leave inline comments
   - Be constructive and specific
   - Suggest improvements, not just criticisms

4. **Author** addresses all comments and pushes updates.

5. **Reviewer** approves once all issues are resolved.

6. **Merge** only after:
   - At least one approval received
   - CI pipeline passes
   - All discussions resolved

### Best Practices

- Run tests before creating a merge request.
- Resolve conflicts before merging.
- Keep merge requests small and focused on a single issue.
- Respond to review feedback promptly.

## Pushing to Main

### General Guidelines

- Protect the main branch, push to development.

### Specific Practices

- Use feature branches.

## CI Pipelines

### General Guidelines

- The CI pipeline is defined in `.gitlab-ci.yml` at the repository root.
- The pipeline runs automatically on every push to any branch.
- **All pipeline stages must pass before a merge request can be merged.**
- The pipeline should include at minimum:
  1. **Build stage**: Compile and build the application
  2. **Lint stage**: Run linters for both backend and frontend
- Use `allow_failure: false` to ensure failures block the merge.

### Best Practices

- Keep pipeline jobs focused and independent.
- Use appropriate Docker images for each job (e.g., `gradle:7.5-jdk17` for Java, `node:16` or `node:18` for TypeScript).
- Run linters in parallel when possible to speed up the pipeline.
- Review pipeline logs when jobs fail to identify and fix issues.
- Test your CI configuration locally before pushing changes.

### Example Pipeline Structure
```yaml
stages:
  - build
  - lint

build-backend:
  stage: build
  image: gradle:7.5-jdk17
  script:
    - cd backend
    - gradle clean build -x test -x check
  rules:
    - when: always
  allow_failure: false

lint-backend:
  stage: lint
  image: gradle:7.5-jdk17
  script:
    - cd backend
    - gradle check
  rules:
    - when: always
  allow_failure: false

lint-frontend:
  stage: lint
  image: node:16
  script:
    - cd frontend
    - npm install
    - npx eslint . --ext .js,.jsx,.ts,.tsx
  rules:
    - when: always
  allow_failure: false
```

### Blocking Merges on Pipeline Failure

To ensure merge requests cannot be merged when the pipeline fails:
1. Go to **Settings > Merge Requests** in your GitLab project
2. Enable **"Pipelines must succeed"** under Merge checks
3. This prevents merging any MR where the CI pipeline has failed

## Unit Testing

### General Guidelines
- Write unit tests for all new features and bug fixes.
- Tests should be independent and not rely on other tests.
- Use descriptive test names that explain what is being tested.
- Follow the Arrange-Act-Assert (AAA) pattern.
- Aim for meaningful coverage of critical code paths.

### Java-Specific Testing
- **Framework**: JUnit 5
- **Mocking**: Mockito for creating test doubles
- **Coverage**: JaCoCo for code coverage reporting
- Run tests: `./gradlew test`
- Run tests with coverage: `./gradlew test jacocoTestReport`
- Test files location: `src/test/java/`
- Naming convention: `ClassNameTest.java`

### TypeScript-Specific Testing
- **Framework**: Jest (bundled with React Scripts)
- **Mocking**: Jest built-in mocks
- Run tests: `npm test`
- Test files location: Same directory as source files or `__tests__/` folder
- Naming convention: `ComponentName.test.tsx` or `functionName.test.ts`

### Test Doubles
Use test doubles to isolate units under test:
- **Mocks**: Verify interactions (e.g., check if a method was called)
- **Stubs**: Return predefined data (e.g., fake API responses)
- **Spies**: Record interactions without replacing behavior
- **Dummies**: Placeholder objects for unused parameters