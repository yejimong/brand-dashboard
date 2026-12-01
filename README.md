# 브랜드 현황판

브랜드별·유통망별·매장별 손익을 조회하는 사내 공유용 현황판입니다. 압축을 푼 폴더에서 `index.html`을 열면 로컬에서도 사용할 수 있습니다.

## GitHub에 올리기

1. 회사에서 사용을 승인한 **비공개 저장소**를 준비합니다.
2. 압축을 풀고, 폴더 안의 `index.html`, `example-data-1.js`, `example-data-2.js`, `README.md`, `.nojekyll`을 저장소 루트에 함께 올립니다.
3. 웹 주소가 필요하고 사내 접근 제한이 가능한 경우, 저장소의 **Settings → Pages**에서 **Deploy from a branch**를 선택하고 `main`과 `/(root)`를 지정합니다. 저장소의 기본 브랜치 이름이 다르면 해당 브랜치를 선택합니다.
4. 배포 후 허용된 계정으로 접속하고, 권한이 없는 계정으로는 페이지를 열 수 없는지 확인합니다.

## 공개 범위

배포 파일에는 사내 SQL, 매장 정보, 실제 금액을 변환한 예시 데이터가 포함됩니다. 비공개 저장소라도 Pages 사이트가 공개될 수 있으므로, 사내 접근 제한을 설정할 수 있는 환경에서만 배포합니다. 필요한 설정은 아래 GitHub 문서에서 확인할 수 있습니다.

- [GitHub Pages 배포 소스 설정](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub Pages 비공개 게시](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/about-privately-published-github-pages-sites)

현황판에서 선택한 CSV·XLSX는 현재 브라우저 탭에서 처리합니다. 매출 원본과 예시 엑셀은 이 배포 묶음에 포함되어 있지 않습니다.
