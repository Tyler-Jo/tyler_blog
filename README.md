# Tyler’s Blog

[블로그 열기](https://tyler-jo.github.io/tyler_blog/)

## 구성

| 메뉴 | 내용 | 원본 |
| --- | --- | --- |
| 홈 | 최근 글 5편 | `index.html` |
| 글 모음 | 연도별 전체 글 | `archive.html` |
| 소개 | 블로그의 주제 | `about.md` |

## 글 올리기

`_posts/YYYY-MM-DD-slug.md` 파일을 만들고 다음 형식으로 작성합니다.

```markdown
---
title: 글 제목
---
본문을 작성합니다.
```

변경 사항을 `main`에 푸시하면 GitHub Pages가 저장소 루트에서 Jekyll로 빌드하고 배포합니다. 배포 상태는 저장소의 Actions 탭에서 확인할 수 있습니다.
