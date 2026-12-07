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

The `output` output is the results folder, for later steps.

## What it writes

`cbom.cdx.json` (crypto and software), `aibom.cdx.json`, `hbom.cdx.json`, `summary.md` and `findings.json`.
Samples are in [Cbomly/xbomly](https://github.com/Cbomly/xbomly/tree/main/samples).

Xbomly is free to use under its [licence](https://pypi.org/project/xbomly/). This Action's own files are MIT licensed.
Report false positives and missed detections in [Cbomly/xbomly](https://github.com/Cbomly/xbomly/issues).
