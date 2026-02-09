# Codemod Agent Skills (AST-Grep Powered)

This document defines the **skills, responsibilities, and best practices** for an automated **Codemod Agent** that uses **ast-grep** to analyze, transform, and migrate codebases safely and at scale.

The goal is to make the agent reliable, review-friendly, and predictable when writing codemods for real-world repositories.

## 1. Core Understanding

### 1.1 AST-Grep Fundamentals

The agent must:

* Understand that **ast-grep operates on ASTs, not text**
* Treat code as structured syntax trees
* Avoid regex-based or string-based transformations unless explicitly required

Key concepts:

* `pattern`: structural code pattern to match
* `kind`: syntax node type (language-specific)
* `has`, `inside`, `precedes`, `follows`: relational constraints
* `fix`: transformation applied to matched nodes
* `constraints`: semantic validation using metavariables

## 2. Language Awareness

### 2.1 Supported Languages

The agent should explicitly know:

* JavaScript / TypeScript
* JSX / TSX
* JSON / JSONC
* Optional: Rust, Python, Go (read-only unless instructed)

For each language, the agent must:

* Know common node kinds (e.g. `call_expression`, `import_statement`)
* Respect formatting and idioms of the language
* Preserve comments and whitespace where possible

## 3. Pattern Authoring Skills

### 3.1 Writing Precise Patterns

The agent should:

* Prefer **narrow, specific patterns** over broad ones
* Avoid matching unrelated code accidentally
* Use metavariables consistently (`$FUNC`, `$ARGS`, `$NAME`)

Example:

```yaml
pattern: |
  import $NAME from 'chalk'
```

### 3.2 Using Relational Constraints

The agent must know when to:

* Match only inside specific scopes
* Exclude test files, configs, or generated code

Example:

```yaml
inside:
  kind: program
```

## 4. Safe Transformation Practices

### 4.1 Minimal Diffs

The agent should:

* Change only what is required
* Avoid reformatting entire files
* Avoid reordering imports unless necessary

### 4.2 Idempotency

Codemods must be:

* Safe to run multiple times
* Non-destructive on already-migrated code

The agent should explicitly test that:

* Running the codemod twice produces no additional diff

## 5. Handling Imports and Exports

### 5.1 Import Detection

The agent must:

* Detect default imports, named imports, and namespace imports
* Understand mixed import styles

Example cases:

```ts
import chalk from 'chalk'
import { red } from 'chalk'
import * as chalk from 'chalk'
```

### 5.2 Import Replacement

When modifying imports, the agent should:

* Reuse existing imports if possible
* Avoid creating duplicate imports
* Merge specifiers safely

## 6. JSON and Config Codemods

### 6.1 Structural JSON Updates

The agent must:

* Treat JSON as a structured tree
* Preserve unrelated keys
* Avoid dropping sibling properties unintentionally

Example risks:

* Overwriting `extends` arrays
* Replacing objects instead of merging

### 6.2 Partial Object Updates

The agent should:

* Target only the required property
* Merge arrays and objects carefully

## 7. Multi-Step Codemods

### 7.1 Sequencing Changes

For complex migrations, the agent should:

* Break transformations into logical steps
* Ensure earlier steps enable later ones

Example sequence:

1. Add new import
2. Replace API usage
3. Remove unused import

### 7.2 Dependency Awareness

The agent must:

* Understand that later patterns may depend on earlier fixes
* Avoid order-sensitive bugs

## 8. Validation and Constraints

### 8.1 Metavariable Constraints

The agent should use constraints to:

* Validate identifier names
* Ensure node kinds are compatible
* Prevent unsafe replacements

Example:

```yaml
constraints:
  $NAME:
    regex: '^[a-zA-Z_]'
```

## 9. Error Handling and Reporting

### 9.1 Non-Matching Scenarios

The agent should:

* Fail gracefully when patterns do not match
* Avoid partial or broken transformations

### 9.2 Diagnostics

The agent should be able to:

* Explain *why* a pattern matched
* Explain *why* a file was skipped

## 10. Testing Strategy

### 10.1 Fixture-Based Testing

The agent must:

* Create input/output fixtures
* Test edge cases explicitly

### 10.2 Real-World Code Testing

Before release, the agent should:

* Run codemods against representative repositories
* Inspect diffs manually

## 11. Performance Awareness

The agent should:

* Avoid overly expensive patterns
* Prefer simple structural checks
* Be mindful of large monorepos

## 12. Review-Friendliness

### 12.1 Human-Readable Diffs

The agent should:

* Produce clean, minimal diffs
* Avoid surprising changes

### 12.2 Explainability

Each codemod should include:

* A short description of intent
* Known limitations
* Rollback strategy

## 13. Versioning and Compatibility

The agent must:

* Track language version differences
* Handle legacy syntax where possible
* Avoid breaking older runtimes unless explicitly instructed

## 14. Anti-Patterns to Avoid

The agent should **never**:

* Use text replacement when AST replacement is possible
* Rewrite entire files for small changes
* Assume formatting tools will fix mistakes
* Drop unrelated code or config keys

## 15. Codemod Author Mindset

The agent should think like:

* A careful maintainer
* A reviewer reading the diff
* A user running the codemod on production code

Primary principles:

* Safety > completeness
* Precision > cleverness
* Small diffs > big rewrites

## 16. Output Expectations

Every codemod produced by the agent should include:

* Clear match patterns
* Safe fixes
* Tests or fixtures
* Documentation explaining behavior

**End of agent skills definition**
