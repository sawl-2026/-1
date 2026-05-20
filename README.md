# SAWL 1학년 선택과목 안내 사이트

이 폴더는 GitHub Pages에 바로 올릴 수 있는 1학년 선택과목 안내 사이트 파일입니다.

## 포함 파일

- `index.html` : 실제 사이트 파일입니다. GitHub Pages에서 첫 화면으로 열립니다.
- `.nojekyll` : GitHub Pages가 파일을 정적 HTML 그대로 배포하도록 돕는 빈 파일입니다.
- `README.md` : 안내 문서입니다. 사이트에는 직접 표시되지 않습니다.

## GitHub Pages 배포 순서

1. GitHub에 로그인합니다.
2. 오른쪽 위 `+` 버튼 → `New repository`를 누릅니다.
3. Repository name을 입력합니다. 예: `sawl-grade1-course-guide`
4. `Public`을 선택합니다.
5. `Create repository`를 누릅니다.
6. 저장소 첫 화면에서 `uploading an existing file` 또는 `Add file` → `Upload files`를 누릅니다.
7. 이 폴더 안의 파일 3개를 업로드합니다.
   - `index.html`
   - `.nojekyll`
   - `README.md`
8. 아래쪽 `Commit changes`를 누릅니다.
9. 저장소 상단 메뉴에서 `Settings` → 왼쪽 `Pages`로 이동합니다.
10. `Build and deployment`에서 Source를 `Deploy from a branch`로 설정합니다.
11. Branch를 `main`, 폴더를 `/root`로 선택하고 `Save`를 누릅니다.
12. 1~3분 뒤 `https://깃허브아이디.github.io/저장소이름/` 형태의 링크가 생성됩니다.

## 수정할 때

나중에 내용을 고치려면 저장소의 `index.html`만 새 파일로 교체하면 됩니다.
