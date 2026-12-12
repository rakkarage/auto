# Gobot

Build and deploy Godot projects with GitHub Actions.

## Usage

1. **Copy** [`gobot-go.yml`](.github/workflows/gobot-go.yml) to your project's `.github/workflows/`, **or write** `.github/workflows/gobot-go.yml` with:

```yaml
name: Gobot
on: workflow_dispatch

permissions:
  contents: read
  actions: write
  pages: write
  id-token: write
  deployments: write

jobs:
  Gobot:
    uses: rakkarage/auto/.github/workflows/gobot.yml@v1
```

That's it. Run it from the **Actions** tab.

- Define your export platforms in `export_presets.cfg`. If it's missing, Gobot implies a minimal `Web` preset by default.
- For a web build, enable **Build and deployment from GitHub Actions** in `Settings > Pages`.

> [!NOTE]
> Pin to `@v1` for the latest compatible v1 release, `@v1.x.y` for an exact version, or a commit SHA for maximum reproducibility. `@main` tracks the latest development state and may include breaking changes.

### With inputs

```yaml
name: Gobot
on:
  workflow_dispatch:
    inputs:
      godot-version:
        description: Godot Version
        default: '4.7'
        type: string
      imply-platform:
        description: Imply Platform
        default: 'Web'
        type: string
      environment:
        description: Pages Environment
        default: github-pages
        type: environment
      delete-old-pages:
        description: Delete Old Pages
        default: false
        type: boolean

permissions:
  contents: read
  actions: write
  pages: write
  id-token: write
  deployments: write

jobs:
  Gobot:
    uses: rakkarage/auto/.github/workflows/gobot.yml@v1
    with:
      godot-version: ${{ inputs.godot-version }}
      imply-platform: ${{ inputs.imply-platform }}
      environment: ${{ inputs.environment }}
      delete-old-pages: ${{ inputs.delete-old-pages }}
```

## Inputs

- `godot-version`: Godot version to build with (default: `4.7`).
- `imply-platform`: Platform to imply if `export_presets.cfg` is missing or empty (default: `Web`).
- `environment`: GitHub Pages environment for the web deploy.
- `delete-old-pages`: Delete previous Pages deployments before deploying.

> [!WARNING]
> `delete-old-pages` removes previous Pages deployments.

## Features

- Caches verified Godot and export templates, so they only download once.
- Parses `export_presets.cfg` and generates a build matrix to export all presets concurrently.
- No need to hardcode file names or paths; the platform just needs to be present in the preset.
- Uses your configured file names and extensions (web exports as `index.html` for Pages).
- Uses the preset's `name` for `--export-release`, so renamed presets still export correctly.
- Fixes mismatched `Linux` / `Linux/X11` platform names for the selected Godot version when needed.
- Deploys web builds to GitHub Pages, with optional cleanup of old deployments.

## How it works

Setup parses `export_presets.cfg` and generates a build matrix entry for each preset:

| `preset` | `target` | `dir` | `file` |
| --- | --- | --- | --- |
| `Windows` | `Windows Desktop` | `Windows` | `MyGame.exe` |
| `Linux` | `Linux` | `Linux` | `MyGame.x86_64` |
| `Web` | `Web` | `Web` | `index.html` |

- `preset` is the export preset name passed to `--export-release`. `target` is the platform the preset belongs to. These are independent, so a preset named `Windows` on the `Windows Desktop` platform exports correctly.

Build runs one job per entry and exports to `build/<dir>/<file>`.

## Jobs

- **Setup** — Parse presets, generate the build matrix, and cache Godot + export templates.
- **Build** — Export each target platform concurrently.
- **Cleanup** — Delete the temporary export preset artifact after builds finish.
- **Deploy** — Deploy the web build to Pages (optionally deleting old deployments first).

## Workflow files

- `gobot.yml`: the reusable (**called**) workflow. Keep it here or copy it anywhere.
- `gobot-go.yml`: an example caller workflow you can copy into your project's `.github/workflows/`.

## Setup Godot action

This repo also includes a composite action that downloads, verifies, and caches the Godot editor and export templates:

```yaml
- uses: rakkarage/auto/.github/actions/setup-godot@v1
  with:
    godot-version: '4.7'
    save-cache: 'true'
```

`save-cache` defaults to `'false'` (restore only). Set `'true'` in the job that should warm the cache.

## Screenshots

![screenshot0](screenshot0.png)
![screenshot1](screenshot1.png)
![screenshot2](screenshot2.png)
