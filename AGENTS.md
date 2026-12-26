# jarvisdoc

Level: Everything

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `practice/writing.md`.

## Commands

This snapshot has no application build. Check the documentation diff in bash.

```bash
git diff --check HEAD
```

## Map

`README.md` describes the design review workflow. `docs/specs/` contains design and reuse notes.

## Traps

Examples provision a separate site. Avoid running the deployment instructions while checking the spec.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
