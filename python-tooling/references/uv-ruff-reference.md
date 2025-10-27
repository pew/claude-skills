# UV and Ruff Reference

This reference provides comprehensive documentation for using uv (Python package manager) and ruff (Python linter and formatter) in Python projects.

## UV - Python Package Manager

### Project Management

#### Initialize New Project

```bash
# Create new project with complete structure
uv init hello-world
cd hello-world

# Initialize in existing directory
mkdir my-project && cd my-project
uv init

# Initialize with specific Python version
uv init --python 3.11 my-app

# Create a packaged application project
uv init --package example-pkg
```

#### Managing Dependencies

```bash
# Add dependencies (updates pyproject.toml, uv.lock, and .venv)
uv add requests
uv add 'flask>=2.0'
uv add 'django>=4.0,<5.0'

# Add development dependencies
uv add --dev pytest pytest-cov black

# Add optional dependency groups
uv add --group docs sphinx sphinx-rtd-theme

# Add from Git repository
uv add git+https://github.com/psf/requests
uv add git+https://github.com/pallets/flask@main
uv add git+ssh://git@github.com/user/repo.git@v1.0.0

# Add from local path
uv add --editable ./local-package
uv add ../another-project

# Add from URL
uv add https://files.pythonhosted.org/packages/.../requests-2.31.0.tar.gz

# Remove dependencies
uv remove requests flask

# Migrate from requirements.txt
uv add -r requirements.txt
```

#### Environment Management

```bash
# Lock dependencies without installing (useful for CI/CD)
uv lock

# Lock with upgraded package
uv lock --upgrade-package requests
uv lock --upgrade  # Upgrade all packages

# Sync environment to lockfile
uv sync
uv sync --frozen  # Don't update lockfile
uv sync --locked  # Error if lockfile out of date
```

#### Running Commands

```bash
# Run command in project environment
uv run ruff check

# Run with additional package
uv run --with <PACKAGE> --no-project -- python -c "import <PACKAGE>"
```

### Installing Packages (pip interface)

```bash
# Install a single package
uv pip install flask

# Install multiple packages
uv pip install flask ruff

# Install from requirements.txt
uv pip install -r requirements.txt

# Install from pyproject.toml
uv pip install -r pyproject.toml

# Install with specific extras
uv pip install -r pyproject.toml --extra foo

# Install with all extras
uv pip install -r pyproject.toml --all-extras

# Install specific dependency group
uv pip install --group foo

# Install as editable
uv pip install -e .
uv pip install -e "ruff @ ./project/ruff"
```

### Tool Management

```bash
# Run tool ephemerally with uvx
uvx pycowsay 'hello world!'

# Install tool persistently
uv tool install ruff

# Verify installed tool
ruff --version
```

### Documentation Links

- Official Documentation: https://docs.astral.sh/uv/
- GitHub: https://github.com/astral-sh/uv
- Installation Guide: https://docs.astral.sh/uv/getting-started/installation/

## RUFF - Python Linter and Formatter

### Basic Linting

```bash
# Lint all files in current directory
ruff check

# Lint specific files or directories
ruff check path/to/file.py
ruff check src/ tests/

# Lint with automatic fixes
ruff check --fix

# Show diff without applying fixes
ruff check --diff

# Generate statistics about violations
ruff check --statistics

# Output in different formats
ruff check --output-format json
ruff check --output-format github
ruff check --output-format gitlab
```

### Code Formatting

```bash
# Format all files in current directory
ruff format

# Format specific files
ruff format path/to/file.py
ruff format src/ tests/

# Check formatting without modifying files
ruff format --check

# Show diff of what would be formatted
ruff format --diff

# Format from stdin
echo "x=1+2" | ruff format --stdin-filename example.py
```

### Combined Workflow

```bash
# Sort imports and format code
ruff check --select I --fix
ruff format

# Watch mode for continuous linting
ruff check --watch

# Watch mode with auto-fix
ruff check --watch --fix
```

### Configuration

Create a `ruff.toml` or add to `pyproject.toml`:

```toml
[tool.ruff]
line-length = 88
indent-width = 4

[tool.ruff.lint]
# Enable specific rules
select = ["E4", "E7", "E9", "F", "B", "I"]

# Ignore specific rules
ignore = ["E501"]  # Line too long

# Mark rules as unfixable
unfixable = ["B"]

# Per-file ignores
[tool.ruff.lint.per-file-ignores]
"__init__.py" = ["E402"]
"**/{tests,docs,tools}/*" = ["E402"]

[tool.ruff.format]
# Use single or double quotes
quote-style = "double"
indent-style = "space"
```

### Python API Usage

```python
import subprocess
import json

# Run linting
result = subprocess.run(
    ["ruff", "check", ".", "--output-format", "json"],
    capture_output=True,
    text=True
)

if result.returncode == 0:
    print("No violations found")
else:
    violations = json.loads(result.stdout)
    for violation in violations:
        print(f"{violation['filename']}:{violation['location']['row']}: "
              f"{violation['code']} {violation['message']}")

# Run formatting
format_result = subprocess.run(
    ["ruff", "format", "myfile.py"],
    capture_output=True,
    text=True
)

print(format_result.stdout)
```

### Pre-commit Hook

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.14.0
    hooks:
      # Run the linter
      - id: ruff-check
        args: [--fix]

      # Run the formatter
      - id: ruff-format

# Install hooks: pre-commit install
# Run manually: pre-commit run --all-files
```

### GitHub Actions CI

```yaml
# .github/workflows/ruff.yml
name: Ruff
on: [push, pull_request]

jobs:
  ruff:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: astral-sh/ruff-action@v3
        with:
          version: '0.14.0'
```

### VS Code Integration

```json
// .vscode/settings.json
{
  "[python]": {
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll": "explicit",
      "source.organizeImports": "explicit"
    },
    "editor.defaultFormatter": "charliermarsh.ruff"
  },
  "ruff.lint.args": [
    "--select=E,F,B,I"
  ],
  "ruff.format.args": [
    "--line-length=100"
  ],
  "ruff.importStrategy": "fromEnvironment",
  "ruff.path": ["ruff"]
}
```

### Documentation Links

- Official Documentation: https://docs.astral.sh/ruff/
- GitHub: https://github.com/astral-sh/ruff
- Configuration Reference: https://docs.astral.sh/ruff/configuration/
- Rules: https://docs.astral.sh/ruff/rules/
