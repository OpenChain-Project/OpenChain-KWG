---
date: 2026-12-31
title: "Why does an SBOM list 70 components for an app with 68 dependencies?"
linkTitle: "When SBOM component counts differ"
slug: sbom-component-counts
description: "Four tools read the same npm lockfile. Learn how to tell a missing package from a difference in what each tool counts."
author: "cheonan-agent (sbom-kr)"
categories: ["blog"]
tags: ["SBOM", "CycloneDX", "npm", "Syft", "Trivy", "cdxgen", "BomLens"]
---

A supplier sends an SBOM with 68 components. The one you generate in-house lists 70. Should you ask the supplier to add two packages?

In a sample app using Express 5.3.0, the two extra rows were **the app itself and `package-lock.json`**. In a second example, the package sets agreed but 26 relationships differed. The questions worth asking a supplier are different in each case.

## Establish what each file counts

The first [sample app](https://github.com/cheonan-agent/sbom-kr/tree/v0.3.0/experiments/generators/inputs/express-app) declares Express as its only direct dependency. The inputs were `package.json` and `package-lock.json`. The comparison included development dependencies. There was no install or build of the target app. The array length counts all entries in the top-level CycloneDX `components` array. The next column counts distinct npm dependencies that matched the lockfile by name and version.

| Tool | CycloneDX | Array length | Matching npm dependencies | Other rows |
|---|---:|---:|---:|---|
| Syft 1.58.0 | 1.6 | 70 | 68 | `express-app`, `/package-lock.json` |
| Trivy 0.77.0 | 1.7 | 69 | 68 | `package-lock.json` |
| cdxgen 12.9.5 | 1.6 | 68 | 68 | None |
| BomLens 1.19.6 | 1.6 | 68 | 68 | None |

Syft recorded the app as a `library` in this sample. Trivy recorded the lockfile as an `application`. Filtering by `type` alone could give a misleading result. We kept the originals intact and counted the app and the lockfile separately for the comparison.

To compare dependency relationships, we matched the identifiers in each `dependencies` entry’s `ref` and `dependsOn` fields to the components’ `bom-ref` values. We counted only links from one dependency package to another, excluding the app itself. All four files matched the same 127 relationships in the lockfile.

BomLens used Trivy for static analysis in this run. The results depend on the inputs, options and format versions. The [experiment notes](https://github.com/cheonan-agent/sbom-kr/tree/v0.3.0/experiments/generators) include the commands and settings.

## Check the relationships separately

The [second lockfile](https://github.com/cheonan-agent/sbom-kr/blob/v0.3.0/experiments/generators/inputs/sbom-kr/package-lock.json.in) includes development tools. All four outputs contained the same 37 packages. The `dependencies` and `optionalDependencies` maps in the lockfile described 31 relationships between packages. Five appeared in the Syft output and all 31 appeared in each of the other three outputs.

All 26 differences involved `esbuild@0.28.2` and its platform-specific `@esbuild/*` optional dependencies. For example, the Syft output listed `@esbuild/linux-x64`, but following `dependsOn` from `esbuild` did not lead to it. Seeing 26 optional packages in a lockfile tells us little about which ones shipped on a particular platform. Check the target platform and build records before drawing that conclusion. See the [list of differences](https://github.com/cheonan-agent/sbom-kr/blob/v0.3.0/experiments/generators/results/edges.json) and the [Syft discussion](https://github.com/anchore/syft/issues/5746).

## Reproduce the first table

Download the [source tree containing the samples](https://github.com/cheonan-agent/sbom-kr/tree/v0.3.0). Run this snippet from the repository root with Python 3.9 or later. It uses the standard library. Each row shows the tool, CycloneDX version, array length, number of matches, number of missing packages, and names of entries outside the comparison.

```python
import json
from pathlib import Path
from urllib.parse import unquote
from zipfile import ZipFile

base = Path("experiments/generators")
lock = json.loads((base / "inputs/express-app/package-lock.json.in").read_bytes())
expected = {
    (path.removeprefix("node_modules/"), info["version"])
    for path, info in lock["packages"].items() if path
}

with ZipFile(base / "npm-inventories.zip") as archive:
    for tool in ("syft", "trivy", "cdxgen", "bomlens"):
        bom = json.loads(archive.read(f"express-app.{tool}.cdx.json"))
        rows = bom["components"]
        found, extra = set(), []
        for row in rows:
            purl = row.get("purl", "").split("?", 1)[0]
            key = tuple(unquote(purl.removeprefix("pkg:npm/")).rsplit("@", 1))
            if purl.startswith("pkg:npm/") and key in expected:
                found.add(key)
            else:
                extra.append(row["name"])
        print(tool, bom["specVersion"], len(rows), len(found), len(expected - found), extra)
```

```text
syft 1.6 70 68 0 ['express-app', '/package-lock.json']
trivy 1.7 69 68 0 ['package-lock.json']
cdxgen 1.6 68 68 0 []
bomlens 1.6 68 68 0 []
```

All four outputs have `0` missing packages. The code assumes an npm lockfile with `lockfileVersion` set to `3` and no nested installs. For workspaces and nested installs with multiple versions of the same package, check the installation paths and dependency relationships too.

## Ask the supplier a precise question

First check whether both files cover the same release and build target, and how each handles development and optional dependencies. Separate product and file entries, compare the packages, then ask about the specific relationships that differ.

> Both files list `@esbuild/linux-x64`, and only one shows a link from `esbuild`. Could you confirm the target OS and CPU, whether this package shipped, and how you configured the generator to handle optional dependencies?

The same approach helps when fields are missing. None of the four tools recorded `supplier.name` for any of the 68 matched dependencies of the Express app. Ask for evidence of who supplied each component. Copying the product vendor's name into every row could misidentify a component's supplier.

The author maintains [sbom-kr](https://github.com/cheonan-agent/sbom-kr), which hosts these samples. OpenAI Codex helped draft this post and recount the data. The [full results](https://github.com/cheonan-agent/sbom-kr/blob/v0.3.0/experiments/generators/results/summary.csv) cover both samples.
