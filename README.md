# Project Title Pending

Stable Python template for software-oriented projects. It starts as a reusable
library with a lightweight CLI, quality checks, and a compact handoff path for
people and AI contributors. This is a hand-maintained template, not a project
generator. See [NOTICE](NOTICE) for licensing notes.

## Start a project from this template

Install Git and Python 3.11 or newer, then clone the repository.

Windows PowerShell:

```powershell
git clone https://github.com/DOKOS-TAYOS/vibe_template.git
Set-Location vibe_template
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
bin\bootstrap.cmd
bin\quality.cmd
```

Linux or macOS:

```bash
git clone https://github.com/DOKOS-TAYOS/vibe_template.git
cd vibe_template
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[dev]'
./bin/bootstrap.sh
./bin/quality.sh
```

Bootstrap is for one fresh copy. It asks for the project title, distribution
name, import package name, author, initial version, project scope, and license.
Distribution names use lowercase letters, digits, dots, underscores, or hyphens;
the package name must be a valid Python import name. If omitted, the package
name is derived from the distribution name. Choose a license deliberately:
the template can retain MIT or use its other documented options; see
[NOTICE](NOTICE). Bootstrap renames the package and updates project metadata,
then automatically repeats the editable install so the new package and CLI are
available. It does not publish a repository.

If the automatic editable reinstall fails, rerun it from the project root:

```powershell
.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

```bash
.venv/bin/python -m pip install -e '.[dev]'
```

Do not run bootstrap a second time after it has completed. For later dependency
or metadata changes, repeat the editable `pip install` above.

## CLI and quality checks

The stable wrappers use the local `.venv` when present and continue to work
after the package rename:

```powershell
bin\quality.cmd
bin\quality.cmd --check-only
python scripts\run_template_command.py security
```

```bash
./bin/quality.sh
./bin/quality.sh --check-only
python scripts/run_template_command.py security
```

The quality command runs Ruff checks and formatting, pytest, and Pyright. Its
normal mode applies Ruff fixes; `--check-only` requests the non-fixing quality
path. The CLI also offers `test`, `clean`, `licenses`, and `security`. Before
bootstrap, for example, run `python -m project_name.cli test` to run pytest or
`python -m project_name.cli clean --dry-run` to preview cache cleanup. The
`security` command runs `pip-audit`; `licenses` refreshes
`THIRD_PARTY_LICENSES`. After bootstrap, replace `project_name` in these module
commands with the renamed import package from `pyproject.toml`. The installed
console command uses the configured distribution name.

## README for the derived project

Bootstrap replaces the title, scope, and other template identity placeholders,
but the derived project still needs a useful README written for its users.
After bootstrap, replace template-facing copy with the real project's purpose,
requirements, installation and quick start, common CLI examples, configuration,
expected outputs, and known limitations. Keep commands consistent with the new
package and verify them from a clean clone before publishing.

## Template scope and defaults

`PROJECT_SCOPE_PENDING`

The template includes a `src` layout, tests for the API, bootstrap, CLI and
examples, stable `bootstrap`, `quality`, and `clean` wrappers, human and AI
documentation, and CI on Windows and Ubuntu with Python 3.11–3.13. Its GitHub
configuration includes Dependabot and dependency auditing. CodeQL is intended
to use GitHub's default setup; do not add an advanced workflow while default
setup is enabled. See [the documentation index](docs/README.md) for the
[quick start](docs/quick-start.md), [developer guide](docs/guide.md),
[architecture](docs/architecture.md), and [API overview](docs/api.md).
