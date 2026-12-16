# Todo Tutorial

[Claude Code Playbook](https://docs.claude-hunt.com) 강의에서 작은 할 일 앱을 직접 만들어 보며 Claude Code 쓰는 법을 배우는 연습용 저장소입니다.

## 관련 링크

- 강의 본문: https://docs.claude-hunt.com
- 수강생 결과물 공유: https://claude-hunt.com

## 기술 스택

- Next.js 16 (App Router, Turbopack)
- React 19
- Tailwind CSS v4
- shadcn/ui (radix-maia 스타일, taupe 베이스)
- TypeScript / ESLint / Prettier
- 패키지 매니저: bun 1.3.6

## 시작하기

### 1. 준비물

- [Git](https://git-scm.com)
- [Node.js](https://nodejs.org) 20.9 이상 (Next.js 16 요구 사항)
- [bun](https://bun.sh) — 이 저장소는 bun 1.3.6 기준으로 만들었고, 1.4.5에서도 아래 과정이 그대로 동작하는 것을 확인했습니다.

```bash
git --version
node --version
bun --version
```

### 2. 내려받아 설치하기

```bash
git clone https://github.com/kal586/todo-tutorial.git
cd todo-tutorial
bun install
```

설치에는 1분 정도 걸립니다.

### 3. 개발 서버 실행

```bash
bun dev
```

[http://localhost:3000](http://localhost:3000) 에서 열립니다. 첫 접속 때는 화면을 컴파일하느라 수십 초 걸릴 수 있습니다.

3000번 포트를 이미 다른 프로그램이 쓰고 있으면 포트를 바꿔 실행하세요.

```bash
bun dev -p 3001
```

### 4. 동작 확인 (선택)

```bash
bun run lint       # ESLint
bun run typecheck  # tsc --noEmit
bun run test       # Vitest (테스트 16개)
bun run build      # 프로덕션 빌드
bun run start      # 빌드 결과 실행 (build를 먼저 실행해야 함)
```

`bun run start`도 `-p`로 포트를 바꿀 수 있습니다. 코드 스타일을 맞추려면 `bun run format`(Prettier)을 쓰세요. 이 명령은 파일을 직접 수정합니다.

## 레슨별 시작 브랜치

레슨 본문이 `lesson/<레슨 이름>` 브랜치로 바꾸라고 안내하면 다음처럼 이동합니다.

```bash
git fetch origin
git checkout lesson/<레슨 이름>
```

현재 원격에는 `main` 브랜치만 있습니다. `lesson/*` 브랜치가 아직 없다면 `main` 그대로 따라가면 됩니다.

## 컴포넌트 추가

shadcn/ui 컴포넌트는 다음과 같이 추가합니다.

```bash
bunx --bun shadcn@latest add button
```

`components/ui` 디렉토리에 컴포넌트가 추가됩니다.

## 컴포넌트 사용

```tsx
import { Button } from "@/components/ui/button";
```
