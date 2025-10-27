---
name: python-tooling-uv-ruff
description: Python project tooling standards and workflows using uv for package management and ruff for linting/formatting. Use when working with Python projects, creating new Python projects, managing dependencies, installing packages, or formatting/linting Python code.
---

# Python Tooling: UV and Ruff

## Overview

Always use uv as the package manager and ruff as the linter/formatter when working with Python projects. These tools provide fast, reliable, and modern Python development workflows.

## Core Principles

1. **Package Management**: Always use `uv` instead of pip, poetry, or conda
2. **Linting and Formatting**: Always use `ruff` instead of flake8, black, isort, or pylint
3. **Project Structure**: Use `uv init` to create new projects with proper structure

## Quick Start

### Creating a New Project

```bash
# Initialize new project
uv init my-project
cd my-project

# Or initialize in existing directory
uv init
```

### Adding Dependencies

```bash
# Add production dependencies
uv add requests flask

# Add development dependencies
uv add --dev pytest ruff

# Add optional dependency groups
uv add --group docs sphinx
```

### Linting and Formatting

```bash
# Format code
ruff format

# Lint code
ruff check

# Lint with automatic fixes
ruff check --fix

# Combined workflow: sort imports then format
ruff check --select I --fix
ruff format
```

## Common Workflows

### Setting Up a New Project

```bash
# 1. Initialize project
uv init my-project
cd my-project

# 2. Add dependencies
uv add requests pandas numpy

# 3. Add development tools
uv add --dev pytest ruff mypy

# 4. Run code
uv run python my_script.py
```

### Working with Existing Projects

```bash
# 1. Sync dependencies from lockfile
uv sync

# 2. Add new dependency
uv add new-package

# 3. Format and lint
ruff format
ruff check --fix
```

### Migrating from Other Tools

```bash
# From requirements.txt
uv add -r requirements.txt

# From pip
# Replace: pip install package
# With: uv add package

# From black/flake8/isort
# Replace all with: ruff format && ruff check --fix
```

## UV Commands

### Project Management

```bash
# Initialize project
uv init [project-name]
uv init --package [project-name]  # For packages

# Add dependencies
uv add <package>
uv add <package>==<version>
uv add "<package>>=<version>,<<version>"

# Add from Git
uv add git+https://github.com/user/repo

# Add from local path
uv add --editable ./local-package

# Remove dependencies
uv remove <package>

# Lock dependencies
uv lock
uv lock --upgrade
uv lock --upgrade-package <package>

# Sync environment
uv sync
uv sync --frozen
uv sync --locked
```

### Running Commands

```bash
# Run command in project environment
uv run <command>
uv run python script.py
uv run pytest

# Run with additional package
uv run --with <package> -- python script.py
```

### Tool Management

```bash
# Install tool globally
uv tool install ruff

# Run tool ephemerally
uvx <tool> [args]
uvx ruff check
```

## Ruff Commands

### Linting

```bash
# Check all files
ruff check

# Check specific files/directories
ruff check src/ tests/
ruff check path/to/file.py

# Fix automatically
ruff check --fix

# Show what would be fixed
ruff check --diff

# Output formats
ruff check --output-format json
ruff check --output-format github

# Watch mode
ruff check --watch
ruff check --watch --fix
```

### Formatting

```bash
# Format all files
ruff format

# Format specific files
ruff format src/ tests/

# Check formatting without changes
ruff format --check

# Show formatting diff
ruff format --diff
```

## Configuration

### Project Configuration (pyproject.toml)

```toml
[tool.ruff]
line-length = 142
indent-width = 4

[tool.ruff.lint]
# Enable rules: E (pycodestyle errors), F (pyflakes), B (flake8-bugbear), I (isort)
select = ["E", "F", "B", "I"]

# Ignore specific rules
ignore = ["E501"]  # Line length (handled by formatter)

# Per-file ignores
[tool.ruff.lint.per-file-ignores]
"__init__.py" = ["F401"]  # Allow unused imports in __init__
"tests/*" = ["D"]  # Disable docstring checks in tests

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
```

### UV Configuration (pyproject.toml)

```toml
[project]
name = "my-project"
version = "0.1.0"
description = "Project description"
dependencies = [
    "requests>=2.31.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "ruff>=0.14.0",
]

[tool.uv]
dev-dependencies = [
    "pytest>=7.0",
    "ruff>=0.14.0",
]
```

## Integration Workflows

### Pre-commit Hook

Create `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.14.0
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
```

Install: `pre-commit install`

### CI/CD (GitHub Actions)

Create `.github/workflows/ci.yml`:

```yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v1

      - name: Install dependencies
        run: uv sync

      - name: Lint
        run: uv run ruff check

      - name: Format check
        run: uv run ruff format --check

      - name: Test
        run: uv run pytest
```

## Best Practices

1. **Always lock dependencies**: Run `uv lock` and commit `uv.lock` to version control
2. **Format before linting**: Run `ruff format` before `ruff check --fix` for best results
3. **Use development groups**: Keep dev dependencies separate with `--dev` flag
4. **Configure once**: Put all configuration in `pyproject.toml` for both tools
5. **Automate**: Use pre-commit hooks and CI/CD to enforce standards

## Troubleshooting

### UV Issues

```bash
# Clear cache
uv cache clean

# Force reinstall
uv sync --reinstall

# Check environment
uv run python -c "import sys; print(sys.executable)"
```

### Ruff Issues

```bash
# Show configuration
ruff check --show-settings

# Explain rule
ruff rule E501

# List all rules
ruff linter
```

## Reference Documentation

For detailed command references, configuration options, and examples, see `references/uv-ruff-reference.md` in this skill.

### External Documentation

- UV Documentation: https://docs.astral.sh/uv/
- Ruff Documentation: https://docs.astral.sh/ruff/
- UV GitHub: https://github.com/astral-sh/uv
- Ruff GitHub: https://github.com/astral-sh/ruff
