# Contributing

Code style is described in [docs/code-style.md](docs/code-style.md). This page covers how we use git and GitHub.

## Workflow

1. **Issue first.** Every change starts as an issue (Bug, Feature or Task template). Add an `area:` and a `prio:` label. Assign yourself when you start.
2. **Branch** from an up-to-date `main`.
3. **Commit** in small steps.
4. **Open a PR** that fills in the template and says `Closes #<issue>`.
5. **Review.** At least one other group member approves before merging. Changes labelled `needs-display` must also be tested on the Spatial Reality Display.
6. **Merge** with a merge commit, then delete the branch.

Never push directly to `main`.

## Branches

`<type>/<issue>-<short-description>`, lowercase with hyphens:

```
feature/12-hand-tracking
bug/18-camera-jitter
task/1-godot-setup
docs/7-style-guides
```

`<type>` is one of `feature`, `bug`, `task` and `docs`, the same as the issue label.

## Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>: <what it does, imperative, lowercase, no period>
```

| Type | Use for |
|---|---|
| `feat` | new functionality |
| `fix` | bug fixes |
| `refactor` | code changes that don't change behaviour |
| `docs` | documentation only |
| `chore` | repo setup, config, dependencies |
| `test` | tests |
| `art` | adding or changing assets |

Examples:

```
feat: add head tracking to camera
fix: stop camera jitter when head is lost
chore: add gitignore and LFS rules for assets
```

- One logical change per commit. "Add X and fix Y" should be two commits.
- PR titles follow the same format.

## Git LFS

Binary assets (images, models, audio, fonts, `.blend`, `.aseprite`) are stored in Git LFS through `.gitattributes`.

- Run `git lfs install` once after cloning.
- Check new file types: `git check-attr filter <file>` should print `lfs`. If it doesn't, add the extension to `.gitattributes` in its own PR.
- LFS has a quota of 10 GiB storage and 10 GiB bandwidth per month. Don't commit render outputs, builds or huge source files that can be regenerated.

## Godot

- Open `game/project.godot`.
- Commit `.import` and `.uid` files. They hold import settings and resource IDs. Don't commit `.godot/`; it's in `.gitignore`.
- Scene files (`.tscn`) are hard to merge. Tell the group before you make big changes to a shared scene.

## AI usage

AI tools are allowed, but must be documented. Say in the PR description which parts were made with AI help.
