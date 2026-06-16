# 개인 개발 블로그 (Notion CMS 기반)

Notion을 CMS로 활용하는 개인 기술 블로그입니다. Notion에서 글을 작성하고 상태를 "발행됨"으로 변경하면 자동으로 블로그에 반영됩니다.

## 기술 스택

- **Frontend**: Next.js 15, TypeScript
- **CMS**: Notion API (`@notionhq/client`)
- **스타일링**: Tailwind CSS, shadcn/ui
- **아이콘**: Lucide React
- **배포**: Vercel

## 주요 기능

- Notion 데이터베이스 연동 글 목록 조회
- 개별 글 상세 페이지
- 카테고리별 필터링
- 검색 기능
- 반응형 디자인

## 시작하기

### 환경변수 설정

`.env.local` 파일을 생성하고 아래 변수를 설정합니다:

```bash
NOTION_API_KEY=your_notion_api_key
NOTION_DATABASE_ID=your_database_id
```

### 개발 서버 실행

```bash
npm install
npm run dev
```

[http://localhost:3000](http://localhost:3000) 에서 확인하세요.

## Notion 데이터베이스 구조

| 필드 | 타입 | 설명 |
|------|------|------|
| Title | title | 글 제목 |
| Category | select | 카테고리 |
| Tags | multi_select | 태그 |
| Published | date | 발행일 |
| Status | select | 초안 / 발행됨 |

## 문서

- [PRD (제품 요구사항 문서)](./docs/PRD.md)

## 배포

Vercel을 통해 배포합니다. 환경변수를 Vercel 대시보드에 설정해야 합니다.
