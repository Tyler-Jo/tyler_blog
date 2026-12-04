# Tyler | AI 서비스 기획·개발

[포트폴리오 열기](https://tyler-jo.github.io/tyler_blog/)

홈에는 대표 프로젝트 최대 3개와 최근 노트 3편이 표시됩니다. 프로젝트 메뉴에는 전체 사례가, 노트 메뉴에는 연도별 글 목록이 표시됩니다. 소개는 `about.md`에서 수정합니다.

## 프로젝트 추가

1. `_projects/template.md`를 같은 폴더 안에 영문 파일명으로 복사합니다. 파일명이 프로젝트 주소의 마지막 부분이 됩니다.
2. 제목, 요약, 역할, 결과와 본문을 작성합니다. `order` 숫자가 작을수록 먼저 표시되고, `featured: true`인 사례는 홈의 대표 프로젝트 후보가 됩니다.
3. 공개할 때 복사한 파일에서 `published: false`를 지우고 `main`에 푸시합니다.

## 노트 추가

`_posts/YYYY-MM-DD-slug.md` 파일을 아래 형식으로 작성합니다.

```markdown
---
title: 글 제목
---
본문을 작성합니다.
```

GitHub Pages가 `main` 브랜치의 변경 사항을 자동으로 빌드하고 배포합니다.
