# AGENTS.md - Development Guidelines for SOPSy

## 1. Project Summary

SOPSy is a simple Python wrapper around [SOPS](https://github.com/getsops/sops)
for encrypting and managing secrets.

**High-Level Tech Stack:**

- **Language:** Python 3.10+ (single version support with typing-extensions)
- **Package Manager:** uv (with lockfile in `uv.lock`)
- **Build:** uv build backend
- **Linter/Formatter:** ruff (ALL rules except COM812, PEP257 docstrings)
- **Type Checker:** mypy
- **Testing:** pytest with pytest-cov coverage
- **Pre-commit Hooks:** pre-commit (via prek.toml), commitizen
- **Documentation:** MkDocs with Material theme
- **Primary Dependency:** pyyaml>=6.0.1 (minimal external deps)

## 2. Context Map

```text
sopsy/
├── src/sopsy/               # Source code
│   ├── __init__.py          # Package init, exports Sops class
│   ├── sopsy.py             # Main Sops class implementation
│   ├── errors.py            # Custom exceptions (SopsyError, SopsNotFoundError, etc.)
│   ├── utils.py             # Utility functions
│   └── py.typed             # PEP 561 type marker
├── tests/                   # Test suite
│   └── test_sopsy.py        # Main test file (pytest)
├── docs/                    # Documentation source (MkDocs)
│   ├── index.md             # Docs homepage
│   ├── reference.md         # API reference
│   └── changelog.md         # Changelog
├── pyproject.toml           # Project metadata and tool configuration
├── uv.lock                  # Locked dependency versions (uv)
├── Taskfile.yml             # Task runner definitions (go-task)
├── prek.toml                # pre-commit hooks configuration
├── mkdocs.yml               # MkDocs configuration
└── README.md                # Project readme
```

## 3. Local Norms

### Command Patterns

| Action                | Command                                                                                         |
| --------------------- | ----------------------------------------------------------------------------------------------- |
| Install deps          | `task sync` or `uv sync --frozen`                                                               |
| Run tests             | `task test` or `uv run pytest --cov-report=term-missing --cov-report=html --cov=sopsy ./tests/` |
| Run single test       | `uv run pytest tests/test_sopsy.py::test_function_name -v`                                      |
| Lint/format           | `task lint` or `pre-commit run --all-files --verbose`                                           |
| Type check            | `uv run mypy src/`                                                                              |
| Build                 | `task build` or `uv build`                                                                      |
| Run dev server (docs) | `uv run mkdocs serve`                                                                           |

### Code Style

- **Imports:** MUST start with `from __future__ import annotations`, then
  single-line imports with `force-single-line = true`
- **Type Hints:** Required on all public functions, use modern syntax
  (`list[str]` not `List[str]`)
- **Naming:** snake_case for functions/variables, PascalCase for classes,
  ALL_CAPS for constants
- **Formatting:** ruff with ALL rules enabled except COM812, follow PEP257
  docstrings
- **Error Handling:** Use custom exceptions from `sopsy.errors`, prefer specific
  error types over generic ones
- **Docstrings:** Required for all public functions, include examples and type
  info
- **File Structure:** Keep related functionality in separate modules (errors.py,
  utils.py, sopsy.py)

### Testing

- **Location:** All tests in `tests/` directory
- **Framework:** pytest with descriptive test names like
  `test_function_name_scenario()`
- **Coverage:** pytest-cov with term-missing and HTML reports in `htmlcov/`
- **ruff per-file ignores for tests:** ANN401, INP001, S101, SLF001

### Learned Preferences

<!-- This section accumulates user preferences over time. Add new rules here when corrected. -->

_No learned preferences yet._

## 4. Self-correction

This section is for you, the future agent.

1. **Stale Map:** If you encounter a file or folder not listed in the "Context
   Map", update the map in this file.
2. **New Norms:** If the user corrects you (e.g., "Don't use X, use Y"), add
   that rule to the "Local norms" section immediately so you don't make the
   mistake again.
3. **Refinement:** If you find this file is too verbose, prune it. Keep it
   high-signal.
