# chaeyeoniklmw.github.io

Jekyll + [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 테마로 만든 개인 연구 포트폴리오. GitHub Pages로 무료 배포.

## 배포 (처음 한 번)

1. GitHub에서 **`chaeyeoniklmw.github.io`** 라는 이름으로 **Public** 레포를 새로 만든다 (README 체크 X).
2. 이 폴더 안의 파일을 전부 그 레포에 올린다.
   ```bash
   cd chaeyeoniklmw.github.io
   git init -b main
   git add .
   git commit -m "init portfolio"
   git remote add origin https://github.com/chaeyeoniklmw/chaeyeoniklmw.github.io.git
   git push -u origin main
   ```
   (Git이 낯설면 레포 페이지에서 **Add file → Upload files**로 폴더 내용을 끌어다 놓아도 됨. 숨김 폴더 `.github`가 꼭 같이 올라가야 함)
3. 레포 **Settings → Pages → Build and deployment → Source** 를 **GitHub Actions** 로 바꾼다.
4. **Actions** 탭에서 "Build and Deploy"가 초록색 ✓ 되면 완료 → https://chaeyeoniklmw.github.io

## 내용 수정

| 바꿀 것 | 파일 |
|---|---|
| 소개, 논문, 프로젝트, 수상, 경력, 스킬 | `_data/about.yml` (여기만 고치면 About 페이지 자동 반영) |
| 사이트 제목, 부제, 이메일, 링크 | `_config.yml` |
| 프로필 사진 | 정사각형 사진을 `assets/img/avatar.jpg`로 올린 뒤 `_config.yml`의 `avatar:`에 `/assets/img/avatar.jpg` 입력 (사진 없이 경로만 넣으면 배포 검사에서 실패함) |
| CV PDF | `assets/cv/CV_EN.pdf`, `assets/cv/CV_KO.pdf` 교체 |
| 블로그 글 | `_posts/YYYY-MM-DD-제목.md` 추가 |
| About 페이지 섹션 순서·디자인 | `_tabs/about.md`, `assets/css/jekyll-theme-chirpy.scss` |

논문 링크나 코드 링크가 생기면 `_data/about.yml`에서 `# paper:` / `# code:` 앞의 `#`을 지우고 주소를 넣으면 버튼이 생긴다.

push하면 1~2분 뒤 자동으로 다시 배포된다.
