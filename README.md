# Merry People — 리뉴얼 프로토타입

결혼정보 서비스 **Merry People** 리뉴얼(AI 매칭 · 유저앱 · 유료 파티 · 프리미엄 · 관리자 UX 개선)의
단일 파일 인터랙티브 와이어프레임입니다. 사이드바에서 **회원 / 매니저 / 관리자** 역할을 전환하며 32개 화면을 탐색할 수 있습니다.

- **본체**: [`merry_people_prototype.html`](merry_people_prototype.html) — 자체 완결형(인라인 CSS/JS). 외부 의존성은 Google Fonts, Unsplash 이미지뿐.
- **랜딩**: `index.html` — 본체로 자동 이동.
- 참고 문서(비공개, 배포 제외): `_spec.md`(사용자 흐름), `_backend_spec.md`(데이터/API 설계).

## GitHub Pages 배포 방법

이 폴더를 **GitHub 저장소의 루트**로 사용하세요.

1. 새 GitHub 저장소 생성 후 이 폴더를 push:
   ```bash
   git init
   git add .
   git commit -m "Merry People 프로토타입"
   git branch -M main
   git remote add origin https://github.com/<계정>/<저장소>.git
   git push -u origin main
   ```
2. GitHub 저장소 **Settings → Pages → Build and deployment → Source = "GitHub Actions"** 선택.
3. `main` 에 push 하면 `.github/workflows/deploy.yml` 이 자동 실행되어 배포됩니다.
4. 배포 URL: `https://<계정>.github.io/<저장소>/`  (Actions 로그 또는 Settings → Pages 에서 확인)

> 워크플로는 `index.html` 과 `merry_people_prototype.html` 만 공개하고 내부 문서(`_*.md`)는 배포에서 제외합니다.
