# Blog 작성하기

OpenChain KWG 웹사이트 > 메뉴 > **Blog** 에는 OpenChain 뉴스 및 Tech Blog를 작성할 수 있습니다. 아래 절차를 참고하세요.

## 소스 코드 다운로드

다음 안내에 따라 로컬 PC에 OpenChain KWG 웹사이트의 소스 코드를 다운로드합니다. : [Git Workflow](../workflow/git-workflow.md)

## Blog 코드 위치

[blog](https://github.com/OpenChain-Project/OpenChain-KWG/tree/master/content/ko/blog) 내용에 대한 코드는 다음 디렉토리에 위치합니다.

```
$ ls content/ko/blog/
_index.md  2020  2021  2022  2023  2024  2025  2026  news  sample
```

연도별 디렉토리에 블로그 글이 있고, `news`에는 언론 보도 인용을, `sample`에는 글 작성용 예시를 둡니다.

## Blog 작성하기

작성일에 해당하는 연도 디렉토리 아래에 `YYYYMMDD_주제` 형식으로 디렉토리를 만듭니다. `sample/sample-post` 디렉토리를 복사해서 시작하면 쉽습니다.

```bash
$ cp -R content/ko/blog/sample/sample-post content/ko/blog/2026/20261215_sbom-intro
```

생성한 디렉토리에는 `index.md` 파일이 있어야 하고, 글에 쓰는 이미지 파일도 같은 디렉토리에 둡니다.

헤더 영역의 `slug`에는 글 주소로 쓸 짧은 영문 이름(예: `sbom-intro`)을 적습니다. 국문과 영문 글에 같은 `slug`를 쓰면 두 글의 주소가 언어 경로만 다르게 맞춰집니다.

`index.md` 파일은 Markdown 형태이며 상단의 헤더 영역과 본문 영역으로 구분됩니다.

헤더 영역 작성은 다음 페이지를 참고하세요. : [Index 페이지 헤더 영역 (Blog)](index-page.md#index-페이지-헤더-영역-blog)

그리고, 블로그 본문을 Markdown 문법에 맞추어 작성합니다. 필요에 따라 파일과 그림을 첨부합니다.

* [파일 첨부와 그림 보여주기](file-attachment.md)

## 수정 사항 확인하기

[로컬에서 웹사이트 구동하기](../dev/local-server.md)를 해보면 수정 사항이 정상적으로 동작하는지 확인할 수 있습니다.

(개발환경 구성이 수월하지 않은 경우, 수정 사항 확인하는 부분은 생략하세요.)

## 영문 페이지 반영하기

국문 페이지 내용 작성을 완료하였으면 다음 안내에 따라 이를 영문 페이지에도 반영하세요. : [영문 페이지 작성](english-page.md)

(영문 페이지에 반영할 필요가 없는 내용일 경우, `영문 페이지 반영하기`는 스킵합니다.)

## 수정 사항 반영 요청하기

추가 / 수정을 완료하면 Pull Request하여 반영을 요청합니다. OpenChain KWG 관리자가 Review 후 Merge / Deploy합니다.

Pull Request는 [Git Workflow](../workflow/git-workflow.md)를 참고하여 [Step 5](../workflow/git-workflow.md#step-5-commit) ~ [Step 7](../workflow/git-workflow.md#step-7-create-a-pull-request)을 수행하세요.
