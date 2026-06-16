# PRD: 개인 개발 블로그 (Notion CMS 기반)

**작성일**: 2026-06-16
**버전**: 1.0.0
**작성자**: 개발팀

---

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [기술 스택](#2-기술-스택)
3. [Notion 데이터베이스 스키마](#3-notion-데이터베이스-스키마)
4. [주요 기능 요구사항](#4-주요-기능-요구사항)
5. [Notion API 통합 설계](#5-notion-api-통합-설계)
6. [화면 구성 및 라우팅](#6-화면-구성-및-라우팅)
7. [MVP 범위](#7-mvp-범위)
8. [구현 단계별 계획](#8-구현-단계별-계획)
9. [성능 및 최적화 전략](#9-성능-및-최적화-전략)
10. [비기능 요구사항](#10-비기능-요구사항)

---

## 1. 프로젝트 개요

### 1.1 목적

Notion을 CMS(Content Management System)로 활용하는 개인 기술 블로그를 구축한다. 개발자가 Notion에서 글을 작성하고 관리하면, 해당 내용이 자동으로 공개 블로그에 반영되는 워크플로우를 구현하는 것이 핵심 목적이다.

### 1.2 배경

기존 블로그 플랫폼(Velog, Medium 등)은 플랫폼 종속성과 커스터마이징 제약이 존재한다. 자체 블로그를 구축하면 디자인과 기능을 자유롭게 제어할 수 있으나, 글 작성과 발행 과정이 번거로워지는 단점이 있다.

Notion은 이미 많은 개발자가 메모와 문서 작성에 활용하고 있어, Notion을 CMS로 연결하면 다음의 이점을 얻을 수 있다.

- 익숙한 Notion 에디터에서 글 작성 가능
- 별도의 CMS 관리 페이지 없이 Notion 데이터베이스로 콘텐츠 관리
- 초안/발행 상태를 Notion 내에서 직접 제어
- 이미지, 코드 블록 등 Notion 블록을 그대로 활용

### 1.3 목표

| 구분 | 목표 |
|------|------|
| 주요 목표 | Notion 데이터베이스와 Next.js 블로그를 실시간 연동 |
| 사용성 목표 | Notion에서 Status를 "발행됨"으로 변경하는 것만으로 글 게시 |
| 기술 목표 | Next.js 15 App Router 기반의 서버 컴포넌트 최대 활용 |
| 성능 목표 | ISR을 통한 정적 페이지 제공으로 빠른 로딩 속도 확보 |

---

## 2. 기술 스택

### 2.1 스택 구성

| 계층 | 기술 | 버전 | 선택 이유 |
|------|------|------|-----------|
| 프레임워크 | Next.js | 15.x | App Router의 서버 컴포넌트로 Notion API 호출을 서버사이드에서 처리 가능. ISR 지원으로 캐싱 전략 수립에 적합 |
| 언어 | TypeScript | 5.x | Notion API 응답의 복잡한 중첩 구조에 타입 안전성 확보. 런타임 오류 사전 방지 |
| CMS 연동 | @notionhq/client | 최신 | Notion 공식 JavaScript SDK. 데이터베이스 쿼리, 페이지 조회, 블록 파싱을 공식 지원 |
| 스타일링 | Tailwind CSS | 4.x | 유틸리티 클래스 기반으로 빠른 UI 구성. 반응형 디자인 구현 용이 |
| UI 컴포넌트 | shadcn/ui | 최신 | Radix UI 기반의 접근성 준수 컴포넌트. 필요한 컴포넌트만 선택적으로 추가 |
| 아이콘 | Lucide React | 최신 | 일관된 디자인 언어의 SVG 아이콘 세트. Tree-shaking으로 번들 크기 최소화 |
| 배포 | Vercel | - | Next.js 제작사의 플랫폼으로 ISR, Edge Runtime 등 Next.js 기능을 최적으로 지원 |

### 2.2 의존성 목록

```
dependencies:
  next: ^15.0.0
  react: ^19.0.0
  react-dom: ^19.0.0
  typescript: ^5.0.0
  @notionhq/client: ^2.0.0
  tailwindcss: ^4.0.0
  lucide-react: latest
  shadcn/ui 컴포넌트 (선택적 추가)
```

---

## 3. Notion 데이터베이스 스키마

### 3.1 데이터베이스 필드 정의

| 필드명 | Notion 타입 | 용도 | 필수 여부 | 비고 |
|--------|-------------|------|-----------|------|
| Title | title | 글 제목 | 필수 | URL slug 생성에도 활용 |
| Category | select | 글의 주제 분류 | 필수 | Next.js / TypeScript / DevOps 등 |
| Tags | multi_select | 세부 태그 | 선택 | 복수 선택 가능 |
| Published | date | 발행일 | 필수 | 목록 정렬 기준 |
| Status | select | 발행 상태 관리 | 필수 | "초안" 또는 "발행됨" |
| Content | page content | 글 본문 | 필수 | Notion 페이지 블록으로 관리 |

### 3.2 Status 필드 허용값

| 값 | 설명 | 블로그 노출 |
|----|------|------------|
| 초안 | 작성 중인 글 | 비공개 |
| 발행됨 | 공개 완료된 글 | 공개 |

### 3.3 Category 권장 값 예시

- Next.js
- TypeScript
- React
- DevOps
- Algorithm
- etc.

### 3.4 API 응답 구조 예시

```typescript
// Notion 데이터베이스 쿼리 결과에서 파싱할 구조
interface BlogPost {
  id: string;          // Notion 페이지 ID (slug로 활용)
  title: string;       // Title 필드
  category: string;    // Category select 값
  tags: string[];      // Tags multi_select 값 배열
  published: string;   // Published date ISO 문자열
  status: string;      // Status select 값
}
```

---

## 4. 주요 기능 요구사항

### 4.1 글 목록 조회

- Notion 데이터베이스에서 Status가 "발행됨"인 글만 조회한다
- Published 날짜 기준 내림차순(최신순)으로 정렬한다
- 각 목록 항목에 제목, 카테고리, 태그, 발행일을 표시한다
- 홈 페이지에서는 최근 글을 우선 표시한다

### 4.2 글 상세 페이지

- Notion 페이지의 블록 콘텐츠(본문)를 파싱하여 렌더링한다
- 지원 블록 타입: paragraph, heading_1/2/3, bulleted_list_item, numbered_list_item, code, image, quote, divider
- 코드 블록은 언어별 구문 강조(syntax highlighting) 적용
- 글 메타 정보(제목, 카테고리, 태그, 발행일)를 상단에 표시한다

### 4.3 카테고리별 필터링

- `/category/[name]` 경로에서 특정 카테고리의 글만 모아 표시한다
- Notion API 필터에서 Category select 값으로 필터링한다
- 카테고리 목록은 데이터베이스 조회 결과에서 동적으로 생성한다

### 4.4 검색 기능

- 제목 기반 텍스트 검색을 지원한다
- Notion API의 `filter.or` 조합 또는 클라이언트사이드 필터링으로 구현한다
- 검색어 입력 시 실시간으로 결과를 갱신한다 (debounce 적용)

### 4.5 반응형 디자인

- 모바일(375px), 태블릿(768px), 데스크톱(1280px) 3개 브레이크포인트 지원
- Tailwind CSS의 반응형 유틸리티 클래스를 활용한다
- 모바일 우선(Mobile First) 설계 원칙을 적용한다

---

## 5. Notion API 통합 설계

### 5.1 인증 방식

Notion Integration을 생성하여 API 키를 발급받고, 해당 Integration을 데이터베이스 페이지에 연결한다. API 키는 서버사이드 환경변수로만 관리하며 클라이언트에 절대 노출하지 않는다.

```
Notion Integration 생성 → API 키 발급 → 데이터베이스에 Integration 연결 → 환경변수 등록
```

### 5.2 환경변수 목록

| 변수명 | 설명 | 예시 | 공개 여부 |
|--------|------|------|-----------|
| NOTION_API_KEY | Notion Integration Secret | secret_xxxx | 비공개 (서버만) |
| NOTION_DATABASE_ID | 블로그 데이터베이스 ID | xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx | 비공개 (서버만) |

`.env.local` 파일에 설정하며, `.gitignore`에 반드시 포함한다.

### 5.3 클라이언트 초기화

```typescript
// lib/notion.ts
import { Client } from '@notionhq/client';

// 노션 클라이언트 싱글톤 - 서버사이드에서만 호출됨
export const notion = new Client({
  auth: process.env.NOTION_API_KEY,
});

export const DATABASE_ID = process.env.NOTION_DATABASE_ID!;
```

### 5.4 쿼리 패턴

**발행된 글 목록 조회**

```typescript
// Status가 "발행됨"인 글만, Published 날짜 내림차순 정렬
await notion.databases.query({
  database_id: DATABASE_ID,
  filter: {
    property: 'Status',
    select: { equals: '발행됨' },
  },
  sorts: [
    { property: 'Published', direction: 'descending' },
  ],
});
```

**카테고리 필터링**

```typescript
// Status + Category 복합 필터
await notion.databases.query({
  database_id: DATABASE_ID,
  filter: {
    and: [
      { property: 'Status', select: { equals: '발행됨' } },
      { property: 'Category', select: { equals: categoryName } },
    ],
  },
  sorts: [{ property: 'Published', direction: 'descending' }],
});
```

**단일 글 조회 (페이지 블록)**

```typescript
// 페이지 메타 정보
await notion.pages.retrieve({ page_id: pageId });

// 페이지 본문 블록
await notion.blocks.children.list({ block_id: pageId });
```

### 5.5 레이트 리밋 대응 (3 req/s)

Notion API는 초당 3회 요청 제한이 있다. 다음 전략으로 대응한다.

| 전략 | 설명 |
|------|------|
| ISR 캐싱 | 페이지를 정적으로 생성하고, `revalidate` 주기로 재생성 (API 호출 횟수 최소화) |
| 빌드 타임 생성 | `generateStaticParams`로 모든 글 페이지를 빌드 시점에 생성 |
| 페이지네이션 | `start_cursor`를 활용한 커서 기반 페이지네이션으로 대량 조회 분산 |
| 에러 재시도 | 429 응답 수신 시 지수 백오프(exponential backoff) 적용 후 재시도 |

### 5.6 데이터 파싱 유틸리티

```typescript
// lib/notion-parsers.ts

// title 타입 프로퍼티에서 텍스트 추출
export const getTitleValue = (title: any[]): string =>
  title.map((item) => item.plain_text).join('');

// rich_text 타입 프로퍼티에서 텍스트 추출
export const getRichTextValue = (richText: any[]): string =>
  richText.map((item) => item.plain_text).join('');

// select 타입 프로퍼티에서 값 추출
export const getSelectValue = (select: any): string =>
  select?.name ?? '';

// multi_select 타입 프로퍼티에서 값 배열 추출
export const getMultiSelectValues = (multiSelect: any[]): string[] =>
  multiSelect.map((item) => item.name);

// date 타입 프로퍼티에서 시작일 추출
export const getDateValue = (date: any): string =>
  date?.start ?? '';
```

---

## 6. 화면 구성 및 라우팅

### 6.1 라우팅 구조

```
/                       → 홈 (최근 글 목록)
/posts/[id]             → 글 상세 페이지
/category/[name]        → 카테고리별 글 목록
```

### 6.2 홈 페이지 (`/`)

**역할**: 블로그 진입점. 최근 발행된 글 목록을 카드 형태로 표시한다.

**포함 요소**:
- 블로그 헤더 (제목, 간단한 소개)
- 카테고리 네비게이션 바
- 글 카드 목록 (제목, 카테고리, 태그, 발행일, 요약)
- 검색 입력 필드

**데이터 페칭**: 서버 컴포넌트에서 Notion API 호출. `revalidate: 3600` (1시간 ISR)

### 6.3 글 상세 페이지 (`/posts/[id]`)

**역할**: 개별 블로그 글의 전체 내용을 표시한다.

**포함 요소**:
- 글 제목 (H1)
- 메타 정보 (카테고리, 태그, 발행일)
- 본문 (Notion 블록 렌더링)
- 이전글 / 다음글 네비게이션
- 목록으로 돌아가기 링크

**URL 파라미터**: `[id]` = Notion 페이지 ID

**정적 생성**: `generateStaticParams`로 빌드 시 모든 발행된 글의 경로를 미리 생성한다.

**데이터 페칭**:
- `notion.pages.retrieve()`: 제목, 카테고리 등 메타 정보
- `notion.blocks.children.list()`: 본문 블록

### 6.4 카테고리 페이지 (`/category/[name]`)

**역할**: 특정 카테고리에 속한 글만 필터링하여 표시한다.

**포함 요소**:
- 카테고리명 헤더
- 해당 카테고리 글 카드 목록
- 전체 글 목록으로 돌아가기 링크

**URL 파라미터**: `[name]` = 카테고리 select 값 (예: `Next.js`, `TypeScript`)

**정적 생성**: `generateStaticParams`로 존재하는 모든 카테고리 경로를 빌드 시 생성한다.

### 6.5 공통 레이아웃 컴포넌트

| 컴포넌트 | 설명 |
|----------|------|
| Header | 블로그 타이틀, 홈 링크 |
| Footer | 저작권 정보 |
| CategoryNav | 카테고리 필터 네비게이션 |
| PostCard | 목록에서 사용하는 글 카드 |
| NotionRenderer | Notion 블록을 React 컴포넌트로 렌더링 |

---

## 7. MVP 범위

### 7.1 MVP 포함 항목

| 기능 | 설명 |
|------|------|
| Notion API 연동 | @notionhq/client를 활용한 데이터베이스 조회 및 페이지 블록 파싱 |
| 글 목록 페이지 | 발행된 글 전체 목록 (홈 페이지) |
| 글 상세 페이지 | Notion 본문 블록 렌더링 |
| 카테고리 필터링 | 카테고리별 글 목록 페이지 |
| 기본 스타일링 | Tailwind CSS + shadcn/ui 컴포넌트 |
| 반응형 디자인 | 모바일 / 태블릿 / 데스크톱 대응 |
| ISR 캐싱 | 1시간 간격 페이지 재생성 |
| SEO 기본 설정 | 페이지별 title, description 메타 태그 |

### 7.2 MVP 제외 항목 (추후 개발)

| 기능 | 제외 이유 |
|------|-----------|
| 댓글 기능 | 별도 서비스(Giscus 등) 연동 필요, 초기 범위 초과 |
| 다크 모드 | 기본 기능 안정화 후 추가 |
| RSS 피드 | 독자 기반 확보 후 필요성 평가 |
| 글 내 전체 텍스트 검색 | Notion API 검색 API 별도 설계 필요 |
| 조회수 카운터 | 별도 데이터베이스 필요 |
| 뉴스레터 구독 | 서드파티 이메일 서비스 연동 필요 |
| 태그별 필터 페이지 | 카테고리 필터 안정화 후 확장 |

---

## 8. 구현 단계별 계획

### 8.1 1단계: 환경 설정 (예상 소요: 0.5일)

- [ ] Notion Integration 생성 및 API 키 발급
- [ ] Notion 데이터베이스 생성 (Title, Category, Tags, Published, Status 필드)
- [ ] 데이터베이스에 Integration 연결 (Share 설정)
- [ ] `.env.local` 파일에 `NOTION_API_KEY`, `NOTION_DATABASE_ID` 등록
- [ ] `@notionhq/client` 패키지 설치
- [ ] `lib/notion.ts` 클라이언트 초기화 모듈 작성

### 8.2 2단계: 데이터 레이어 구현 (예상 소요: 1일)

- [ ] TypeScript 인터페이스 정의 (`types/notion.ts`)
- [ ] Notion 프로퍼티 파싱 유틸리티 작성 (`lib/notion-parsers.ts`)
- [ ] 글 목록 조회 함수 구현 (`lib/blog.ts` - `getAllPosts`)
- [ ] 단일 글 조회 함수 구현 (`lib/blog.ts` - `getPostById`)
- [ ] 카테고리 목록 조회 함수 구현 (`lib/blog.ts` - `getCategories`)
- [ ] Notion 블록 파싱 함수 구현 (`lib/notion-blocks.ts`)

### 8.3 3단계: 글 목록 페이지 구현 (예상 소요: 1일)

- [ ] `app/page.tsx` - 홈 페이지 서버 컴포넌트
- [ ] `components/PostCard.tsx` - 글 카드 컴포넌트
- [ ] `components/CategoryNav.tsx` - 카테고리 네비게이션
- [ ] `components/Header.tsx` / `components/Footer.tsx`
- [ ] `app/layout.tsx` - 공통 레이아웃

### 8.4 4단계: 글 상세 페이지 구현 (예상 소요: 1.5일)

- [ ] `app/posts/[id]/page.tsx` - 상세 페이지 서버 컴포넌트
- [ ] `generateStaticParams` 구현
- [ ] `components/NotionRenderer.tsx` - 블록 타입별 렌더링 컴포넌트
  - paragraph, heading_1/2/3
  - bulleted_list_item, numbered_list_item
  - code (구문 강조 라이브러리 연동)
  - image, quote, divider
- [ ] 메타 정보 섹션 컴포넌트

### 8.5 5단계: 카테고리 페이지 구현 (예상 소요: 0.5일)

- [ ] `app/category/[name]/page.tsx` - 카테고리 페이지
- [ ] `generateStaticParams` 구현 (카테고리별)

### 8.6 6단계: 스타일링 및 최적화 (예상 소요: 1일)

- [ ] shadcn/ui 컴포넌트 추가 적용 (Badge, Card 등)
- [ ] 반응형 레이아웃 검증 (모바일 / 태블릿 / 데스크톱)
- [ ] SEO 메타 태그 적용 (`generateMetadata`)
- [ ] ISR revalidate 설정 확인
- [ ] Vercel 배포 및 환경변수 등록

---

## 9. 성능 및 최적화 전략

### 9.1 ISR(Incremental Static Regeneration) 캐싱

Next.js 15의 `fetch` 캐싱 또는 `revalidate` 옵션을 활용하여 Notion API 호출 횟수를 최소화한다.

```typescript
// 서버 컴포넌트에서 revalidate 적용 예시
export const revalidate = 3600; // 1시간마다 재검증

// 또는 fetch 옵션으로 적용
const res = await fetch(url, { next: { revalidate: 3600 } });
```

| 페이지 | revalidate 주기 | 이유 |
|--------|-----------------|------|
| 홈 (글 목록) | 1시간 | 새 글 발행 빈도에 따라 조정 |
| 글 상세 | 24시간 | 발행 후 수정 빈도 낮음 |
| 카테고리 | 1시간 | 목록 페이지와 동일한 기준 |

### 9.2 서버 컴포넌트 활용

모든 Notion API 호출은 React 서버 컴포넌트(RSC) 내에서 수행한다. 클라이언트에 JavaScript 번들을 전송하지 않아 초기 로딩 성능이 향상된다.

```
서버 컴포넌트 (Notion API 호출, 데이터 페칭)
  └── 클라이언트 컴포넌트 (검색 입력, 인터랙션 UI만)
```

### 9.3 정적 경로 사전 생성

`generateStaticParams`를 활용하여 빌드 시점에 모든 글과 카테고리 페이지를 정적 HTML로 생성한다. 사용자 요청 시 Notion API를 호출하지 않고 미리 생성된 HTML을 즉시 반환한다.

### 9.4 이미지 최적화

- Notion 이미지 블록의 URL을 `next/image`로 래핑하여 자동 최적화 적용
- `next.config.ts`에 Notion 이미지 도메인 허용 설정 추가

```typescript
// next.config.ts
images: {
  domains: ['prod-files-secure.s3.us-west-2.amazonaws.com'],
}
```

---

## 10. 비기능 요구사항

### 10.1 보안

| 항목 | 요구사항 |
|------|----------|
| API 키 관리 | `NOTION_API_KEY`는 서버사이드 환경변수로만 사용. `NEXT_PUBLIC_` 접두어 절대 사용 금지 |
| 환경변수 파일 | `.env.local`은 `.gitignore`에 반드시 포함 |
| Vercel 배포 | Vercel 환경변수 설정에서 API 키 등록. 소스코드에 하드코딩 금지 |
| 입력값 검증 | 동적 라우트 파라미터(`[id]`, `[name]`)의 유효성을 Notion API 호출 전 검증 |

### 10.2 SEO

| 항목 | 구현 방법 |
|------|-----------|
| 페이지 제목 | `generateMetadata`로 각 페이지에 고유한 title 설정 |
| 메타 description | 글 요약 또는 첫 문단 텍스트 자동 추출 |
| Open Graph | og:title, og:description, og:image 메타 태그 설정 |
| 시맨틱 HTML | 적절한 heading 계층(H1 → H2 → H3) 유지 |
| Sitemap | `app/sitemap.ts`로 동적 사이트맵 생성 |
| robots.txt | `app/robots.ts`로 검색 엔진 크롤링 허용 설정 |

### 10.3 접근성

| 항목 | 요구사항 |
|------|----------|
| 색상 대비 | WCAG AA 기준 (텍스트 4.5:1, 대형 텍스트 3:1) 이상 |
| 키보드 네비게이션 | 모든 인터랙티브 요소를 키보드로 접근 가능 |
| 스크린 리더 | `aria-label`, `alt` 속성 누락 없이 적용 |
| shadcn/ui | Radix UI 기반으로 접근성 기본 준수 |
| 포커스 표시 | 포커스 링 제거 금지, 명확한 포커스 인디케이터 유지 |

### 10.4 브라우저 지원

- Chrome 최신 2개 버전
- Safari 최신 2개 버전
- Firefox 최신 2개 버전
- 모바일 Safari (iOS 16+)
- 모바일 Chrome (Android 12+)

### 10.5 성능 기준 목표

| 지표 | 목표값 |
|------|--------|
| LCP (Largest Contentful Paint) | 2.5초 이하 |
| FID (First Input Delay) | 100ms 이하 |
| CLS (Cumulative Layout Shift) | 0.1 이하 |
| Lighthouse Performance Score | 90점 이상 |
