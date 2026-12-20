# Contributing

<!-- ppt-begin: reporting -->
## Reporting bugs

Search the [existing issues](https://github.com/wolph/django-redis-admin/issues) first, then open
a [new issue](https://github.com/wolph/django-redis-admin/issues/new/choose) with the bug report
form. It asks for a reproduction, the real output and your versions, because
those are needed to find the cause.

Report a vulnerability privately instead, as described in
[SECURITY.md](https://github.com/wolph/django-redis-admin/blob/develop/SECURITY.md).
<!-- ppt-end: reporting -->

## Setting up

The project uses [uv](https://docs.astral.sh/uv/) for environments. Fork
[django-redis-admin](https://github.com/wolph/django-redis-admin) on GitHub,
then clone your fork and install the package:

```bash
git clone git@github.com:<YOU>/django-redis-admin.git
cd django-redis-admin
uv sync
uv run lefthook install
```

`uv sync` installs the package with its test, docs and development groups.
`lefthook install` adds the git hooks: ruff and codespell on staged files
before each commit, and ruff, mypy and a fast test run before each push.

The tests start their own `redis-server` on a free port, so a Redis binary
has to be on `PATH`. On macOS `brew install redis` provides it, on Debian and
Ubuntu `apt install redis-server` does.

## Running the tests

```bash
uv run pytest                 # tests, 100% line and branch coverage required
uv run ruff check .           # lint
uv run ruff format --check .  # formatting
uv run mypy                   # type check, django-stubs plugin
uv run basedpyright           # type check
uv run pyrefly check          # type check, strict preset
uv run codespell              # spelling
```

tox runs the same commands in isolated environments and adds the version
matrix, the non-Python linters and the packaging checks:

```bash
uvx --with tox-uv tox -m check    # linters, type checkers, spelling, audit
uvx --with tox-uv tox -m test     # Python 3.10 to 3.14 and PyPy 3.10 and 3.11
uvx --with tox-uv tox -m compat   # pinned Django 4.2, 5.2, 6.0 and 6.1
uvx --with tox-uv tox -m package  # build both distributions, test from the sdist
uvx --with tox-uv tox -e docs     # build the documentation with warnings as errors
```

Missing interpreters are provisioned by tox-uv, so the full matrix runs on a
machine with only one Python installed.

[docs/development.md](https://github.com/wolph/django-redis-admin/blob/develop/docs/development.md)
describes what every environment checks.

<!-- ppt-begin: formatting -->
## Automatic formatting

You don't have to spend time on formatting. On a pull request the autofix.ci
app applies the fixes Ruff can make and commits them to your branch, also when
you work from a fork. What Ruff can't fix still fails the lint check and needs
your attention.

Apply the same fixes locally with:

```console
uvx --with tox-uv tox -e ruff-fix
```
<!-- ppt-end: formatting -->

<!-- ppt-begin: ai-use -->
## AI use

You can use AI tools, as long as you have read and understood every change you
submit and answer review questions yourself. Say in one sentence which tool you
used, what it did and what you checked. Pull requests and issues that an agent
submits on its own aren't accepted.

The full text is in
[AI_POLICY.md](https://github.com/wolph/django-redis-admin/blob/develop/AI_POLICY.md).
<!-- ppt-end: ai-use -->

<!-- ppt-begin: pull-requests -->
## Pull requests

1. Create your branch from `develop` and open the pull request against
   `develop`.
2. Keep it to one change. For a new feature or a change in behaviour, open an
   issue first so the design can be discussed before you write the code.
3. Add tests, and update the documentation if the behaviour changes. A bug fix
   comes with a test that fails without the fix.
4. Run the tests locally and list the commands in the pull request.

If a question about your pull request stays open for 14 days, it closes
automatically. Leave a comment when you have time to continue, and it can be
reopened.
<!-- ppt-end: pull-requests -->
