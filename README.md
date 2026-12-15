# PageMaker-AI

단일 디자인 페이지(메인, DE, 특화페이지 등)에 대한 AI 활용 툴입니다.

## 스택

| 영역          | 사용                                                     |
| ------------- | -------------------------------------------------------- |
| UI            | React 19                                                 |
| 언어          | TypeScript                                               |
| 번들러        | Vite 8 (`@vitejs/plugin-react`)                          |
| 스타일        | Tailwind CSS 4 (`@tailwindcss/vite`)                     |
| 라우팅        | React Router 7 (`createBrowserRouter`)                   |
| 상태          | Zustand 5 (`buildStore` 헬퍼)                            |
| 테스트        | Vitest 5, Testing Library, jsdom                         |
| 린트          | ESLint 10, typescript-eslint, react-hooks, react-refresh |
| 포맷          | Prettier 3 (`eslint-config-prettier`)                    |
| 패키지 매니저 | pnpm                                                     |
| 폰트          | Pretendard GOV (가변 폰트)                               |

Node.js는 **20.19 이상 20.x**, 또는 **22.12 이상**이 필요합니다. Vite 8 요구 사항이며, 21과 22.0–22.11은 지원하지 않습니다.

## 실행

```bash
git clone https://github.com/kimyang-sun/pagemaker-ai.git
cd pagemaker-ai
pnpm install
pnpm dev
```

개발 서버 주소는 터미널에 출력됩니다. 기본은 `http://localhost:5173`입니다.

## 스크립트

| 명령                | 하는 일                                                          |
| ------------------- | ---------------------------------------------------------------- |
| `pnpm dev`          | 개발 서버를 실행합니다                                           |
| `pnpm build`        | `tsc -b`로 타입 검사 후 프로덕션 빌드합니다. 결과는 `dist`입니다 |
| `pnpm preview`      | 빌드 결과를 로컬에서 확인합니다                                  |
| `pnpm lint`         | ESLint를 실행합니다                                              |
| `pnpm format`       | Prettier로 저장소를 포맷합니다                                   |
| `pnpm format:check` | 포맷이 어긋난 파일이 있는지 확인합니다                           |
| `pnpm test`         | Vitest 워치 모드로 실행합니다                                    |
| `pnpm test:run`     | 테스트를 한 번 실행합니다                                        |

## 폴더 구조

`src`는 FSD 레이어로 나눕니다. 위 레이어는 아래 레이어만 import합니다. 여러 레이어에서 같이 쓰는 코드는 `shared`에 둡니다.

```
src/
├── main.tsx                    엔트리. App을 #root에 마운트
├── vitest.setup.ts             테스트 셋업 (jest-dom)
├── app/                        앱 조립
│   ├── App.tsx                 RouterProvider
│   ├── AppLayout.tsx           공통 레이아웃. Outlet으로 페이지를 렌더
│   ├── router/
│   │   ├── path-config.ts      경로 상수 PATHS
│   │   └── Router.tsx          라우트 정의
│   └── styles/
│       ├── global.css          Tailwind 진입, 폰트 테마, body 기본값
│       ├── variables.css       디자인 토큰 (:root)
│       ├── pretendard-gov.css  Pretendard GOV @font-face
│       └── custom.css          프로젝트 전용 스타일
├── pages/                      URL에 대응하는 페이지
├── widgets/                    페이지를 이루는 독립 블록
├── features/                   사용자 행동 단위 기능
└── shared/
    ├── ui/                     버튼, 인풋 같은 공용 UI
    ├── lib/                    공용 함수, 스토어 헬퍼
    └── assets/icons|images     공용 정적 자산
public/
├── favicon.svg
└── fonts/pretendard-gov/       폰트 파일과 SIL OFL 라이선스
```

`widgets`, `features`, `shared/ui`는 자리만 잡혀 있습니다. 기능이 생기면 슬라이스 폴더를 만듭니다. 예: `src/features/auth`, `src/widgets/header`.

비즈니스 엔티티 레이어가 필요하면 `features`와 `shared` 사이에 `src/entities`를 추가합니다.

## 커밋 컨벤션

[Conventional Commits](https://www.conventionalcommits.org/)를 따릅니다. 메시지 형식은 아래와 같습니다.

```
<type>: <subject>

<body>
```

`type`은 필수이고 소문자로 씁니다. `subject`는 무엇을 바꿨는지 한 줄로 적고, 마침표를 붙이지 않습니다. 콜론 앞에 공백을 두지 않습니다. `docs: 실행 방법 정리`처럼 콜론 뒤에만 한 칸 띄웁니다.

본문은 `subject`와 한 줄을 띄운 뒤, 왜 바꿨는지를 적습니다. 한 커밋에는 한 가지 변경만 담습니다.

| 타입     | 설명                                                    |
| -------- | ------------------------------------------------------- |
| feat     | 새로운 기능 추가                                        |
| fix      | 버그 수정                                               |
| docs     | 문서만 수정합니다. 동작하는 코드는 바꾸지 않습니다      |
| style    | 포맷, 세미콜론, 공백처럼 동작이 바뀌지 않는 스타일 변경 |
| refactor | 동작은 그대로 두고 코드 구조만 정리                     |
| perf     | 기능은 그대로 두고 성능만 개선                          |
| test     | 테스트 추가 또는 수정                                   |
| build    | 빌드 설정, 패키지 매니저, 의존성 변경                   |
| ci       | CI 워크플로와 자동화 설정                               |
| chore    | 위에 들어가지 않는 자잘한 작업                          |
| revert   | 이전 커밋을 되돌림                                      |

`build`와 `ci`는 빌드·패키지·자동화만 따로 구분하려고 `chore`에서 나눴습니다. `perf`는 기능 추가도 구조 정리도 아닌 성능 개선용입니다.

```
feat: 소개 페이지 추가
fix: 카운트가 두 번 증가하던 문제 수정
docs: 실행 방법 정리
refactor: 색 토큰을 variables.css로 이동
test: HomePage 제목 렌더 확인
build: Vitest를 4에서 5로 올림
chore: ESLint 무시 경로 정리
```

## 경로 별칭

`@`는 `src`를 가리킵니다. Vite(`vite.config.ts`)와 TypeScript(`tsconfig.app.json`) 양쪽에 설정되어 있습니다.

```ts
import App from '@/app/App';
import { PATHS } from '@/app/router/path-config';
import { buildStore } from '@/shared/lib/build-store';
```

## 라우트 추가

경로는 `PATHS`에만 적고, 라우터와 링크는 그 상수를 씁니다.

1. `src/app/router/path-config.ts`에 경로를 추가합니다.
2. `src/pages`에 페이지 컴포넌트를 만듭니다.
3. `src/app/router/Router.tsx`의 `children`에 등록합니다.

```ts
export const PATHS = {
  HOME: '/',
  ABOUT: '/about',
} as const;
```

```tsx
children: [
  { index: true, element: <HomePage /> },
  { path: PATHS.ABOUT, element: <AboutPage /> },
];
```

공통 헤더나 셸은 `AppLayout`에 둡니다. 페이지 본문은 `Outlet` 자리에 그려집니다.

## 스타일

Tailwind CSS 4를 씁니다. `tailwind.config` 파일은 없고, Vite 플러그인과 CSS 엔트리로 동작합니다.

- 유틸리티 클래스를 컴포넌트에 바로 씁니다.
- 색, 간격 같은 토큰은 `src/app/styles/variables.css`의 `:root`에 둡니다.
- 유틸리티로 표현하기 어려운 스타일은 `src/app/styles/custom.css`에 둡니다.
- 기본 폰트는 Pretendard GOV입니다. `global.css`의 `@theme`에서 `--font-sans`로 지정되어 있고, `body`가 이 폰트를 씁니다.

폰트 파일은 `public/fonts/pretendard-gov/woff2/PretendardGOVVariable.woff2`입니다. 라이선스는 SIL Open Font License이며 `public/fonts/pretendard-gov/LICENSE`에 있습니다.

## 상태 관리

스토어는 `src/shared/lib/build-store.ts`의 `buildStore`로 만듭니다. Zustand `devtools` 미들웨어가 붙어 있고, 개발 모드에서만 켜집니다.

기능에 묶인 스토어는 해당 슬라이스에 두고, 앱 전역에서만 쓰는 스토어는 `shared/lib`에 둡니다.

```ts
import { buildStore } from '@/shared/lib/build-store';

type CounterState = {
  count: number;
  increment: () => void;
};

export const useCounterStore = buildStore<CounterState>({
  name: 'counter',
  initializer: (set) => ({
    count: 0,
    increment: () => set((state) => ({ count: state.count + 1 })),
  }),
});
```

## 테스트

Vitest는 jsdom 환경이고, `describe` / `it` / `expect` / `vi`는 전역입니다. 셋업 파일은 `src/vitest.setup.ts`이며 `@testing-library/jest-dom` 매처를 등록합니다.

페이지나 컴포넌트 옆에 `*.test.tsx`를 둡니다. 예시는 `src/pages/HomePage.test.tsx`입니다.

```bash
pnpm test:run
```

## 환경 변수

Vite 규칙대로 클라이언트에 노출할 값은 `VITE_` 접두사를 붙이고 `import.meta.env`로 읽습니다. `.env.local`, `.env.development`처럼 `.env.`로 시작하는 파일은 `.gitignore`에 의해 커밋되지 않습니다.

## 빌드와 린트

`pnpm build`는 타입 검사(`tsc -b`)가 통과한 뒤에 Vite 빌드를 실행합니다. `tsconfig.json`이 `tsconfig.app.json`(앱 소스)과 `tsconfig.node.json`(Vite 설정)을 참조합니다.

ESLint 대상은 `**/*.{ts,tsx}`입니다. `dist`는 제외됩니다. 테스트 파일에는 Vitest 전역이 린트 환경으로 열려 있습니다.

포맷은 Prettier가 담당합니다. 세미콜론, 작은따옴표, 후행 쉼표(`all`)를 쓰고, 한 줄은 100자까지 허용합니다. ESLint의 포맷 규칙은 `eslint-config-prettier`가 끄므로, 스타일 충돌은 Prettier 쪽으로 맞춥니다. 저장 시 포맷은 `.vscode/settings.json`에 켜져 있고, 권장 확장은 `.vscode/extensions.json`에 있습니다.
