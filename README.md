# Notion Headless CMS 웹 서비스

Notion을 Headless CMS로 활용하여 콘텐츠를 관리하고, Next.js 웹사이트에 실시간 반영하는 프로젝트입니다.
별도의 관리자 CMS 없이 Notion Database만으로 게시글·문서·공지 등을 운영합니다.

## 기술 스택

- **Next.js 15** (App Router) — 프레임워크
- **TypeScript** — 타입 안전성
- **Tailwind CSS** — 스타일링
- **shadcn/ui** — UI 컴포넌트
- **Notion API SDK** — 콘텐츠 연동
- **Zod** — 데이터 검증
- **Jest** — 테스트

## 주요 기능

- Notion Database 기반 게시글 CRUD 연동
- slug 기반 동적 라우팅
- published 상태 기반 콘텐츠 공개 관리
- 카테고리 및 태그 필터링
- 키워드 검색
- SEO 메타데이터 자동 생성 (Open Graph 포함)
- ISR(Incremental Static Regeneration) 캐싱
- 반응형 UI

## 프로젝트 구조

```
src/
├── app/
│   ├── layout.tsx              # 루트 레이아웃
│   ├── page.tsx                # 메인 페이지
│   ├── posts/
│   │   ├── page.tsx            # 게시글 목록
│   │   └── [slug]/page.tsx     # 게시글 상세
│   ├── categories/
│   │   └── [slug]/page.tsx     # 카테고리별 목록
│   └── search/page.tsx         # 검색 결과
├── components/
│   ├── ui/                     # shadcn/ui 기반 컴포넌트
│   ├── post/                   # 게시글 관련 컴포넌트
│   └── notion/                 # Notion 블록 렌더링 컴포넌트
├── lib/
│   ├── notion.ts               # Notion API 클라이언트
│   ├── posts.ts                # 게시글 데이터 처리
│   └── utils.ts                # 공통 유틸리티
└── types/
    └── notion.ts               # Notion 데이터 타입 정의
```

## 시작하기

### 필수 사항

- Node.js 18.x 이상
- Notion Integration 및 Database 설정 ([가이드 참고](https://developers.notion.com/docs/getting-started))

### 환경 변수 설정

`.env.local` 파일을 생성하고 아래 값을 입력합니다:

```env
NOTION_API_KEY=secret_xxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxxxxxxxxxx
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_SITE_NAME=내 사이트명
```

### 설치 및 실행

```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm run dev
```

[http://localhost:3000](http://localhost:3000)에서 확인할 수 있습니다.

## 명령어

```bash
# 개발 서버 시작
npm run dev

# 프로덕션 빌드
npm run build

# 프로덕션 서버 실행
npm start

# 린팅
npm run lint

# 테스트
npm test

# 테스트 감시 모드
npm run test:watch
```

## Notion Database 스키마

`Posts` Database에 아래 필드를 구성합니다:

| 필드명 | 타입 | 설명 |
|--------|------|------|
| title | Title | 게시글 제목 |
| slug | Text | URL 슬러그 (고유값) |
| status | Select | `draft` / `published` |
| category | Select | 카테고리 |
| tags | Multi-select | 태그 목록 |
| summary | Text | 요약 |
| thumbnail | Files & Media | 썸네일 이미지 |
| cover_image | Files & Media | 커버 이미지 |
| published_at | Date | 발행일 |
| featured | Checkbox | 추천 콘텐츠 여부 |
| seo_title | Text | SEO 제목 |
| seo_description | Text | SEO 설명 |

## 배포

Vercel을 통한 배포를 권장합니다:

```bash
# Vercel CLI 설치
npm i -g vercel

# 배포
vercel
```

환경 변수는 Vercel 대시보드 → Settings → Environment Variables에서 설정합니다.

## 관련 문서

- [PRD.md](./PRD.md) — 상세 기획 문서
- [Next.js 공식 문서](https://nextjs.org/docs)
- [Notion API 문서](https://developers.notion.com)
- [Tailwind CSS 문서](https://tailwindcss.com/docs)
- [shadcn/ui 문서](https://ui.shadcn.com)

## 라이선스

MIT License
