# .github

Org-wide files for [Mark's Mentorships](https://github.com/marks-mentorships). The org page shows `profile/README.md`.

## Reusable workflows

`course-ci.yml` runs `uv sync`, `pytest` and the course lint. Add this to a course repo as `.github/workflows/ci.yml`:

```yaml
name: CI
on: [push, pull_request]
permissions: {contents: read}
jobs:
  ci:
    uses: marks-mentorships/.github/.github/workflows/course-ci.yml@main
```

Optional inputs, set under `with:`: `python-version` (default `'3.11'`), `test-path` (`tests`), `pytest-args` (`-q`, split on spaces, quotes are not supported) and `run-lint` (`true`).
