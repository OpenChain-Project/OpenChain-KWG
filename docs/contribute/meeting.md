# Meeting 내용 작성하기

OpenChain KWG 웹사이트 > 메뉴 > **Meeting** 에는 정기 미팅 내용을 작성하여 공유합니다. 여기에 내용을 추가/수정하는 방법을 설명합니다.

## 소스 코드 다운로드

다음 안내에 따라 로컬 PC에 OpenChain KWG 웹사이트의 소스 코드를 다운로드합니다. : [Git Workflow](../workflow/git-workflow.md)

이 중 [Step 4](../workflow/git-workflow.md#step-4-작업용-branch-생성)까지 수행하면 됩니다.

## Meeting 코드 위치

Meeting 내용은 연도별 디렉토리 아래 회차별 디렉토리에 있습니다.

```
$ ls content/ko/meeting/
_index.md  2019  2020  2021  2022  2023  2024  2025  2026
$ ls content/ko/meeting/2026/
_index.md  29th  30th  31st  32nd
```

각 회차 디렉토리에는 `_index.md` 파일이 있습니다. 영문은 `content/en/meeting/` 아래 같은 경로에 있습니다.

## Meeting 내용 수정

각 회차 디렉토리의 `_index.md` 파일을 편집하면 OpenChain KWG 웹사이트의 미팅 화면을 수정할 수 있습니다.

마크다운 기본 문법을 사용하여 필요한 내용을 작성하세요. (참고: [파일 첨부와 그림 보여주기](file-attachment.md))

## 새로운 Meeting 추가

새 미팅 페이지는 기존 디렉토리를 복사하지 않고, Archetype 템플릿(`archetypes/meeting.md`)으로 만듭니다.

### 1단계: 발표자료 업로드

발표자료(PDF, PPTX 등)는 Git 저장소에 직접 커밋하지 않고 GitHub Releases에 업로드합니다. 업로드 방법과 파일명 규칙은 [파일 첨부 규칙](file-attachment.md#대용량-파일-업로드-규칙-github-releases)을 참고하세요.

업로드한 뒤 다운로드 URL을 복사해 둡니다.

```
https://github.com/OpenChain-Project/OpenChain-KWG/releases/download/meeting-slides-YYYY/파일명.pdf
```

### 2단계: 미팅 페이지 생성

ko/en 양쪽 페이지를 생성합니다. `npx hugo`는 `package.json`에 고정된 Hugo 버전을 사용합니다.

```bash
# 예시: 2027년 33번째 미팅
$ npx hugo new content/ko/meeting/2027/33rd/_index.md --kind meeting
$ npx hugo new content/en/meeting/2027/33rd/_index.md --kind meeting
```

- `title`, `weight`는 디렉토리 이름에서 자동으로 채워집니다.
- 새 연도의 첫 미팅이라면 해당 연도 디렉토리의 `_index.md`도 필요합니다. 이전 연도의 `_index.md`를 참고해 만드세요.
- 생성된 파일을 열어 `description`, 일정, 아젠다를 채우고, 발표자료 링크를 1단계에서 복사한 URL로 바꿉니다.

Front Matter 작성 방법은 [Index 페이지 헤더 영역 작성하기](index-page.md)를 참고하세요.

### 3단계: Pull Request

`meeting/33rd`처럼 회차 이름으로 Branch를 만들어 커밋하고 Pull Request를 보냅니다. `master`에 직접 push하지 않습니다. 자세한 절차는 [Git Workflow](../workflow/git-workflow.md)를 참고하세요.

```bash
$ git checkout -b meeting/33rd
$ git add content/ko/meeting/2027/33rd/ content/en/meeting/2027/33rd/
$ git commit -m "33차 미팅 페이지 추가"
$ git push origin meeting/33rd
```

주의: `static/` 또는 `content/` 폴더에 PDF, PPTX 등 대용량 파일을 직접 커밋하지 마세요. GitHub Pages 1GB 용량 한도를 초과할 수 있습니다.

## 수정 사항 확인하기

[로컬에서 웹사이트 구동하기](../dev/local-server.md)를 해보면 수정 사항이 정상적으로 동작하는지 확인할 수 있습니다.

(개발환경 구성이 수월하지 않은 경우, 수정 사항 확인하는 부분은 생략하세요.)

## 영문 페이지 반영하기

국문 페이지 내용 작성을 완료하였으면 다음 안내에 따라 이를 영문 페이지에도 반영하세요. : [영문 페이지 작성](english-page.md)

## 수정 사항 반영 요청하기

추가 / 수정을 완료하면 Pull Request하여 반영을 요청합니다. OpenChain KWG 관리자가 Review 후 Merge / Deploy합니다.

Pull Request는 [Git Workflow](../workflow/git-workflow.md)를 참고하여 [Step 5](../workflow/git-workflow.md#step-5-commit) ~ [Step 7](../workflow/git-workflow.md#step-7-create-a-pull-request)을 수행하세요.
