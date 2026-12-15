# Review와 Test 절차 및 방법

관리자는 Pull Request가 들어오면 다음 절차로 Review와 Test를 수행한다.

```mermaid
flowchart TD
  A([Pull Request 수신]) --> B[master 대상인지, 자동 검사가 통과했는지 확인]
  B --> C[Code Review]
  C -- 문제 발견 --> E[기여자에게 수정 요청]
  E --> C
  C -- 문제 없음 --> G[필요하면 로컬에서 npm run serve로 확인]
  G -- 정상 동작 --> H([master branch에 Merge → 자동 배포])
  G -- 문제 발견 --> E
```

## Review

1. Pull Request가 `master` branch를 대상으로 하는지 확인한다.
2. 자동 검사(빌드, REUSE)가 통과했는지 확인한다.
3. Code 레벨로 검토한다. 국문(`content/ko`)과 영문(`content/en`)이 함께 수정되었는지, 발표자료 같은 대용량 파일을 저장소에 직접 넣지 않았는지 확인한다. 문제가 있으면 기여자에게 수정을 요청하여 보완하는 과정을 거친다.

## Test

화면 변경이 큰 Pull Request는 로컬에서 직접 확인한다. Pull Request의 Branch를 받아 `npm run serve`로 띄운다.

```bash
$ git fetch upstream pull/<PR번호>/head:pr-<PR번호>
$ git checkout pr-<PR번호>
$ npm ci
$ npm run serve
```

http://localhost:1313/ 에서 수정 사항이 정상적으로 동작하는지 확인한다. (국문과 영문을 함께 확인한다.)

[GitHub CLI](https://cli.github.com/)를 쓰면 `gh pr checkout <PR번호>`로 같은 작업을 할 수 있다.

## 다음 단계

Review와 Test가 완료되면 → [수정 사항 반영 및 Deployment](deployment.md)
