# druks-workflows

The shared GitHub workflows that Druks repositories call.

## release-app

`release-app` releases a Druks app from a version tag. The release holds the wheel
of the app and its `.sha256`.

The workflow does these steps:

1. It builds the wheel of the app.
2. It makes sure that the tag is `v` followed by the version of the wheel.
3. It creates the GitHub release with the wheel and its `.sha256`.

Call it from `.github/workflows/release.yml` in the app repository:

```yaml
name: Release

on:
  push:
    tags: ["v*"]

permissions:
  contents: write

jobs:
  release:
    uses: getdruks/druks-workflows/.github/workflows/release-app.yml@v1
```

Pin `v1`. We move the `v1` tag on each compatible change.

Let the app take its version from the tag. Then a release needs no change to
`pyproject.toml`:

```toml
[project]
dynamic = ["version"]

[build-system]
requires = ["hatchling", "hatch-vcs"]
build-backend = "hatchling.build"

[tool.hatch.version]
source = "vcs"
```
