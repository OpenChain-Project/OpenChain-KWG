# 수정 사항 반영 및 Deployment

Pull Request의 [Review와 Test](review-test.md)가 완료되었으면 GitHub 화면에서 **Merge pull request** 버튼을 눌러 `master` branch에 반영합니다. 로컬에서 직접 merge하고 push할 필요는 없습니다.

## Deployment

`master` branch에 변경이 반영되면 GitHub Actions(`.github/workflows/deploy-github-pages.yml`)가 웹사이트를 빌드해 GitHub Pages에 자동으로 배포합니다. 별도의 배포 스크립트는 없습니다.

배포 진행 상황은 저장소의 [Actions](https://github.com/OpenChain-Project/OpenChain-KWG/actions) 탭에서 확인할 수 있고, 몇 분 뒤 https://korea-wg.openchainproject.org/ 에 반영됩니다.

다시 배포해야 할 때는 Actions 탭에서 **Deployment to GitHub Pages** 워크플로를 선택하고 **Run workflow**로 직접 실행합니다.

## 배포한 변경을 되돌리기

배포 후 문제가 발견되면 해당 Pull Request 화면의 **Revert** 버튼으로 되돌리는 Pull Request를 만들어 Merge합니다. 그러면 이전 상태로 다시 자동 배포됩니다.
