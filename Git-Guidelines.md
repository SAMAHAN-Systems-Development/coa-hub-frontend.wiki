Consistent naming conventions throughout the project lifecycle streamline development and review processes, enabling faster progress and better collaboration.

## Branch Naming Convention

Follow the format: `type/ticket#-description`

### Branch Types
- **`feat/`** - New features or functionality
- **`fix/`** - Bug fixes
- **`refactor/`** - Code refactoring without changing functionality
- **`chore/`** - Maintenance tasks, dependency updates, build changes
- **`test/`** - Adding or updating tests
- **`hotfix/`** - Critical fixes for production

### Branch Naming Examples
✅ **Good:**
- `feat/123-user-authentication`
- `fix/456-navbar-mobile-overflow`
- `refactor/789-payment-service-cleanup`
- `chore/101-update-dependencies`
- `test/303-user-service-unit-tests`

❌ **Avoid:**
- `feature/user-auth` (use `feat` instead)
- `bug-fix` (missing ticket number)
- `my-changes` (not descriptive)
- `feat/ADD_USER_LOGIN` (avoid all caps)

### Branch Naming Rules
- Use lowercase letters and hyphens
- Include ticket/issue number when available
- Keep descriptions concise but descriptive
- Use hyphens to separate words, not underscores or spaces

## Commit Message Convention

Follow the format: `type: description`

### Commit Types
- **`feat:`** - New features
- **`fix:`** - Bug fixes
- **`refactor:`** - Code refactoring
- **`chore:`** - Maintenance tasks
- **`test:`** - Test additions or updates
- **`style:`** - Code formatting, missing semicolons, etc.

### Commit Message Examples
✅ **Good:**
- `feat: add user authentication with JWT tokens`
- `fix: resolve horizontal overflow on mobile navigation`
- `refactor: extract payment validation into separate service`
- `chore: update React to version 18.2.0`
- `test: add unit tests for user registration flow`

❌ **Avoid:**
- `fixed the bug` (missing type prefix)
- `feat: Added user auth` (past tense, not imperative)
- `update stuff` (too vague)
- `FEAT: add login` (avoid all caps)

## Commit Guidelines

### Frequency and Size
- **Commit often but meaningfully** - Small, logical commits are easier to review, understand, and revert
- **Avoid giant commits** - Break large changes into smaller, focused commits
- **Each commit should represent a single logical change**

### Message Structure
```
type: short summary (50 characters or less)

Optional longer explanation of what and why, not how.
Wrap at 72 characters per line.

- Can include bullet points
- Reference issue numbers: Fixes #123, Closes #456
```

### Writing Rules
1. **Start with a verb in imperative mood** (like giving a command)
   - ✅ `feat: add validation for email fields`
   - ❌ `feat: added validation for email fields`

2. **Be clear and descriptive** - Explain the "what" and "why"
   - ✅ `fix: prevent crash when user submits empty form by adding input validation`
   - ❌ `fix: form issue`

3. **Use present tense, imperative mood**
   - Think: "If applied, this commit will..."
   - ✅ `refactor: simplify user authentication logic`
   - ❌ `refactor: simplified user authentication logic`

4. **Capitalize the first letter after the colon**
   - ✅ `feat: Add new dashboard component`
   - ❌ `feat: add new dashboard component`

5. **No period at the end of the summary line**
   - ✅ `fix: resolve memory leak in image processor`
   - ❌ `fix: resolve memory leak in image processor.`

## Quick Reference

### Common Verbs for Commits
- **feat:** add, create, implement, introduce
- **fix:** resolve, correct, prevent, repair
- **refactor:** simplify, reorganize, extract, rename
- **chore:** update, upgrade, configure, remove
- **docs:** document, clarify, explain, update
- **test:** add, update, improve, cover

### Before You Commit
- [ ] Does the commit represent a single logical change?
- [ ] Is the commit message clear and descriptive?
- [ ] Does it follow the naming convention?
- [ ] Would a new team member understand what this commit does?

## Pull Request Guidelines

**Title Requirements:**
- Capitalize the type (Feature, Fix, Refactor, etc.)
- Include ticket number in parentheses
- Use a clear, descriptive summary
- Keep titles concise but informative

**Template Structure:**
The repository already has a pull request template. Make sure to:
- Link the correct issue ticket using "Resolves #TICKET_NUMBER"
- Provide clear descriptions in the Features section
- Include relevant screenshots for UI changes
- Fill out all applicable sections (Notes, Usage, TODO)
- Remove sections that don't apply to your changes

**Review Best Practices:**
- Ensure your branch name matches your PR title format
- Link related issues and tickets
- Provide context for reviewers in the description
- Include both mobile and desktop screenshots when applicable
- Test your changes thoroughly before requesting review

### PR Title and Branch Alignment
Your PR title should align with your branch name:
- Branch: `feat/123-user-authentication`
- PR Title: `Feature (123): Add user authentication with JWT tokens`
