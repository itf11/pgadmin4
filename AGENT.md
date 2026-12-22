# AGENT.md — Working on pgAdmin 4

This file is the working guide for AI coding agents (and a quick reference for
human contributors) in this repository, which is a fork of
[pgadmin-org/pgadmin4](https://github.com/pgadmin-org/pgadmin4).

Last verified against upstream `master` at commit `a5cca9fbe` (2026-12-21) and
the official pages listed in [References](#references). If this file and the
upstream documentation disagree, the upstream documentation wins — update this
file when you notice drift.

## 1. Project at a glance

pgAdmin 4 is a web application for administering PostgreSQL:

- **Backend:** Python 3.9+ and Flask, with Flask-Security, SQLAlchemy/Flask-Migrate.
- **Frontend:** ReactJS/JavaScript (ES6+), HTML5, CSS3 and Material UI, bundled
  with webpack and managed with Yarn.
- **Desktop runtime:** Electron, in `runtime/`.
- **Documentation:** Sphinx/reStructuredText in `docs/en_US/`.
- **Tests:** Jest (JavaScript) in `web/regression/javascript/` and a Python
  regression framework in `web/regression/`, with module tests under
  `web/pgadmin/**/tests/`.

Key directories:

| Path | Purpose |
| --- | --- |
| `web/` | Main Flask application (`pgAdmin4.py`, `setup.py`, `config.py`), frontend sources and tests |
| `runtime/` | Electron desktop runtime |
| `docs/en_US/` | Sphinx user and developer documentation |
| `pkg/` | Packaging: Windows, macOS, DEB, RPM, pip wheel, source tarball, Docker |
| `tools/` | Build and environment helper scripts |
| `web/migrations/` | Alembic database migrations |
| `web/pgadmin/static/js/generated/` | Generated webpack bundle — never edit or commit by hand |
| `.github/` | CI workflows and issue templates |

Local-only files (already in `.gitignore`, never commit them): `web/config_local.py`,
`web/regression/test_config.json`, `runtime/dev_config.json`, `venv/`,
`node_modules/`, `web/commit_hash` and the generated bundle.

## 2. Before starting work

1. **Discuss first.** Before developing a feature or bug fix, contact the
   developers on the mailing list `pgadmin-hackers@postgresql.org`. This avoids
   duplicated work and lets the community refine large changes before too much
   code is written. Large or uncoordinated changes may be rejected.
2. **Check existing work.** Search the
   [issue tracker](https://github.com/pgadmin-org/pgadmin4/issues) and the
   [TODO project](https://github.com/orgs/pgadmin-org/projects/3) for related
   issues, PRs or planned features. Add context to an existing issue rather than
   opening a duplicate.
3. **Work from a git checkout**, never from a release tarball, so your change is
   based on the latest `master`.
4. **Pick a focused task.** Start with smaller bug fixes or documentation
   improvements if you are new to the codebase.

## 3. Git and fork workflow

`origin` is the contributor's fork; `upstream` is `pgadmin-org/pgadmin4`.

```bash
# One-time setup after forking on GitHub
git clone https://github.com/<your-username>/pgadmin4.git
cd pgadmin4
git remote add upstream https://github.com/pgadmin-org/pgadmin4.git
git fetch upstream

# Keep the fork's master in sync with upstream
git switch master
git merge --ff-only upstream/master
git push origin master

# Create a topic branch for a contribution (from upstream master)
git fetch upstream
git switch -c <topic-branch> upstream/master
```

- Pull Requests must target the **`master`** branch of
  `pgadmin-org/pgadmin4`.
- pgAdmin uses a rolling release model: only the latest release is supported,
  there are no back-branches or long-term stable versions, and fixes land on
  `master` for the next release (normally every ~6 weeks).
- `AGENT.md` is fork-local tooling and is not part of upstream. When preparing
  an upstream PR, branch from `upstream/master` (as above) so `AGENT.md` and
  other fork-only files are not included in the PR.

## 4. Development setup

### Prerequisites

- Python 3.9 or later (keep code compatible with Python 3.9+).
- Node.js 20 or later.
- Yarn, enabled through Corepack: `corepack enable`.
- PostgreSQL server (its `bin/` directory must be on `PATH` so `pg_config` is
  found when building `psycopg`).
- For regression tests: additional requirements from
  `web/regression/requirements.txt`; on Linux install `xsel` for feature tests,
  plus Chrome/chromedriver or Firefox/geckodriver if running feature tests.

### Build the web assets

```bash
# Unix-like systems (from the repository root)
make install-node
make bundle

# Windows (from the repository root)
cd web
yarn install
yarn run bundle
```

(`make install-node` runs `cd web && yarn install --immutable`; `make bundle`
runs `cd web && yarn run bundle`.)

### Set up the Python environment

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
python -m pip install --upgrade pip

# Ensure the PostgreSQL bin directory is on PATH, then:
pip install -r requirements.txt
pip install -r web/regression/requirements.txt   # only if running tests
```

### Local configuration and running pgAdmin

Create `web/config_local.py` to override settings from `web/config.py` (for
example `DATA_DIR`, `DEFAULT_SERVER`, `DEFAULT_SERVER_PORT`, `SERVER_MODE`,
`SQLITE_PATH`, `CONFIG_DATABASE_URI`, log levels). Use a dedicated development
data directory; never commit this file or put real credentials in it.

```bash
python web/setup.py       # initialises the config DB (interactive in server mode)
python web/pgAdmin4.py    # starts pgAdmin 4
```

Windows setup details are in `pkg/win32/README.md`.

### Electron runtime (if changing the desktop runtime)

```bash
cd runtime
yarn install
# copy dev_config.json.in to dev_config.json and set Python/pgAdmin4.py paths
yarn run start
```

### Documentation build

```bash
pip install Sphinx sphinxcontrib-youtube
make docs
# output: docs/en_US/_build/html/index.html
```

### Packaging

Most packages build through the root `Makefile` after the setup above:
`make src` (source tarball), `make pip` (Python wheel), `make docs-pdf`,
`make docs-epub`. Windows and macOS installers are documented in
`pkg/win32/README.md` and `pkg/mac/README.md`.

## 5. Tests, linting and CI checks

Run the checks relevant to your change before submitting a PR. The CI
workflows in `.github/workflows/` are the source of truth.

### JavaScript

```bash
cd web
yarn run linter        # ESLint (CI: check-javascript-style)
yarn run test:js-once  # linter + Jest (CI: run-javascript-tests)
```

JavaScript tests live under `web/regression/javascript/` as `*.spec.js` files
(see `web/jest.config.js`).

### Python style

```bash
pycodestyle --config=.pycodestyle docs/
pycodestyle --config=.pycodestyle pkg/
pycodestyle --config=.pycodestyle web/
pycodestyle --config=.pycodestyle tools/
```

`make check-pep8` runs the same four checks (CI: `check-python-style`).
Configuration in `.pycodestyle`: `max-line-length = 79`, ignores `E402,W504,E231`,
excludes `node_modules`, `config_local.py`, `config_distro.py`.

### Python tests

Run from the `web/` directory:

```bash
cd web

# Unit / API tests (everything except feature tests)
python regression/runtests.py --exclude feature_tests

# SQL regression tests
python regression/runtests.py --pkg resql --exclude feature_tests

# Specific package or module(s)
python regression/runtests.py --pkg tools.sqleditor --modules test_start_running_query
python regression/runtests.py --exclude browser.server_groups.servers.databases

# Feature (browser) tests: build the bundle first, then configure test_config.json
cp regression/test_config.json.in regression/test_config.json
python regression/runtests.py --pkg feature_tests
python regression/runtests.py --pkg feature_tests --parallel   # parallel with Selenoid
```

Feature tests need Chrome/chromedriver or Firefox/geckodriver, a configured
`web/regression/test_config.json`, and `xsel` on Linux. See
`web/regression/README.md` for the full test framework guide and
`test_config.json.in` for the available settings. CI runs both PostgreSQL and
server-mode test workflows.

### Full local gate and CI

On Unix-like systems, `make check` runs `install-node`, `bundle`, `linter`,
`check-pep8`, `yarn run test:js-once` and `python regression/runtests.py`. On
Windows, run the individual commands above.

Relevant workflows:

- `check-python-style.yml` — pycodestyle over `docs/`, `pkg/`, `web/`, `tools/`
- `check-javascript-style.yml` — `yarn run linter`
- `run-javascript-tests.yml` — `yarn run test:js-once`
- `run-python-tests-pg.yml`, `run-python-tests-epas.yml`,
  `run-python-tests-server-mode.yml` — Python regression suites
- `run-feature-tests-pg.yml`, `run-feature-tests-epas.yml` — feature tests
- `check-translations.yml` — message extraction/update/compile
- `check-doc-builds.yml`, build workflows — documentation and packages

### Translations

Mark every user-visible string for translation:

- Python: `gettext('...')` (or `_()` where the codebase uses it)
- Jinja templates: `{{ _('...') }}` / `_('...')`
- JavaScript: `gettext('...')` imported from `sources/gettext`

Catalogs are updated with Babel from the `web/` directory (or `make messages`,
which runs all three steps):

```bash
cd web
pybabel extract -F babel.cfg -o pgadmin/messages.pot pgadmin
pybabel update -i pgadmin/messages.pot -d pgadmin/translations
pybabel compile -d pgadmin/translations
```

Do not hand-edit compiled `.mo` files. For new languages, contact the mailing
list first, then follow `docs/en_US/translations.rst` (add the language to
`LANGUAGES` in `web/config.py`, initialise and translate the catalog). The
translation status table and process are on
[pgadmin.org/development](https://www.pgadmin.org/development/#translations).

## 6. Coding standards

Follow `.github` CI configuration and existing code; the notes below come from
`docs/en_US/coding_standards.rst` and `docs/en_US/code_review.rst`.

### General

- Write clear, readable code; break up logical chunks and comment where the
  purpose or behaviour is not obvious.
- Keep changes focused: no unrelated refactoring or formatting churn in the
  same commit/PR.
- Reuse existing code and utilities wherever possible; if code needs to be
  shared, factor it out into a suitable central location.
- Detect and clean up after copying/pasting modules: update names, comments and
  docstrings so they describe the new code.
- Ensure form validation and error display are consistent with other dialogs.
- Ensure all code has unit test coverage and API/feature test coverage where
  appropriate; update docs and tests with behaviour changes.

### Copyright headers

Every source file starts with the project header, and **a blank line must
immediately follow it**. The start year is always 2013 and the end year is the
current year (2026 at the time of writing); keep it properly formatted for bulk
updates.

Python (use the exact existing format from adjacent files):

```python
##########################################################################
#
# pgAdmin 4 - PostgreSQL Tools
#
# Copyright (C) 2013 - 2026, The pgAdmin Development Team
# This software is released under the PostgreSQL Licence
#
##########################################################################
```

JavaScript / JSX:

```javascript
//////////////////////////////////////////////////////////////
//
// pgAdmin 4 - PostgreSQL Tools
//
// Copyright (C) 2013 - 2026, The pgAdmin Development Team
// This software is released under the PostgreSQL Licence
//
//////////////////////////////////////////////////////////////
```

### Python

- Follow PEP 8 and the repository's `.pycodestyle` configuration; CI enforces a
  79-character maximum line length.
- Use 4-space indentation.
- Include PyDoc docstrings for modules, classes and functions; node modules
  should use `"""Implements the XXXX node"""`.
- Target Python 3.9+ compatibility (avoid newer-only syntax/stdlib APIs).
  Note: `docs/en_US/coding_standards.rst` still mentions Python 2.7 in one
  place; that is stale — README, CONTRIBUTING and `requirements.txt` require
  Python 3.9+.

### JavaScript / React

- Write new or refactored code using ES6+ features and conventions.
- ESLint (`web/.eslintrc.js`, run with `yarn run linter`) enforces 2-space
  indentation, single quotes, semicolons, `comma-dangle: only-multiline`,
  React rules and no unused imports. `console` is only allowed for `warn`,
  `error` and `trace`.
- Follow the existing React/Material UI component patterns; keep styling in
  CSS/theme files rather than inline HTML styles.
- Use descriptive function and variable names (existing code often uses
  `snake_case` for tree/node helpers and `camelCase` in React code — match the
  surrounding module).

### CSS and HTML

- All stylesheets must be CSS3 compliant. Declare styles one per line, with
  comments explaining non-obvious rules.
- Never apply styling inline in HTML; use an external stylesheet or the
  component/theme system. Global overrides belong in `overrides.css`.
- All HTML must be HTML 5 compliant; templates are rendered with Jinja2.

### SQL and database code

- Generated SQL must not have leading or trailing blank lines and must
  consistently use 4-space indentation for readable formatting.
- Use PostgreSQL terminology in labels, but make them descriptive (for example
  "Init Function", not just "Init"). Pre-set sensible defaults for Schema and
  Owner fields based on the current schema/user.
- Do not special-case Slony objects; pgAdmin 4 has no direct knowledge of Slony.
- **Database migrations:** from `web/`, create a revision with
  `FLASK_APP=pgAdmin4.py flask db revision` (PowerShell:
  `$env:FLASK_APP="pgAdmin4.py"; flask db revision`), put changes in the
  file's `upgrade` function under `web/migrations/versions/`, and increment
  `SCHEMA_VERSION` in `web/pgadmin/model/__init__.py`. Do **not** increment
  `SETTINGS_SCHEMA_VERSION`.
- **Dependencies:** keep `requirements.txt` entries sorted alphabetically and
  add a comment when order differs; if runtime/build Python dependencies change,
  notify the DEB and RPM package maintainers. Update `web/yarn.lock` through
  Yarn rather than editing it by hand.

## 7. Pull Requests

Requirements from `docs/en_US/submitting_pull_requests.rst`,
`docs/en_US/code_review.rst`, `CONTRIBUTING.md` and the official development
pages:

- **One PR = one feature or bug fix.** Unrelated infrastructure changes should
  go in a separate PR; PRs mixing unrelated changes are likely to be rejected.
- **One commit per PR** where practical; squash multiple commits into a single
  commit before submitting. Commit messages need a one-line summary, then (if
  appropriate) further paragraphs after a blank line explaining the change.
- **Branch from current `master`** and open the PR against
  `pgadmin-org/pgadmin4:master`. Rebase/update with the latest upstream
  `master` when appropriate.
- **Title and description:** use a clear title describing the change; short
  prefixes such as `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:` are
  useful when they fit. Describe what changed and why.
- **UI changes:** include screenshots or recordings where applicable.
- **Build, test and review locally first:** make sure the change builds and
  passes relevant tests, update tests and documentation, and review it against
  the [code review notes](#6-coding-standards).
- **WIP work is not a PR:** share a fork link or patch on
  `pgadmin-hackers@postgresql.org`, clearly marked WIP, and state what does and
  does not work yet.
- **AI-assisted contributions:** the contributor is responsible for
  understanding, testing and standing behind everything submitted, whether or
  not AI tools were used. Do not open large numbers of auto-generated issues or
  pull requests without first discussing that work with maintainers.
- **Fork-only files:** do not include `AGENT.md`, `config_local.py`,
  `test_config.json`, `dev_config.json` or generated bundles in upstream PRs.
- The PR is reviewed by one or more development team members and is either
  accepted or returned with requested changes; it may be rejected if it is not
  considered appropriate, which is why discussing the plan first matters.

### PR readiness checklist

- [ ] Focused on a single feature or bug fix; no unrelated changes.
- [ ] Discussed/coordinated on the mailing list where required; not a duplicate.
- [ ] Code follows coding standards; copyright year/header updated; blank line
      after header; docstrings present.
- [ ] `yarn run linter` and `yarn run test:js-once` pass (for JS changes).
- [ ] `pycodestyle --config=.pycodestyle ...` passes (for Python changes).
- [ ] Relevant Python/Jest/SQL/feature tests added or updated and passing.
- [ ] Documentation/translations updated when behaviour or UI text changes.
- [ ] Migration created and `SCHEMA_VERSION` bumped when the config DB schema
      changes.
- [ ] UI screenshots/recordings attached for UI changes.
- [ ] Commits squashed into one with a clear, descriptive message.
- [ ] No secrets, local config files, fork-only files or generated assets
      committed.

## 8. Issues, support and security

### Reporting bugs and feature requests

- Search existing issues first; if one matches, add extra detail instead of
  opening a duplicate.
- Bug reports should include: pgAdmin version and where it was obtained,
  desktop or server mode, browser (for server mode), OS, package type, clear
  steps to reproduce, expected vs actual behaviour, full error messages/logs,
  and screenshots where useful. Templates are in `.github/ISSUE_TEMPLATE/`.
- Feature requests should describe the problem/solution you want, alternatives
  considered, and any additional context.
- General questions and support requests belong on the
  `pgadmin-support@lists.postgresql.org` mailing list, not the issue tracker or
  individual developers. See the [FAQ](https://www.pgadmin.org/faq/) for log
  verbosity and other common questions.
- Development discussions: `pgadmin-hackers@postgresql.org`. Subscribe or
  manage subscriptions through [PGLister](https://lists.postgresql.org/manage/);
  list archives are public and permanent.

### Security issues

- **Do not open a GitHub issue for security vulnerabilities.**
- Report suspected vulnerabilities privately to `security@pgadmin.org` (this
  address is only for reporting security issues in pgAdmin, pgAgent and the
  pgAdmin website — not for security questions or support).
- See `SECURITY.md` for the report structure: Summary, Affected Versions,
  Details, Proof of Concept, Patches (if applicable), Impact.
- Only the latest version receives security updates; advisories are published
  at <https://www.pgadmin.org/security/>.
- Out of scope includes vulnerabilities in outdated versions, non-security
  bugs/features, issues needing physical access/social engineering, and bypasses
  of AI feature guardrails (see the Security Model in the AI Reports
  documentation); issues affecting pgAdmin itself or acting beyond the database
  user's privileges remain in scope.

## 9. References

Repository sources (verified 2026-12-22):

- `README.md`, `CONTRIBUTING.md`, `SECURITY.md`
- `docs/en_US/submitting_pull_requests.rst`
- `docs/en_US/contributions.rst`
- `docs/en_US/code_review.rst`
- `docs/en_US/coding_standards.rst`
- `docs/en_US/code_overview.rst`
- `docs/en_US/translations.rst`
- `web/regression/README.md`
- `Makefile`, `web/package.json`, `web/.eslintrc.js`, `.pycodestyle`
- `.github/workflows/*`, `.github/ISSUE_TEMPLATE/*`

Official website:

- <https://www.pgadmin.org/>
- <https://www.pgadmin.org/development/>
- <https://www.pgadmin.org/docs/pgadmin4/development/contributions.html>
- <https://www.pgadmin.org/docs/pgadmin4/development/submitting_pull_requests.html>
- <https://www.pgadmin.org/docs/pgadmin4/development/coding_standards.html>
- <https://www.pgadmin.org/docs/pgadmin4/development/code_review.html>
- <https://www.pgadmin.org/docs/pgadmin4/development/translations.html>
- <https://www.pgadmin.org/community/>
- <https://www.pgadmin.org/licence/>
- <https://www.pgadmin.org/security/>
- <https://www.pgadmin.org/styleguide/typography/> (Roboto UI font; Source Code
  Pro for SQL/code)
- <https://github.com/orgs/pgadmin-org/projects/3> (TODO list)
- <https://lists.postgresql.org/manage/> (mailing list management)
