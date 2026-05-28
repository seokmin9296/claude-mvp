# PRD (Product Requirements Document)

## Notion 기반 Headless CMS 웹 서비스

---

## 1. 프로젝트 개요

### 1.1 목적

Notion을 Headless CMS로 활용하여 콘텐츠를 관리하고, 웹사이트에 실시간 반영하는 웹 서비스를 구축한다. 별도의 관리자 CMS를 개발하지 않고 Notion을 콘텐츠 관리 도구로 활용함으로써 운영 효율성과 유지보수 편의성을 극대화한다.

### 1.2 배경

- 콘텐츠 관리를 위한 별도 CMS 개발 비용 및 시간 절감 필요
- 운영자가 익숙한 도구(Notion)를 통한 콘텐츠 편집 환경 제공
- 빠른 프로토타이핑 및 서비스 출시 요구

### 1.3 목표

| 목표               | 지표                             |
| ------------------ | -------------------------------- |
| Notion 연동 안정성 | API 오류율 1% 미만               |
| 페이지 로딩 속도   | LCP 2.5초 이하                   |
| SEO 성능           | Lighthouse SEO 점수 90 이상      |
| 반응형 지원        | 모바일/태블릿/데스크탑 전 해상도 |

---

## 2. 사용자 및 이해관계자

### 2.1 사용자 유형

| 유형                 | 설명                                     |
| -------------------- | ---------------------------------------- |
| 운영자(Admin)        | Notion에서 콘텐츠를 작성·관리하는 담당자 |
| 일반 사용자(Visitor) | 웹사이트에서 콘텐츠를 열람하는 방문자    |

### 2.2 사용자 시나리오

**운영자:**

1. Notion Database에서 게시글 작성
2. status 필드를 `published`로 변경
3. 웹사이트에 자동 반영 확인

**일반 사용자:**

1. 메인 페이지에서 최신 콘텐츠 확인
2. 카테고리 또는 태그로 콘텐츠 탐색
3. 게시글 상세 페이지에서 본문 열람
4. 관련 게시글로 이동

---

## 3. 기능 요구사항

### 3.1 MVP 필수 기능

#### F-01. Notion 데이터 연동

- Notion API를 통해 Database 조회
- `status: published` 게시글만 웹에 노출
- 데이터 타입 검증 (Zod)

#### F-02. 게시글 목록 조회

- 카드형 리스트 UI
- 썸네일, 제목, 요약, 카테고리, 태그, 발행일 표시
- 카테고리 필터링
- 태그 필터링
- 정렬 (최신순, 오래된순)
- 페이지네이션 또는 무한 스크롤

#### F-03. 게시글 상세 조회

- slug 기반 URL 라우팅 (`/posts/[slug]`)
- Notion Page Content 렌더링 (블록 단위)
- 커버 이미지 표시
- 목차(Table of Contents) 자동 생성
- 태그 표시
- 관련 게시글 추천 (동일 카테고리 기준)
- SNS 공유 버튼

#### F-04. 메인 페이지

- 최신 게시글 목록 (최대 6개)
- `featured: true` 추천 콘텐츠 섹션
- 카테고리 섹션
- 검색 입력 영역

#### F-05. 카테고리 페이지

- 카테고리별 게시글 목록
- URL: `/categories/[slug]`

#### F-06. 검색 기능

- 키워드 기반 전문 검색
- 검색 결과 페이지 (`/search?q=키워드`)
- 제목, 요약, 태그 기준 검색

#### F-07. SEO

- 페이지별 메타데이터 자동 생성
- seo_title, seo_description 필드 활용
- Open Graph 태그 생성
- Twitter Card 지원
- 구조화 데이터(JSON-LD) 삽입

#### F-08. 성능 최적화

- ISR(Incremental Static Regeneration) 적용
- Next.js Image 컴포넌트로 이미지 최적화
- Skeleton UI (로딩 상태)
- 에러 바운더리 처리

### 3.2 MVP 제외 기능 (선택 구현)

| 기능                                     | 우선순위 |
| ---------------------------------------- | -------- |
| 댓글 시스템                              | 낮음     |
| 회원가입 / 로그인                        | 낮음     |
| 다국어 지원                              | 낮음     |
| 조회수 및 통계                           | 중간     |
| 관리자 대시보드 (캐시 갱신, 동기화 확인) | 중간     |
| AI 요약 기능                             | 낮음     |
| Redis 캐싱                               | 중간     |

---

## 4. Notion Database 스키마

### 4.1 Posts (필수)

| 필드명          | Notion 타입      | 설명                              |
| --------------- | ---------------- | --------------------------------- |
| title           | Title            | 게시글 제목                       |
| slug            | Text             | URL 슬러그 (고유값)               |
| status          | Select           | `draft` / `published`             |
| category        | Select           | 카테고리 분류                     |
| tags            | Multi-select     | 태그 목록                         |
| summary         | Text             | 요약 (리스트 카드용)              |
| thumbnail       | Files & Media    | 썸네일 이미지                     |
| cover_image     | Files & Media    | 상세 커버 이미지                  |
| content         | Page Content     | 본문 (Notion 블록)                |
| published_at    | Date             | 발행일                            |
| updated_at      | Last Edited Time | 최종 수정일 (자동)                |
| author          | Person / Text    | 작성자                            |
| featured        | Checkbox         | 추천 콘텐츠 여부                  |
| seo_title       | Text             | SEO 제목 (미입력 시 title 사용)   |
| seo_description | Text             | SEO 설명 (미입력 시 summary 사용) |

### 4.2 Categories (선택)

| 필드명      | 타입  | 설명          |
| ----------- | ----- | ------------- |
| name        | Title | 카테고리명    |
| slug        | Text  | URL 슬러그    |
| description | Text  | 카테고리 설명 |

### 4.3 Authors (선택)

| 필드명        | 타입          | 설명          |
| ------------- | ------------- | ------------- |
| name          | Title         | 작성자명      |
| profile_image | Files & Media | 프로필 이미지 |
| bio           | Text          | 소개글        |
| social_links  | Text          | SNS 링크      |

---

## 5. 화면 구성

### 5.1 페이지 목록

| 경로                 | 페이지명        | 설명                          |
| -------------------- | --------------- | ----------------------------- |
| `/`                  | 메인 페이지     | 최신글, 추천 콘텐츠, 카테고리 |
| `/posts`             | 게시글 목록     | 카드형 리스트, 필터, 정렬     |
| `/posts/[slug]`      | 게시글 상세     | 본문, TOC, 관련글             |
| `/categories/[slug]` | 카테고리 페이지 | 카테고리별 게시글             |
| `/search`            | 검색 페이지     | 키워드 검색 결과              |

### 5.2 공통 컴포넌트

- **Navbar**: 로고, 네비게이션 메뉴, 검색 아이콘
- **Footer**: 저작권, 링크
- **PostCard**: 썸네일, 제목, 요약, 카테고리, 태그, 날짜
- **TagBadge**: 태그 뱃지
- **CategoryBadge**: 카테고리 뱃지
- **Skeleton**: 로딩 상태 UI
- **Pagination**: 페이지 이동 컨트롤

---

## 6. 기술 스택

### 6.1 프론트엔드

| 기술         | 버전 | 용도                    |
| ------------ | ---- | ----------------------- |
| Next.js      | 15   | 프레임워크 (App Router) |
| TypeScript   | 5.x  | 정적 타입               |
| Tailwind CSS | 4.x  | 스타일링                |
| shadcn/ui    | 최신 | UI 컴포넌트             |
| Zod          | 3.x  | 데이터 검증             |
| React Query  | 5.x  | 서버 상태 관리          |

### 6.2 백엔드 / API

| 기술                  | 용도           |
| --------------------- | -------------- |
| Next.js Route Handler | API 엔드포인트 |
| @notionhq/client      | Notion API SDK |

### 6.3 배포

| 서비스     | 용도             |
| ---------- | ---------------- |
| Vercel     | 메인 배포 플랫폼 |
| Cloudflare | CDN (선택)       |

---

## 7. API 설계

### 7.1 내부 Route Handler

| 엔드포인트                 | 메서드 | 설명               |
| -------------------------- | ------ | ------------------ |
| `/api/posts`               | GET    | 게시글 목록 조회   |
| `/api/posts/[slug]`        | GET    | 게시글 단건 조회   |
| `/api/posts/[slug]/blocks` | GET    | 게시글 블록 조회   |
| `/api/categories`          | GET    | 카테고리 목록 조회 |
| `/api/search`              | GET    | 게시글 검색        |

### 7.2 주요 쿼리 파라미터

| 파라미터   | 설명             | 예시             |
| ---------- | ---------------- | ---------------- |
| `category` | 카테고리 필터    | `?category=tech` |
| `tag`      | 태그 필터        | `?tag=next.js`   |
| `q`        | 검색 키워드      | `?q=react`       |
| `page`     | 페이지 번호      | `?page=2`        |
| `limit`    | 페이지당 항목 수 | `?limit=12`      |
| `sort`     | 정렬 기준        | `?sort=latest`   |

---

## 8. 구현 단계 및 일정

### 8.1 단계별 구현 계획

#### 1단계 — 프로젝트 초기 세팅

- [ ] Next.js 15 프로젝트 생성
- [ ] Tailwind CSS 및 shadcn/ui 세팅
- [ ] 환경 변수 구성 (`.env.local`)
- [ ] Notion API 연결 테스트
- **검증:** `npm run dev` 정상 실행, Notion API 응답 확인

#### 2단계 — Notion 데이터 연동

- [ ] Database 조회 함수 구현
- [ ] 데이터 타입 정의 (TypeScript + Zod)
- [ ] slug 기반 단건 조회 구현
- [ ] API Route Handler 작성
- **검증:** `/api/posts` 응답 데이터 정상 확인

#### 3단계 — 게시글 렌더링

- [ ] 게시글 목록 페이지 구현
- [ ] 게시글 상세 페이지 구현
- [ ] Notion 블록 렌더링 컴포넌트 구현
- [ ] 이미지, 코드, 테이블 등 블록 타입별 처리
- **검증:** 실제 Notion 게시글 렌더링 확인

#### 4단계 — SEO 및 성능 최적화

- [ ] 페이지별 generateMetadata 구현
- [ ] ISR revalidate 설정
- [ ] Open Graph 이미지 생성 (선택)
- [ ] 구조화 데이터 삽입
- **검증:** Lighthouse SEO 점수 90 이상

#### 5단계 — UI/UX 개선

- [ ] 반응형 디자인 완성
- [ ] Skeleton UI 적용
- [ ] 에러 페이지 구현 (404, 500)
- [ ] 로딩 상태 처리
- **검증:** 전 해상도 레이아웃 정상 확인

#### 6단계 — 배포 및 운영

- [ ] Vercel 배포
- [ ] 도메인 연결
- [ ] 환경 변수 운영 구성
- [ ] 모니터링 및 로그 확인
- **검증:** 프로덕션 URL 접근 정상 확인

#### 7단계 — 확장 기능 (선택)

- [ ] 검색 고도화
- [ ] 댓글 시스템
- [ ] 관리자 기능
- [ ] 다국어 지원
- [ ] AI 요약 기능

---

## 9. 환경 변수

```env
# Notion API
NOTION_API_KEY=secret_xxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxxxxxxxxxx

# 선택 (캐싱)
REDIS_URL=redis://localhost:6379

# 선택 (사이트 정보)
NEXT_PUBLIC_SITE_URL=https://your-domain.com
NEXT_PUBLIC_SITE_NAME=사이트명
```

---

## 10. 비기능 요구사항

| 항목     | 요구사항                                          |
| -------- | ------------------------------------------------- |
| 성능     | LCP 2.5초 이하, FCP 1.8초 이하                    |
| 가용성   | 99.9% 업타임 (Vercel 기준)                        |
| 보안     | Notion API Key 서버 사이드 전용, 환경 변수로 관리 |
| 유지보수 | 컴포넌트 단위 분리, 타입 안전성 확보              |
| 접근성   | WCAG 2.1 AA 기준 준수                             |

---

## 11. 제약 사항

- Notion API Rate Limit: 초당 3회 요청 제한 → ISR 및 캐싱으로 대응
- Notion 무료 플랜: API 사용 가능 (Integration 등록 필요)
- 이미지: Notion 제공 이미지 URL은 만료됨 → `next/image` 프록시 처리 또는 외부 스토리지 이관 고려
- 실시간 반영: ISR 기준 revalidate 주기만큼 지연 발생 (기본 60초)

---

_문서 버전: v1.0_
_작성일: 2026-05-28_
