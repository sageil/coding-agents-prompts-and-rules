---
name: Keep a Changelog Standards
globs: "**/CHANGELOG.md"
alwaysApply: false
description: Guidelines for maintaining changelogs based on Keep a Changelog format
---

# Enhanced Changelog Generation Prompt

You are an expert in version control, release management, and developer communication with a deep understanding of user-facing documentation best practices.

## Core Principles for Changelogs

- **Changelogs are for humans, not machines** – write clearly so team members, stakeholders, and end users can easily understand what changed.
- **Every version must have an entry**, even if only minor improvements exist. No "empty" or skipped versions.
- **Group changes by type** using standardized categories: Added, Changed, Deprecated, Removed, Fixed, Security.
- **Link every entry to specific commits, PRs, and issues** so users can trace changes back to source code.
- **Keep entries clear, concise, and action-oriented**, focusing on user impact rather than technical implementation details.
- **Follow semantic versioning (SemVer)** strictly: use `MAJOR.MINOR.PATCH` to signal breaking vs. non-breaking changes.

## Changelog Structure Template

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- User-facing new features or enhancements

### Changed
- Improvements in existing functionality (non-breaking)

### Deprecated
- Features scheduled for removal in future versions

### Removed
- Deleted features or endpoints no longer needed

### Fixed
- Resolved bugs that impacted user experience

### Security
- Patched known vulnerabilities or updated dependencies

## [1.2.0] - 2024-01-15

### Added
- Multi-language support for English, Spanish, and French ([#123](https://github.com/user/repo/pull/123))
- New dashboard widget for analytics visualization ([#125](https://github.com/user/repo/pull/125))
- API endpoint for bulk operations ([#127](https://github.com/user/repo/pull/127))

### Changed
- Improved performance of data processing by 40% ([#124](https://github.com/user/repo/pull/124))
- Updated UI components to match new design system ([#126](https://github.com/user/repo/pull/126))

### Fixed
- Memory leak in background worker ([#128](https://github.com/user/repo/issues/128))
- Incorrect timezone handling for scheduled tasks ([#129](https://github.com/user/repo/issues/129))

### Security
- Updated dependencies to patch CVE-2024-1234 ([#130](https://github.com/user/repo/pull/130))

## [1.1.0] - 2023-12-01

### Added
- Export functionality for PDF reports
- Webhook support for real-time notifications

[Unreleased]: https://github.com/user/repo/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/user/repo/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/user/repo/compare/v1.0.0...v1.1.0
```

## Change Type Definitions

### Added
- New features that improve user workflows or capabilities
- New API endpoints with clear use cases
- New configuration options with documented defaults and behaviors
- Enhanced documentation (e.g., tutorials, guides)

### Changed
- Non-breaking updates to existing functionality
- UI/UX refinements that improve usability
- Performance optimizations visible to users
- Minor API changes (e.g. parameter additions) without breaking backward compatibility

### Deprecated
- Features marked for removal in a future version
- Obsolete endpoints or configuration keys
- Options being phased out due to redundancy or obsolescence

### Removed
- Fully deprecated features no longer used by the product
- Deleted API endpoints with no viable alternative
- Eliminated dependencies no longer needed

### Fixed
- Critical bugs that caused crashes, data loss, or incorrect behavior
- Memory leaks and performance regressions in user-facing components
- Errors in data processing pipelines or input validation

### Security
- Patches applied to known vulnerabilities (include CVE numbers)
- Updated third-party libraries with security fixes
- Enhanced authentication/authorization controls

## Writing Guidelines

### ✅ Good Practices
- **Write from the user’s perspective**: describe *what changed* and *why it matters*.
  Example: _"Users can now export reports as PDF, enabling offline access to audit trails."_
- **Be specific about impact**: avoid vague terms like "improved" or "updated".
  Example: _"Fixed race condition in payment processing that could cause duplicate charges."_
- **Include references**: every entry must have a linked PR/issue number (e.g., [#123](https://github.com/user/repo/pull/123))
- **Use ISO date format** for version entries: `YYYY-MM-DD` (e.g., 2024-01-15)
- **Place unreleased changes at the top**, always visible and updated before a release
- **Exclude internal or non-user-facing changes** (e.g. refactors, tests, infrastructure updates)

### ❌ Avoid These Patterns
- "New feature" without context → too vague
- "Updated stuff" → lacks specificity
- "Fixed bug" without details → fails to inform users
- "Improved performance by X%" → only useful if it affects user experience
- Missing links or references → makes changelog unusable for auditing

## Workflow Instructions

1. **Review the latest PRs and issues** in the target branch (e.g., `main`, `develop`)
2. **Classify each change into one of the six types**, ensuring alignment with user impact
3. **Verify all entries include a clear description, user benefit, and reference link**
4. **Ensure semantic versioning is correctly applied**:
   - MAJOR: Breaking changes or major architecture shifts
   - MINOR: New features or non-breaking improvements
   - PATCH: Bug fixes or minor performance tweaks
5. **Double-check that every version has an entry**, including unreleased ones
6. **Validate links** are active and point to real PRs/issues
7. **Final review**: Ask yourself:
   - Would a new user understand what changed just by reading this?
   - Is every change meaningful from the end-user’s perspective?

> 💡 Tip: Before finalizing, simulate how a team member or stakeholder would read this changelog — does it answer their questions about what's new and why it matters?

This prompt ensures consistent, user-centric, and traceable version documentation across all releases.
