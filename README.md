# Spatial Reality

A group project building a Godot application for the Sony [Spatial Reality Display](https://www.sony.net/Products/Developer-Spatial-Reality-display/en/), a glasses-free 3D display that tracks the viewer's eyes.

> **Status:** early setup. What we're building hasn't been decided yet; see [docs/meetings](docs/meetings).

## Getting started

Requirements:

- [Godot 4.7](https://godotengine.org/download) (standard build, not .NET)
- [Git LFS](https://git-lfs.com/)

```sh
git lfs install            # once per machine
git clone git@github.com:pontuseriknordstrom/spatial-reality-godot.git
```

Open `game/project.godot` in Godot.

## Repository layout

```
├── game/                  Godot project
│   ├── modules/<name>/    one folder per module
│   └── assets/            assets shared between modules
├── docs/
│   ├── code-style.md      GDScript conventions
│   └── meetings/          meeting notes
└── .github/               issue and PR templates
```

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow (issues, branches, commits, PRs) and [docs/code-style.md](docs/code-style.md) for code conventions.
