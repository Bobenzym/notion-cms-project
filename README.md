# notion-cms-project

Notion을 CMS로 활용하는 개인 개발 블로그 · Next.js 16 App Router + shadcn/ui + Tailwind CSS v4

[![Next.js](https://img.shields.io/badge/Next.js-16.1.6-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19.2.3-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-latest-000000?logo=shadcnui&logoColor=white)](https://ui.shadcn.com)

[![Repository](https://img.shields.io/badge/GitHub-notion--cms--project-181717?logo=github&logoColor=white)](https://github.com/Bobenzym/notion-cms-project)
[![Last commit](https://img.shields.io/github/last-commit/Bobenzym/notion-cms-project?logo=github)](https://github.com/Bobenzym/notion-cms-project/commits/main)
[![Top language](https://img.shields.io/github/languages/top/Bobenzym/notion-cms-project?logo=github)](https://github.com/Bobenzym/notion-cms-project)

**저장소**: https://github.com/Bobenzym/notion-cms-project

## 소개

**Notion에서 글을 작성하고 상태를 `발행됨`으로 바꾸면, 코드 배포 없이 블로그에 반영되는** 개인 기술 블로그를 만드는 프로젝트입니다.

Notion을 CMS로 쓰면 새로 익힐 에디터가 없고, 모바일에서도 글을 쓸 수 있으며, 초안 관리·이미지 업로드·버전 히스토리를 Notion이 대신 처리합니다. 직접 만들어야 하는 것은 읽기 전용 렌더링 레이어뿐입니다.

현재 저장소는 **블로그 구현의 토대가 되는 Next.js 16 스타터킷 상태**입니다. UI 컴포넌트, 커스텀 훅, 공통 타입, 다크모드가 미리 구성되어 있고, 여기에 Notion 연동 레이어를 얹는 방식으로 진행합니다.

애플리케이션 내부에서 사용하는 표시 이름은 `NextKit`이며 `src/lib/constants.ts`의 `APP_NAME`에서 관리합니다.

## 프로젝트 방향

요구사항은 [docs/PRD.md](docs/PRD.md)에 정리되어 있습니다. 아래는 요약입니다.

### 진행 상태

| 단계 | 상태 |
| --- | --- |
| 요구사항 정의 (PRD) | ✅ 완료 |
| Notion API 패키지 설치 및 환경 설정 | ⬜ 예정 |
| Notion 데이터베이스 생성 및 API 키 설정 | ⬜ 예정 |
| 글 목록 페이지 구현 | ⬜ 예정 |
| 글 상세 페이지 구현 | ⬜ 예정 |
| 스타일링 및 최적화 | ⬜ 예정 |

> 아래 "스크린샷"부터 이어지는 내용은 **현재 저장소에 실제로 구현되어 있는 스타터킷**에 대한 설명입니다. 블로그 기능은 아직 구현되지 않았습니다.

### 계획된 기능

| 구분 | 기능 |
| --- | --- |
| MVP | Notion API 연동, 글 목록(홈), 글 상세 페이지, 반응형 디자인, 기본 스타일링 |
| 이후 | 카테고리별 필터링, 검색 |

### 계획된 라우트

| 경로 | 화면 | 범위 |
| --- | --- | --- |
| `/` | 최근 글 목록 (기존 스타터킷 랜딩 대체) | MVP |
| `/blog/[slug]` | 글 상세 | MVP |
| `/category/[category]` | 카테고리별 글 목록 | 이후 |

### Notion 데이터베이스 스키마

| 속성 | 타입 | 용도 |
| --- | --- | --- |
| `Title` | title | 글 제목 |
| `Slug` | rich_text | 상세 페이지 URL 경로 |
| `Category` | select | 단일 분류 |
| `Tags` | multi_select | 세부 키워드 |
| `Published` | date | 발행일 (목록 정렬 기준) |
| `Status` | select | `초안` / `발행됨` |
| (본문) | page content | 글 본문 |

`Status = 발행됨`이고 `Slug`가 채워진 글만 사이트에 노출됩니다.

## 스크린샷

1280x800 데스크톱 뷰포트에서 촬영한 각 페이지 상단 화면입니다.

<table>
  <tr>
    <td align="center"><strong>홈</strong> <code>/</code></td>
    <td align="center"><strong>컴포넌트</strong> <code>/components</code></td>
  </tr>
  <tr>
    <td><img src="home-desktop.png" alt="홈페이지 화면" width="420"></td>
    <td><img src="components-desktop.png" alt="컴포넌트 페이지 화면" width="420"></td>
  </tr>
  <tr>
    <td align="center"><strong>문서</strong> <code>/docs</code></td>
    <td align="center"><strong>예제</strong> <code>/examples</code></td>
  </tr>
  <tr>
    <td><img src="docs-desktop.png" alt="문서 페이지 화면" width="420"></td>
    <td><img src="examples-desktop.png" alt="예제 페이지 화면" width="420"></td>
  </tr>
</table>

### 반응형 레이아웃

로그인 페이지(`/login`)는 데스크톱에서 인라인 내비게이션, 모바일에서 햄버거 메뉴로 헤더가 전환됩니다.

<table>
  <tr>
    <td align="center"><strong>데스크톱</strong> (1280x800)</td>
    <td align="center"><strong>모바일</strong> (375x667)</td>
  </tr>
  <tr>
    <td><img src="login-desktop.png" alt="로그인 페이지 데스크톱 화면" width="600"></td>
    <td><img src="login-mobile.png" alt="로그인 페이지 모바일 화면" width="220"></td>
  </tr>
</table>

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 프레임워크 | Next.js 16.1.6 (App Router) |
| UI 라이브러리 | React 19.2.3 |
| 언어 | TypeScript 5 |
| 스타일링 | Tailwind CSS v4 (PostCSS 플러그인 방식) |
| 컴포넌트 | shadcn/ui + Radix UI |
| 테마 | next-themes |
| 스타일 변형 관리 | CVA (Class Variance Authority) |
| 아이콘 | Lucide React |
| 토스트 | Sonner |
| CMS | Notion API (`@notionhq/client`) — *미설치, 구현 1단계에서 추가* |
| 배포 | Vercel — *미연결* |

## 시작하기

### 요구 사항

- Node.js 20.9 이상 (Next.js 16 요구 사항)
- npm

### 설치 및 실행

```bash
npm install
npm run dev
```

개발 서버 실행 후 [http://localhost:3000](http://localhost:3000)에서 확인할 수 있습니다.

### 환경 변수

| 변수 | 필수 | 설명 |
| --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | 선택 | 배포 사이트의 절대 주소. 미설정 시 `http://localhost:3000`을 사용합니다. |

`APP_URL`(`src/lib/constants.ts`)이 이 값을 읽어 `metadataBase`와 OpenGraph URL 생성에 사용하므로, 프로덕션 배포 시에는 반드시 설정해야 메타데이터가 올바른 절대 주소로 생성됩니다.

```bash
# .env.local
NEXT_PUBLIC_SITE_URL=https://example.com
```

Notion 연동 구현 시 아래 두 변수가 추가로 필요합니다. **아직 코드에서 사용하지 않습니다.**

| 변수 | 설명 |
| --- | --- |
| `NOTION_TOKEN` | Notion 내부 통합 시크릿. 서버 전용 — `NEXT_PUBLIC_` 접두사를 붙이면 안 됩니다 |
| `NOTION_DATABASE_ID` | 블로그 데이터베이스 ID |

`.gitignore`에 `.env*`가 포함되어 있어 토큰이 커밋될 위험은 없습니다.

### 사용 가능한 명령어

| 명령어 | 설명 |
| --- | --- |
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 프로덕션 빌드 |
| `npm start` | 빌드된 앱 실행 |
| `npm run lint` | ESLint 코드 검사 |

## 프로젝트 구조

```
src/
├── app/                    # Next.js App Router
│   ├── layout.tsx          # 루트 레이아웃 (ThemeProvider, Header, Footer)
│   ├── globals.css         # OKLch 기반 테마 CSS 변수
│   ├── page.tsx            # 홈
│   ├── components/         # /components
│   ├── docs/               # /docs
│   ├── examples/           # /examples
│   └── login/              # /login
├── components/
│   ├── ui/                 # shadcn/ui 컴포넌트 13종
│   ├── layout/             # header.tsx, footer.tsx
│   ├── theme-toggle.tsx    # 다크모드 토글
│   └── index.ts            # 배럴 익스포트
├── hooks/
│   └── index.ts            # 커스텀 훅 6종
└── lib/
    ├── constants.ts        # 앱 전역 상수
    ├── types.ts            # 공통 타입 정의
    └── utils.ts            # cn() 유틸리티
```

## 페이지

| 경로 | 설명 |
| --- | --- |
| `/` | 홈 — 히어로, 주요 기능, 기술 스택 소개 |
| `/components` | 제공 컴포넌트 목록과 사용 예시 |
| `/docs` | 프로젝트 문서 |
| `/examples` | 활용 예제 모음 |
| `/login` | 로그인 화면 (UI 데모, 실제 인증 미연동) |

`/login`은 화면 구현만 되어 있고 제출 시 2초 후 완료 처리하는 데모 동작입니다. 실제 인증 로직은 `src/app/login/page.tsx`의 `handleSubmit`에 연결하면 됩니다.

## 컴포넌트

`src/components/ui/`에 shadcn/ui 컴포넌트 13종이 포함되어 있습니다.

`badge` · `button` · `card` · `dialog` · `dropdown-menu` · `input` · `label` · `separator` · `sheet` · `skeleton` · `sonner` · `textarea` · `tooltip`

레이아웃 컴포넌트(`Header`, `Footer`)와 `ThemeToggle`을 포함해 모두 배럴 파일에서 한 번에 가져올 수 있습니다.

```tsx
import { Button, Card, Header, ThemeToggle } from "@/components";
```

### 컴포넌트 추가

```bash
npx shadcn add [component-name]
```

## 커스텀 훅

`src/hooks/index.ts`에서 제공하는 훅입니다. SSR 환경에서 안전하게 동작하도록 작성되어 있습니다.

| 훅 | 설명 |
| --- | --- |
| `useIsMounted()` | 클라이언트 마운트 여부 반환 — 하이드레이션 불일치 방지 |
| `useLocalStorage(key, initialValue)` | localStorage 연동 상태 관리 (SSR 안전) |
| `useDebounce(value, delay)` | 값 디바운싱 (기본 500ms) |
| `useMediaQuery(query)` | 미디어 쿼리 매칭 결과 반환 (SSR 안전) |
| `useToggle(initialValue)` | boolean 상태 토글 — `{ value, toggle, set }` |
| `useCopyToClipboard(timeout)` | 클립보드 복사 — `{ copied, copy }` (기본 2000ms) |

`useIsMounted`와 `useMediaQuery`는 `useSyncExternalStore`를 사용해 서버 스냅샷과 클라이언트 스냅샷을 분리합니다.

## 공통 타입

`src/lib/types.ts`에서 제네릭 API 타입과 도메인 타입을 제공합니다.

```ts
import type { ApiResponse, PaginatedResponse, AsyncState } from "@/lib/types";
```

- **API**: `ApiResponse<T>`, `PaginatedResponse<T>`, `PaginationInfo`
- **사용자**: `User`, `UserRole`
- **UI**: `NavLink`, `Feature`, `TechStackItem`
- **상태**: `FormState<T>`, `AsyncState<T>`

## 개발 규칙

**클라이언트 컴포넌트** — 인터랙티브 컴포넌트에는 반드시 `"use client"` 지시문을 사용하고, SSR 안전이 필요한 경우 `useIsMounted()`를 활용합니다.

**스타일링** — 클래스명을 조합할 때는 항상 `cn()` 유틸리티(`src/lib/utils.ts`)를 사용합니다. 컴포넌트 변형은 CVA로 정의합니다.

```tsx
import { cn } from "@/lib/utils";

<div className={cn("rounded-md p-4", isActive && "bg-accent")} />
```

**상수 중앙화** — 네비게이션 링크, 앱 이름, 기능 목록 등 전역 값은 모두 `src/lib/constants.ts`에서 관리합니다.

**경로 별칭** — `@/*` → `src/*` (tsconfig.json에 설정)

## 테마

`src/app/globals.css`에서 OKLch 색상 공간 기반 CSS 변수로 라이트/다크 테마를 정의합니다. `ThemeProvider`는 루트 레이아웃에서 `next-themes`로 감싸져 있으며 클래스 기반 다크 모드를 사용합니다.

## Claude Code 개발 환경

이 저장소에는 [Claude Code](https://claude.com/claude-code) 설정이 포함되어 있습니다.

**서브에이전트** (`.claude/agents/`)

| 에이전트 | 역할 |
| --- | --- |
| `auto-test-runner` | 변경 감지 후 관련 테스트 실행 및 실패 분석 |
| `code-reviewer` | 구현 완료 코드에 대한 리뷰 |
| `deploy-helper` | Vercel/PM2/AWS 배포, 헬스체크, 롤백 |

**커스텀 커맨드** (`.claude/commands/`)

`/add-component` · `/new-component` · `/new-page` · `/git:commit`

**MCP 서버** (`.mcp.json`)

`playwright` · `context7` · `sequential-thinking` · `shadcn`

## 문서

| 문서 | 내용 |
| --- | --- |
| [docs/PRD.md](docs/PRD.md) | 제품 요구사항 — 기능 정의, Notion 스키마, 아키텍처, 리스크 |
| [docs/nextjs-app-router.md](docs/nextjs-app-router.md) | App Router 파일 컨벤션, async `params`, 서버 컴포넌트 데이터 페칭 |
| [CLAUDE.md](CLAUDE.md) | 프로젝트 아키텍처 가이드 및 코딩 규칙 |

## 테스트

테스트 프레임워크는 아직 설치되어 있지 않습니다. 자동화 테스트용으로 Playwright MCP 서버가 `.mcp.json`에 설정되어 있습니다.

## 배포

[Vercel](https://vercel.com/new)에 배포하는 것이 가장 간단합니다. 자세한 내용은 [Next.js 배포 문서](https://nextjs.org/docs/app/building-your-application/deploying)를 참고하세요.

## 참고 자료

- [Next.js 문서](https://nextjs.org/docs)
- [shadcn/ui 문서](https://ui.shadcn.com)
- [Tailwind CSS 문서](https://tailwindcss.com/docs)
- [Radix UI 문서](https://www.radix-ui.com)
