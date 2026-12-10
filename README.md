# Xbomly CBOM scan

A GitHub Action that runs [Xbomly](https://xbomly.com) on your repository: it inventories the cryptography in your
code, configuration, keys, certificates and dependencies, and writes CycloneDX 1.6 CBOM, SBOM, AI BOM and hardware
BOM files. The files are uploaded as a build artifact and the readable report goes in the job summary. The scan runs
on the GitHub runner; nothing is sent to Xbomly.

## Use

```yaml
name: CBOM
on: [push, pull_request]

jobs:
  cbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Cbomly/xbomly-action@v1
        with:
          rules: pci-dss        # rule packs: https://xbomly.com/regulators/
          fail-on: high         # fail on high or critical issues; leave empty to never fail
```

## Check what a pull request changes

Set `diff-base` to scan the base commit too and add a before/after diff to the job summary. With `fail-on-new`, the
job fails when the pull request adds broken (or quantum-vulnerable) crypto. This is the check to put on pull requests
written by AI coding agents.

```yaml
on: pull_request

jobs:
  crypto-diff:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Cbomly/xbomly-action@v1
        with:
          sbom: false
          diff-base: ${{ github.event.pull_request.base.sha }}
          fail-on-new: broken
```

Needs Xbomly 1.2.0 or later.

## Inputs

| Input | Default | What |
|---|---|---|
| `path` | `.` | Folder, file or container image to scan |
| `rules` | `baseline` | Rule packs, comma-separated, such as `pci-dss,eu` |
| `fail-on` | empty | Fail the job on issues this severe or worse: `critical`, `high`, `medium` or `low` |
| `sbom` | `true` | Also build the software list (SBOM) with Syft |
| `version` | latest | Xbomly version from PyPI |
| `output` | `xbomly-out` | Folder for the results |
| `artifact-name` | `xbomly-bom` | Name of the uploaded artifact; empty skips the upload |
| `args` | empty | Extra arguments for `xbomly scan` |
| `diff-base` | empty | Git ref or commit to compare against; writes `diff.md` and `diff.json` |
| `fail-on-new` | empty | With `diff-base`: fail if the change adds `broken` or `quantum-vulnerable` crypto |

The `output` output is the results folder, for later steps.

## What it writes

`cbom.cdx.json` (crypto and software), `aibom.cdx.json`, `hbom.cdx.json`, `summary.md` and `findings.json`, plus
`diff.md` and `diff.json` when `diff-base` is set.
Samples are in [Cbomly/xbomly](https://github.com/Cbomly/xbomly/tree/main/samples).

Xbomly is free to use under its [licence](https://pypi.org/project/xbomly/). This Action's own files are MIT licensed.
Report false positives and missed detections in [Cbomly/xbomly](https://github.com/Cbomly/xbomly/issues).
