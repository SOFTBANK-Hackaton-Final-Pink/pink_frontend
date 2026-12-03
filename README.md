# CodeBento 웹 콘솔 (Frontend)

**SoftBank Hackathon 2025 본선 · Pink 팀**
사용자가 올린 코드를 클라우드에서 실행해 주는 서버리스 서비스 *CodeBento*의 웹 화면입니다.

## 한눈에 보기

| 구분 | 내용 |
|---|---|
| 분야 | 클라우드 · 서버리스(FaaS) · 웹 프론트엔드 |
| 성격 | 해커톤 팀 프로젝트 (6명) |
| 담당 | 프론트엔드 웹 콘솔 개발 |
| 기술 | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Vercel |

## 구현한 기능

- 함수 목록: 커서 기반 페이지 넘김, 삭제
- 함수 생성: 이름 · 런타임(Python 3.9 / Node 18) · 코드 입력
- 함수 상세: 코드 편집기, 실행 기록, 메트릭 탭, 실행 요청
- 사용성: 생성·조회 중 로딩 화면, 한국 시간 표시, 최근 함수 바로가기

## 해결한 과제

| 상황 | 대응 |
|---|---|
| 백엔드 응답의 ID 필드 이름이 일정하지 않을 수 있음 | API 호출 계층(`lib/api.ts`) 한곳에서 형식을 맞춰 화면 코드는 한 가지 형식만 사용 |
| 목록 API가 커서 방식 | 지나온 커서를 쌓아 두어 이전·다음 이동을 구현 |
| 코드 실행·생성이 바로 끝나지 않음 | 진행 중 화면을 보여 주고 실행 기록을 다시 불러올 수 있게 함 |
| 배포 방식 변경 | S3 배포에서 Vercel 배포로 전환 |

## 전체 시스템에서의 위치

```mermaid
flowchart LR
    U[사용자] --> F[웹 콘솔<br/>이 저장소]
    F --> B[API 서버<br/>Spring Boot]
    B --> Q[AWS SQS]
    Q --> W[워커<br/>EC2 + Docker]
```

| 저장소 | 역할 |
|---|---|
| [pink-backend](https://github.com/SOFTBANK-Hackaton-Final-Pink/pink-backend) | 함수 관리 API와 실행 요청 |
| [Bento-Worker](https://github.com/SOFTBANK-Hackaton-Final-Pink/Bento-Worker) | 코드 실행 워커, 전체 아키텍처 설명 |
| [locust-server](https://github.com/SOFTBANK-Hackaton-Final-Pink/locust-server) | 부하 시험 |

---

## 개발 문서

## Frontend Stack & Structure
- Framework: Next.js 16 (App Router, Turbopack), TypeScript
- Styling: Tailwind + 커스텀 CSS 변수(핑크/파스텔 테마), glassmorphism 카드
- Fonts: Geist Sans/Mono
- State & Data:
  - API fetch 래퍼: `/lib/api.ts`
  - 타입 정의: `/lib/types.ts`
- UI 컴포넌트:
  - 카드/버튼/배지/입력 등: `/components/ui/*`
  - 코드 에디터: `/components/ui/CodeEditor.tsx`
- 도메인 컴포넌트:
  - 함수 생성 폼: `/components/forms/FunctionForm.tsx`
  - 함수 목록: `/components/lists/FunctionList.tsx`
  - 사이드바 함수 바로가기: `/components/sidebar/RecentFunctions.tsx`
- 페이지:
  - 메인(함수 개요/생성/목록): `/app/page.tsx`
  - 함수 상세(코드/실행/히스토리/메트릭): `/app/functions/[id]/page.tsx`
  - 글로벌 레이아웃/사이드바: `/app/layout.tsx`

## API Endpoints (사용 중)
- GET `/api/functions` : 함수 목록 (커서 기반)
- POST `/api/functions` : 함수 생성
- DELETE `/api/functions/{functionId}` : 함수 삭제
- GET `/api/functions/{functionId}` : 함수 상세 + 실행 이력(커서)
- PUT `/api/functions/{functionId}/code` : 코드 수정/새 버전
- POST `/api/executions/{functionId}/invoke` : 함수 실행 요청

## UX 컨셉
- 핑크·파스텔 그라데이션, 둥근 카드, 부드러운 호버/쉐도우
- 로딩: 오버레이 + 게이지바 + GIF(`/public/loading/create.gif`, `/public/loading/loading.gif`, `/public/loading/start.gif`)
- 시간 표기는 KST(+9h)로 보정 표시
- 최근 함수 바로가기(사이드바)와 함수 목록 카드의 톤/배지 스타일 통일

## 빌드/실행
- Dev: `npm run dev`
- Build: `npm run build`
- Public assets for 로딩 GIF: `public/loading/` 디렉터리에 `create.gif`, `loading.gif`, `start.gif` 배치
