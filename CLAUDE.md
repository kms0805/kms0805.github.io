# Minsung Kim's Academic Homepage

## Overview

al-folio Jekyll 테마 기반 학술 홈페이지. GitHub Pages로 자동 배포.

- URL: https://kms0805.github.io
- 소유자: Minsung Kim (SNU ECE M.S/Ph.D.)

## File Structure

### Content Files (자주 수정)

- `_bibliography/papers.bib` — 논문 목록 (BibTeX). `selected={true}`로 메인 페이지 노출 제어
- `_data/cv.yml` — 첫 페이지의 Education, Experience 섹션 데이터
- `_news/announcement_N.md` — 뉴스/공지. N은 순번 (기존 최대 번호 + 1)
- `_pages/about.md` — 메인 페이지 (프로필, 소개문)

### Page Files

- `_pages/publications.md` — 논문 목록 페이지
- `_pages/news.md` — 뉴스 아카이브 페이지

### Config & Assets

- `_config.yml` — 사이트 전역 설정 (이름, 소셜 링크 등)
- `assets/img/` — 이미지 파일 (프로필: winter_pro.png)
- `_sass/` — SCSS 스타일시트
- `_includes/` — Liquid 파셜 템플릿 (수정 시 주의)
- `_layouts/` — 페이지 레이아웃 (수정 시 주의)

## Content Update Rules

### Adding a Paper (papers.bib)

- BibTeX 포맷 사용
- 필수 필드: title, author, year, month
- `selected={true}` → 메인 페이지 "Selected Publications"에 노출
- `arxiv={ID}` → arXiv 링크 자동 생성
- `pdf={URL}` → PDF 링크
- `journal` 또는 `booktitle` → 학회/저널명 (예: "ICLR 2026", "EMNLP 2025")
- author 포맷: "Last, First" 또는 "First Last" (기존 엔트리 스타일 따를 것)
- 엔트리 키 포맷: `lastname+year+keyword` (예: kim2025trainingdynamics)

### Adding News (\_news/)

- 파일명: `announcement_N.md` (N = 다음 순번)
- Frontmatter:
  ```yaml
  ---
  layout: post
  date: YYYY-MM-DD
  inline: true
  related_posts: false
  ---
  ```
- 본문: 마크다운. 논문 링크는 `[Title](URL)` 형태, 학회는 `**bold**`
- 예시: `Our [Paper Title](arxiv-url) paper is accepted to **VENUE YEAR**!`

### Updating CV (\_data/cv.yml)

- 첫 페이지에는 `Education`, `Experience` 섹션만 표시됨 (`_includes/my_education.liquid`, `my_experience.liquid`). 그 외 섹션은 어디에도 렌더링되지 않음
- Education/Experience는 `time_table` 형식
- 각 항목에 `logo` 필드로 기관 로고 지정 가능 (assets/img/에 저장)

## Design Rules

- Primary color: #3d8eb0 (Vivid Dolphin ocean blue, `$cyan-color` in `_sass/_variables.scss`)
- Palette: Vivid Dolphin — surface #52a8cc, deep navy #1e5a78, spray aqua #6dc0d8
- 글자 링크·배지 배경: `--global-link-color` #2b7396 (흰 배경 대비 5.3:1). #3d8eb0은 대비 3.7:1이라 선·테두리 등 장식에만 사용
- 본문 굵기 400 (MDB 기본값 300은 `_base.scss`에서 덮어씀)
- 프로필 이미지: 원형 (`_pages/about.md`에서 `image_circular: true`)
- Font: Source Sans 3 (body + headings)
- **라이트 모드 전용** — 다크 모드는 의도적으로 사용하지 않음. `_config.yml`의 `enable_darkmode: false`를 켜지 말 것 (테마 토글 아이콘이 쓰던 tabler-icons 폰트는 삭제됨)

## Deployment

- master branch push → GitHub Actions 자동 배포
- Workflow: `.github/workflows/deploy.yml` (ubuntu-latest, Ruby 3.4)
- Ruby 버전은 `"3.4"`처럼 시리즈로 지정할 것. `3.2.2` 같은 정확한 패치로 고정하면 runner 이미지가 바뀔 때 해당 Ruby 빌드가 없어 배포가 깨진다 (2026-12에 실제로 발생)
- 로컬 빌드 테스트: `bundle exec jekyll build`
- 로컬 서버: `bundle exec jekyll serve`
- 로컬 Ruby는 rbenv의 3.1.4로 CI와 다르다. `Gemfile.lock`이 없으면 `bundle`이 bundler 4.x로 실행되어 오류가 나므로, 처음 한 번 `bundle _2.4.22_ install`로 lock을 만들면 이후 `bundle exec`가 정상 동작한다

## Important Notes

- `_includes/`, `_layouts/` 파일은 al-folio 테마 핵심 파일. 수정 시 영향 범위 확인 필요
- papers.bib 상단의 `---\n---`는 Jekyll frontmatter. 삭제하지 말 것
- 커밋 후 배포까지 약 2~3분 소요
- CV 페이지(`/cv/`), 블로그, 프로젝트, 댓글(giscus/disqus), distill, Jupyter, JSON resume, archives/pagination 기능은 2026-12에 제거함. 다시 쓰려면 al-folio upstream에서 해당 layout/include/설정을 가져올 것

## Custom Skills

이 프로젝트에는 `.claude/commands/`에 다음 스킬이 있습니다:

- `/add-paper` — 논문 추가 (arXiv ID 또는 논문 정보)
- `/add-news` — 뉴스/공지 추가
- `/update-cv` — CV 업데이트 (대화형)
- `/deploy-check` — 로컬 빌드 테스트
- `/design-improve` — 페이지 디자인 개선안 제시
