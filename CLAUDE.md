# CLAUDE.md - AI Assistant Guide for sprout-web

**Last Updated:** 2025-11-25
**Repository:** sprout-web
**Purpose:** Comprehensive guide for AI assistants working with this codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Setup](#development-setup)
4. [Coding Conventions](#coding-conventions)
5. [Development Workflow](#development-workflow)
6. [Git Workflow](#git-workflow)
7. [Testing Guidelines](#testing-guidelines)
8. [AI Assistant Guidelines](#ai-assistant-guidelines)
9. [Common Tasks](#common-tasks)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### About
sprout-web is a web application project currently in its initial stages.

### Tech Stack
To be determined as project develops. Expected stack:
- **Frontend:** TBD (React, Vue, or similar)
- **Backend:** TBD (Node.js, Python, or similar)
- **Database:** TBD
- **Build Tools:** TBD

### Project Goals
- [To be defined as project develops]

---

## Repository Structure

```
sprout-web/
├── README.md           # Project documentation
├── CLAUDE.md           # This file - AI assistant guide
└── [Future directories will be documented here]
```

### Expected Structure (as project grows)
```
sprout-web/
├── src/                # Source code
│   ├── components/     # Reusable components
│   ├── pages/          # Page components
│   ├── utils/          # Utility functions
│   ├── services/       # API and external services
│   ├── hooks/          # Custom hooks (if React)
│   ├── styles/         # Stylesheets
│   └── types/          # TypeScript types/interfaces
├── tests/              # Test files
├── public/             # Static assets
├── config/             # Configuration files
├── docs/               # Additional documentation
├── package.json        # Dependencies and scripts
├── tsconfig.json       # TypeScript configuration
├── .gitignore          # Git ignore rules
├── README.md           # Project overview
└── CLAUDE.md           # This file
```

---

## Development Setup

### Prerequisites
- [To be added based on tech stack]
- Git
- Code editor (VS Code recommended)

### Initial Setup
```bash
# Clone the repository
git clone <repository-url>
cd sprout-web

# [Additional setup steps will be added as project develops]
# Example: npm install, python -m venv, etc.
```

### Environment Variables
[To be documented when environment configuration is added]

---

## Coding Conventions

### General Principles
1. **Clarity over Cleverness:** Write code that is easy to understand
2. **Consistency:** Follow established patterns in the codebase
3. **Simplicity:** Avoid over-engineering; implement what's needed
4. **Documentation:** Comment complex logic, not obvious code
5. **DRY Principle:** Don't Repeat Yourself, but avoid premature abstraction

### Naming Conventions
[To be established based on tech stack]

**General Guidelines:**
- Use descriptive names that convey purpose
- Avoid abbreviations unless widely understood
- Be consistent with existing codebase patterns

### File Organization
- Group related functionality together
- Keep files focused on a single responsibility
- Use clear, descriptive file names

### Code Style
[To be defined based on tech stack and linter configuration]

---

## Development Workflow

### Branch Strategy
- **Main Branch:** `main` or `master` - production-ready code
- **Feature Branches:** `feature/<feature-name>` - new features
- **Bug Fix Branches:** `fix/<bug-description>` - bug fixes
- **Claude Branches:** `claude/<session-id>` - AI assistant work

### Making Changes
1. Create a new branch from main
2. Make your changes
3. Test thoroughly
4. Commit with clear messages
5. Push to remote
6. Create pull request (if applicable)

---

## Git Workflow

### Commit Message Format
```
<type>: <subject>

<body (optional)>
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting, etc.)
- `refactor:` Code refactoring
- `test:` Adding or updating tests
- `chore:` Maintenance tasks

**Examples:**
```
feat: add user authentication flow

fix: resolve navigation bug on mobile devices

docs: update API documentation
```

### Best Practices
- Commit early and often
- Write clear, descriptive commit messages
- Keep commits focused on a single change
- Don't commit sensitive data (API keys, passwords, etc.)
- Review changes before committing

---

## Testing Guidelines

### Test Strategy
[To be defined as testing framework is established]

### Running Tests
```bash
# [Commands will be added when testing is set up]
# Example: npm test, pytest, etc.
```

### Writing Tests
- Write tests for new features
- Update tests when modifying existing features
- Aim for meaningful test coverage, not just high percentages
- Test edge cases and error conditions

---

## AI Assistant Guidelines

### Understanding the Codebase
1. **Always Read Before Modifying:** Never propose changes to code you haven't read
2. **Explore Thoroughly:** Use grep, glob, and file reading tools to understand context
3. **Follow Existing Patterns:** Maintain consistency with established code patterns
4. **Ask When Uncertain:** If requirements are unclear, ask for clarification

### Making Changes
1. **Minimal Changes:** Only make changes directly requested or clearly necessary
2. **Avoid Over-Engineering:** Don't add features beyond the immediate requirement
3. **No Speculative Improvements:** Don't refactor, optimize, or add documentation to unchanged code
4. **Security First:** Watch for vulnerabilities (XSS, SQL injection, command injection, etc.)
5. **Test After Changes:** Verify changes work as expected

### Code Modifications
- **Don't add unnecessary error handling** for scenarios that can't happen
- **Don't create abstractions** for single-use cases
- **Don't add comments** to code you didn't modify (unless specifically requested)
- **Don't include backwards-compatibility hacks** - if something is unused, delete it
- **Trust the framework** - don't add validation for internal operations

### Communication
- Be concise and clear
- Focus on technical accuracy
- Provide file paths and line numbers when referencing code
- Use format: `file_path:line_number`

### Using Tools
- **File Operations:** Use Read, Edit, Write tools (not bash cat/sed/echo)
- **Searching:** Use Grep and Glob tools (not bash grep/find)
- **Parallel Operations:** Execute independent operations simultaneously
- **Task Management:** Use TodoWrite for complex multi-step tasks

---

## Common Tasks

### Starting a New Feature
```bash
# Create feature branch
git checkout -b feature/feature-name

# [Make changes]

# Commit changes
git add .
git commit -m "feat: add feature description"

# Push to remote
git push -u origin feature/feature-name
```

### Running the Application
```bash
# [Commands will be added based on tech stack]
# Example: npm start, python manage.py runserver, etc.
```

### Building for Production
```bash
# [Commands will be added based on build process]
# Example: npm run build, etc.
```

---

## Troubleshooting

### Common Issues
[To be populated as common issues are identified]

### Getting Help
- Check existing documentation in `/docs` (when available)
- Review similar code patterns in the codebase
- Check issue tracker for known problems
- Consult framework/library documentation

### Debug Mode
[To be documented when debug configurations are established]

---

## Project-Specific Notes

### Current State
- Repository is in initial setup phase
- Core architecture and tech stack to be determined
- This document will be updated as project evolves

### Next Steps
1. Define tech stack and dependencies
2. Set up project structure
3. Configure build tools and development environment
4. Establish testing framework
5. Create initial components/modules
6. Update this document with specific conventions

---

## Maintenance Notes for AI Assistants

### Keeping This Document Current
- Update this file when major architectural changes occur
- Document new conventions as they're established
- Add common patterns and examples as they emerge
- Remove outdated information promptly
- Keep the structure organized and scannable

### When to Update
- New dependencies or tools added
- Project structure changes
- New coding conventions established
- Testing framework changes
- Build process modifications
- Common issues identified and resolved

---

## Additional Resources

### Documentation
- [README.md](./README.md) - Project overview
- [Additional docs to be added as created]

### External Links
- [Links to relevant documentation, style guides, etc. to be added]

---

**Note for AI Assistants:** This is a living document. Always check the last updated date and verify information against the current codebase state. When in doubt, explore the actual code rather than relying solely on this documentation.
