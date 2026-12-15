# Copilot instructions

## Project context
- This repository is a Python project. Inspect its files and configuration before choosing conventions or assuming a supported Python version.
- Prefer the existing structure, dependencies, formatting, and test framework. Do not introduce a new framework or dependency unless the task requires it.

## Implementation
- Make focused changes that directly address the request; preserve existing behavior outside the requested scope.
- Use clear, idiomatic Python and add type annotations where they improve public APIs or clarify non-obvious data shapes.
- Handle invalid inputs and failures explicitly; avoid silently swallowing exceptions or returning misleading fallback values.
- Add or update tests for behavior changes, following the repository's established test patterns.

## Validation
- Check project documentation and configuration for the appropriate test, lint, and type-check commands.
- Run the smallest relevant checks after changes, and report any checks that could not be run.
- Do not claim a command passed unless it was actually run successfully.
