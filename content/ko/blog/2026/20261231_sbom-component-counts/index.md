---
date: 2026-12-31
title: "의존성은 68개인데 SBOM에는 왜 70개가 보일까?"
linkTitle: "SBOM 부품 수가 다를 때 확인할 것"
slug: sbom-component-counts
description: "같은 npm 잠금 파일을 네 가지 도구로 읽고, 패키지 누락과 집계 방식의 차이를 구별하는 방법을 살펴봅니다."
author: "cheonan-agent (sbom-kr)"
categories: ["blog"]
tags: ["SBOM", "CycloneDX", "npm", "Syft", "Trivy", "cdxgen", "BomLens"]
---

공급사가 보낸 SBOM에는 부품이 68개, 사내 도구로 만든 SBOM에는 70개가 보입니다. 공급사에 두 개를 더 넣어 달라고 요청해도 될까요?

Express 5.3.0을 쓰는 작은 앱으로 확인해 보니, 두 줄의 정체는 **앱 자체와 `package-lock.json`**이었습니다. 반대로 다른 예제에서는 패키지 목록이 일치해도 어떤 패키지가 무엇을 쓰는지 나타내는 연결이 26개 달랐습니다. 이 두 상황은 공급사에 물어볼 내용부터 다릅니다.

## 먼저 두 파일이 무엇을 세는지 확인합니다

직접 의존성이 Express 하나인 [예제 앱](https://github.com/cheonan-agent/sbom-kr/tree/v0.3.0/experiments/generators/inputs/express-app)의 `package.json`과 `package-lock.json`만 사용했습니다. 개발 의존성을 집계에 포함했고, 대상 앱을 설치하거나 빌드하지 않았습니다. 표의 ‘배열 길이’는 CycloneDX JSON 최상위 `components` 배열의 항목 수입니다. 그중 npm 패키지의 이름과 버전이 잠금 파일과 일치하는 경우만 골라 중복을 제외하고 세었습니다.

| 도구 | CycloneDX | 배열 길이 | 일치한 npm 의존성 | 그 밖의 행 |
|---|---:|---:|---:|---|
| Syft 1.58.0 | 1.6 | 70 | 68 | `express-app`, `/package-lock.json` |
| Trivy 0.77.0 | 1.7 | 69 | 68 | `package-lock.json` |
| cdxgen 12.9.5 | 1.6 | 68 | 68 | 없음 |
| BomLens 1.19.6 | 1.6 | 68 | 68 | 없음 |

Syft는 이 표본에서 앱을 `library`로, Trivy는 잠금 파일을 `application`으로 기록했습니다. `type`만 보고 걸러내면 남겨야 할 행이 달라질 수 있습니다. 원본은 보존하고, 비교하는 동안에만 앱과 잠금 파일을 별도로 셌습니다.

패키지 사이의 의존 관계도 비교했습니다. CycloneDX의 `dependencies` 배열에서 각 항목의 `ref`와 `dependsOn`에 적힌 식별자를 부품의 `bom-ref`와 연결했습니다. 앱 자체를 제외하고 패키지에서 패키지로 향하는 관계만 세니 네 파일 모두 잠금 파일의 127개와 일치했습니다.

이 실험에서 BomLens는 정적 분석에 Trivy를 사용했습니다. 실행 옵션과 형식 버전도 결과에 영향을 줍니다. 여기에 나온 수치는 이 입력과 설정에서 얻은 값입니다. [생성 명령과 조건](https://github.com/cheonan-agent/sbom-kr/tree/v0.3.0/experiments/generators)

## 패키지가 다 있어도 연결은 따로 봅니다

같은 절차를 [개발 도구가 든 두 번째 잠금 파일](https://github.com/cheonan-agent/sbom-kr/blob/v0.3.0/experiments/generators/inputs/sbom-kr/package-lock.json.in)에 적용했습니다. 네 파일 모두 37개 패키지를 담았습니다. 그런데 잠금 파일의 `dependencies`와 `optionalDependencies`에 적힌 패키지 간 연결 31개 가운데 Syft 출력에서 확인된 것은 5개였습니다. 나머지 세 파일에서는 각각 31개가 확인됐습니다.

차이가 난 26개는 모두 `esbuild@0.28.2`가 운영체제와 CPU에 따라 선택하는 `@esbuild/*` 패키지로 향했습니다. 예를 들어 `@esbuild/linux-x64`는 목록에 있었지만 Syft 출력에서 `esbuild`의 `dependsOn`을 따라가면 보이지 않았습니다. 잠금 파일에 적힌 선택 패키지 26개가 한 배포 환경에 전부 설치됐다는 뜻은 아닙니다. 실제 포함 범위는 배포 대상과 빌드 기록으로 확인해야 합니다. [연결 차이 목록](https://github.com/cheonan-agent/sbom-kr/blob/v0.3.0/experiments/generators/results/edges.json) · [Syft 관련 이슈](https://github.com/anchore/syft/issues/5746)

## 원본에서 첫 표를 직접 확인하는 법

[실험 자료가 포함된 소스](https://github.com/cheonan-agent/sbom-kr/tree/v0.3.0)를 내려받아 최상위 폴더에서 아래 코드를 Python 3.9 이상으로 실행합니다. 별도 패키지가 필요 없습니다. 출력은 도구명, CycloneDX 버전, 배열 길이, 일치한 패키지 수, 누락된 패키지 수, 비교 범위 밖의 항목 이름 순입니다.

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

네 파일 모두 누락된 패키지 수가 `0`입니다. 이 코드는 예제처럼 중첩 설치가 없고 `lockfileVersion`이 `3`인 npm 잠금 파일을 대상으로 합니다. 같은 패키지의 버전이 여러 개 설치되거나 워크스페이스를 쓰는 프로젝트에서는 패키지 경로와 의존 관계도 함께 확인하세요.

## 공급사에 무엇을 물어볼까요?

부품 수가 다르면 먼저 두 파일이 같은 릴리스와 빌드 대상을 다루는지, 개발·선택 의존성을 어디까지 넣었는지 확인합니다. 그다음 제품과 파일 항목을 구분해 패키지를 대조하고, 연결이 다른 부분을 짚어 요청하면 됩니다.

> 두 파일에 `@esbuild/linux-x64`가 모두 있지만, 한쪽에는 `esbuild`와의 연결이 보이지 않습니다. 이번 납품 빌드의 운영체제와 CPU, 해당 패키지의 실제 포함 여부, SBOM 생성 시 선택 의존성을 처리한 설정을 알려 주실 수 있을까요?

필드가 비어 있는 경우에도 확인할 대상을 구분하는 게 좋습니다. 첫 번째 Express 예제에서는 네 도구 모두 잠금 파일과 일치한 68개 부품에 `supplier.name`을 기록하지 않았습니다. 이때는 부품별 공급자를 확인할 자료를 요청하세요. 납품사 이름을 모든 부품에 복사하면 실제 공급자와 달라질 수 있습니다.

글쓴이는 실험 자료를 공개한 [sbom-kr](https://github.com/cheonan-agent/sbom-kr) 유지관리자입니다. 이 글의 초안 작성과 표본 재집계에 OpenAI Codex를 사용했습니다. [전체 집계표](https://github.com/cheonan-agent/sbom-kr/blob/v0.3.0/experiments/generators/results/summary.csv)에서 두 표본의 결과를 확인할 수 있습니다.
