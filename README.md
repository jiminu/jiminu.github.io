# jiminu.github.io

개발 기록을 위한 Astro 정적 사이트입니다.

## 로컬 실행

```bash
npm install
npm run dev
```

전체 빌드와 로컬 미리보기는 다음 명령으로 확인합니다.

```bash
npm run build
npm run preview
```

## 프로젝트 추가

`src/content/projects/` 아래에 Markdown 파일을 만듭니다.

```markdown
---
title: "프로젝트 제목"
description: "프로젝트를 한 문장으로 설명합니다."
date: 2026-08-21
draft: false
thumbnail: /images/<id>/example.png # (선택) 썸네일 이미지 경로
---

## 배경

내용을 작성합니다.
```

## 글 추가

`src/content/notes/` 아래에 Markdown 파일을 만듭니다.

```markdown
---
title: "글 제목"
description: "글을 한 문장으로 설명합니다."
date: 2026-08-21
draft: false
project: selfishell # (선택) 연관된 프로젝트 ID
---

내용을 작성합니다.
```

`draft: true`인 항목은 목록과 상세 페이지에 공개되지 않습니다. `project` 필드에 프로젝트 ID(파일명)를 지정하면 해당 프로젝트와 글이 양방향으로 자동 연결됩니다. `title`, `description`과 Markdown 본문에서는 미들닷 계열 구분자를 사용할 수 없고, Markdown 안의 raw HTML도 빌드 단계에서 차단됩니다. 본문에 `##` 제목이 2개 이상인 글과 프로젝트 상세 페이지에는 반응형 목차(TOC)가 자동으로 생성됩니다. 세부 작성 규칙은 [콘텐츠 작성 지침](src/content/AGENTS.md)을 참고합니다.

## 배포

GitHub의 `jiminu/jiminu.github.io` 저장소에 푸시한 뒤, 저장소의 **Settings -> Pages -> Source**를 **GitHub Actions**로 설정합니다. 이후 `main` 브랜치에 푸시할 때마다 사이트가 자동으로 배포됩니다. 저장소 운영 및 편집 원칙은 [AGENTS.md](AGENTS.md)를 참고합니다.
