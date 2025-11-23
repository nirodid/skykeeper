# CLAUDE.md - AI Assistant Guide for Skykeeper

This document provides comprehensive guidance for AI assistants working on the Skykeeper project. It outlines the codebase structure, development workflows, conventions, and best practices.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Git Conventions](#git-conventions)
5. [Code Conventions](#code-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Documentation Standards](#documentation-standards)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)

## Project Overview

**Repository:** nirodid/skykeeper

**Status:** New repository - initial setup phase

**Purpose:** [To be updated as project develops]

### Key Technologies

[To be updated as dependencies are added]

- Language: [TBD]
- Framework: [TBD]
- Testing: [TBD]
- Build Tools: [TBD]

## Codebase Structure

As this is a new repository, the structure will evolve. Follow these organizational principles:

```
skykeeper/
├── src/                    # Source code
│   ├── components/         # Reusable components
│   ├── services/          # Business logic and services
│   ├── utils/             # Utility functions
│   └── types/             # Type definitions
├── tests/                 # Test files
├── docs/                  # Documentation
├── scripts/               # Build and deployment scripts
├── .github/               # GitHub workflows and templates
└── config/                # Configuration files
```

### Important Files

- `CLAUDE.md` - This file, guide for AI assistants
- `README.md` - Project documentation for users
- [Additional files to be documented as they're created]

## Development Workflow

### Branch Strategy

**Main Branch:** [To be determined - typically `main` or `master`]

**Feature Branches:** Use the pattern `claude/claude-md-{session-id}` for AI-assisted development

**Branch Naming Conventions:**
- Feature: `feature/description`
- Bugfix: `fix/description`
- Hotfix: `hotfix/description`
- AI Development: `claude/claude-md-{session-id}`

### Making Changes

1. **Before Making Changes:**
   - Read existing code to understand context
   - Check for related files and dependencies
   - Review recent commits for coding patterns

2. **During Development:**
   - Make focused, incremental changes
   - Follow existing code style and conventions
   - Write clear, descriptive commit messages
   - Add tests for new functionality
   - Update documentation as needed

3. **Before Committing:**
   - Review all changes
   - Ensure tests pass
   - Check for security vulnerabilities
   - Verify no sensitive data is committed

## Git Conventions

### Commit Messages

Follow the conventional commits specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add user authentication service

Implement JWT-based authentication with refresh tokens.
Includes login, logout, and token refresh endpoints.

Closes #123
```

```
fix(api): handle null response in user service

Prevent null pointer exception when API returns empty response.
```

### Push Protocol

- Always use: `git push -u origin <branch-name>`
- Branch names must start with `claude/` and end with matching session ID
- Retry on network errors: up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- Never force push to main/master branches

### Pull Request Guidelines

1. **Before Creating PR:**
   - Ensure all tests pass
   - Update documentation
   - Rebase on latest main if needed
   - Review your own changes

2. **PR Description Should Include:**
   - Summary of changes (2-3 bullet points)
   - Why the changes were made
   - Testing checklist
   - Any breaking changes
   - Related issues/tickets

3. **PR Title Format:**
   ```
   <type>: <brief description>
   ```

## Code Conventions

### General Principles

1. **Simplicity Over Cleverness**
   - Write clear, readable code
   - Avoid premature optimization
   - Don't over-engineer solutions

2. **Security First**
   - Never commit secrets or credentials
   - Validate user input
   - Prevent OWASP top 10 vulnerabilities:
     - Injection (SQL, Command, XSS)
     - Broken Authentication
     - Sensitive Data Exposure
     - XML External Entities (XXE)
     - Broken Access Control
     - Security Misconfiguration
     - Cross-Site Scripting (XSS)
     - Insecure Deserialization
     - Using Components with Known Vulnerabilities
     - Insufficient Logging & Monitoring

3. **Error Handling**
   - Validate at system boundaries (user input, external APIs)
   - Trust internal code and framework guarantees
   - Provide meaningful error messages
   - Don't handle errors that can't happen

4. **Code Organization**
   - One responsibility per function/module
   - Keep functions small and focused
   - Group related functionality
   - Use descriptive names

### Naming Conventions

[To be updated based on chosen language/framework]

**General Rules:**
- Use descriptive, meaningful names
- Avoid abbreviations unless widely understood
- Be consistent across the codebase

### Comments and Documentation

- **DO comment:**
  - Complex algorithms or business logic
  - Non-obvious decisions or trade-offs
  - Public APIs and interfaces
  - Workarounds for external issues

- **DON'T comment:**
  - Self-evident code
  - Every function unless it's a public API
  - What the code does (code should be self-documenting)

### File Organization

- Keep files focused and cohesive
- Limit file size (aim for < 500 lines)
- Group related files in directories
- Use index files for clean exports

## Testing Guidelines

### Test Strategy

[To be updated as testing framework is chosen]

**Test Levels:**
- Unit Tests: Test individual functions/components
- Integration Tests: Test component interactions
- End-to-End Tests: Test complete user workflows

### Writing Tests

1. **Test Structure:**
   - Arrange: Set up test data and conditions
   - Act: Execute the code being tested
   - Assert: Verify the results

2. **Test Names:**
   - Should describe what is being tested
   - Should include expected behavior
   - Example: `should return 404 when user not found`

3. **Best Practices:**
   - Each test should be independent
   - Tests should be deterministic
   - Mock external dependencies
   - Keep tests simple and focused

### Running Tests

[To be updated with specific commands]

```bash
# Run all tests
[TBD]

# Run specific test file
[TBD]

# Run tests in watch mode
[TBD]
```

## Documentation Standards

### Code Documentation

- Document public APIs
- Include usage examples
- Describe parameters and return values
- Note any side effects or preconditions

### Project Documentation

- Keep README.md updated
- Document setup and installation
- Provide contribution guidelines
- Include troubleshooting section

### Architecture Documentation

- Document major architectural decisions
- Create diagrams for complex flows
- Maintain API documentation
- Document deployment process

## Common Tasks

### Starting Development

```bash
# Clone the repository
git clone <repository-url>
cd skykeeper

# Create a new branch
git checkout -b feature/your-feature-name

# Install dependencies
[TBD based on project setup]

# Start development server
[TBD based on project setup]
```

### Adding a New Feature

1. Create a feature branch
2. Implement the feature with tests
3. Update documentation
4. Commit changes with clear message
5. Push branch and create PR
6. Address review feedback
7. Merge when approved

### Fixing a Bug

1. Reproduce the bug
2. Write a failing test that demonstrates the bug
3. Fix the bug
4. Verify the test passes
5. Commit and create PR

### Refactoring Code

1. Ensure comprehensive test coverage
2. Make incremental changes
3. Run tests after each change
4. Don't mix refactoring with feature work
5. Document why refactoring was needed

## Troubleshooting

### Common Issues

[To be populated as common issues arise]

### Build Errors

[To be populated based on build system]

### Test Failures

[To be populated based on testing framework]

### Git Issues

**Push fails with 403:**
- Verify branch name starts with `claude/` and ends with session ID
- Check remote URL is correct
- Verify credentials are configured

**Merge conflicts:**
- Fetch latest changes from main
- Rebase your branch on main
- Resolve conflicts manually
- Test thoroughly after resolution

## AI Assistant Guidelines

### Before Making Changes

1. **Always read files before editing**
   - Never propose changes to unread code
   - Understand existing patterns and conventions
   - Check for related code that might be affected

2. **Plan complex changes**
   - Break down into smaller tasks
   - Use TodoWrite tool to track progress
   - Communicate plan before executing

3. **Understand the request**
   - Clarify ambiguous requirements
   - Ask about architectural preferences
   - Confirm assumptions

### While Making Changes

1. **Focus on the request**
   - Don't add unrequested features
   - Avoid unnecessary refactoring
   - Keep changes minimal and targeted

2. **Maintain quality**
   - Follow existing code style
   - Add appropriate error handling
   - Include tests for new functionality
   - Update documentation

3. **Security awareness**
   - Check for injection vulnerabilities
   - Validate user input
   - Don't commit secrets
   - Follow security best practices

### After Making Changes

1. **Review your work**
   - Read the diff of all changes
   - Verify tests pass
   - Check documentation is updated
   - Ensure no unintended changes

2. **Communicate clearly**
   - Summarize what was changed and why
   - Highlight any important decisions
   - Note any follow-up work needed
   - Provide file references with line numbers

3. **Use Git properly**
   - Write descriptive commit messages
   - Push to correct branch
   - Create informative PR descriptions
   - Don't force push without confirmation

### Tool Usage Best Practices

- **Read tool**: Prefer for reading files over bash cat
- **Edit tool**: Use for surgical changes to existing files
- **Write tool**: Only for new files or complete rewrites
- **Grep tool**: For searching code content
- **Glob tool**: For finding files by pattern
- **Task tool**: For complex multi-step operations
- **Bash tool**: For git operations and system commands

### Common Pitfalls to Avoid

❌ **Don't:**
- Make changes without reading existing code
- Add features that weren't requested
- Create files unnecessarily
- Use placeholders in tool calls
- Commit without clear messages
- Skip tests
- Ignore security concerns
- Over-engineer solutions

✅ **Do:**
- Read before editing
- Make focused changes
- Follow existing patterns
- Write clear commits
- Add tests
- Update documentation
- Keep it simple
- Ask when uncertain

## Project Evolution

This document should be updated as the project grows:

- **When adding new dependencies:** Update Key Technologies
- **When establishing patterns:** Document in Code Conventions
- **When adding tools:** Update Common Tasks
- **When encountering issues:** Add to Troubleshooting
- **When making architectural decisions:** Document rationale

## Contact and Support

- **Repository Owner:** nirodid
- **Issues:** Use GitHub issues for bug reports and feature requests
- **Questions:** [To be updated with communication channels]

---

**Last Updated:** 2025-11-23

**Document Version:** 1.0.0 (Initial creation)

**Status:** Living document - update as project evolves
