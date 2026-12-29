# GitHub Linguist Readiness Checklist (HV)

Maintainer checklist for submitting **HV** (`.hlv`) to [`github-linguist/linguist`](https://github.com/github-linguist/linguist).

## Usage Threshold

Per Linguist's contribution guidelines, a new language needs substantial indexed usage in public, non-fork repositories across **independent** owners (commonly cited around 2,000 indexed files for extensions used multiple times per repo; reviewers may discount concentration under a single org).

Check current public matches (excluding forks and primary orgs):

- Web search: `https://github.com/search?q=path%3A%2F%5C.hlv%24%2F+NOT+is%3Afork&type=code`
- Independent owners: `https://github.com/search?q=path%3A%2F%5C.hlv%24%2F+NOT+is%3Afork+NOT+org%3Ahlangdev+NOT+user%3Abuntatoes&type=code`

Check for false-positive `.hlv` files from unrelated tools when estimating real adoption.

## Grammar Status

- `hv-lang` does not yet ship its own standalone TextMate or Tree-sitter grammar.
- Before opening a Linguist PR, either add a dedicated `.hlv` grammar repository (covering provenance types `T~origin`, `with_intent`, `meta`, and HV attributes) or coordinate with `h-lang`'s grammar in `editors/vscode/syntaxes/h.tmLanguage.json` if H is accepted first.

## Proposed `languages.yml` Entry

```yaml
HV:
  type: programming
  color: "#00D4A1"
  extensions:
  - ".hlv"
  tm_scope: source.hv
  ace_mode: ruby
  language_id: # assigned by Linguist maintainers
```

Verify `tm_scope` matches the grammar's root `scopeName` before opening the PR.

## PR Checklist

1. Confirm usage threshold is met across independent public repositories.
2. Publish or link a clean OSI-permissive TextMate grammar for `.hlv`.
3. Add sample `.hlv` files under `samples/HV/` in the Linguist fork.
4. Add any disambiguation heuristic in `lib/linguist/heuristics.yml` if `.hlv` collides with another format.
5. Run Linguist's test suite (`script/test` / `bundle exec rake`) and ensure checks pass before opening the PR.
