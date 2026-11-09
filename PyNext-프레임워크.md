# PyNext 프레임워크

PyNext는 Next.js의 파일 기반 라우팅 경험을 참고해 **Python과 Rust**로 구현하는 **실험적 풀스택 프레임워크**입니다. Next.js나 React의 호환 구현이 아닙니다.

## 개요

- **버전**: 0.1.1 (2026-11-09 릴리즈)
- **언어**: Python 3.13·3.14 + Rust
- **라이선스**: MIT (Next.js 라우터 참고 부분은 `third_party/NEXTJS.md` 참조)
- **저장소**: https://github.com/Duioolllll/PyNext

**사용 범위**: 소규모 웹 프로젝트의 학습·개발·기능 검증에 한정한다. 0.1.1은 보안과 장애 대응이 완성되지 않아 공개 운영 서비스나 중요한 데이터를 처리하는 서비스에 부적합하다. 인터넷에 직접 공개하거나 신뢰할 수 없는 앱을 실행하지 않는다.

## 아키텍처

PyNext는 세 부분으로 이루어져 있다.

| 부분 | 역할 |
|---|---|
| Rust 라우터 (Axum) | 파일 기반 라우팅, 경로 정렬·충돌 검사 (Next.js 원본 참고), 정적 파일 서빙, HTTP 속도 제한 (헤더 단계) |
| Python 앱 (PyO3) | 페이지·API 핸들러, 세션, 미들웨어, DB 리소스 |
| Rust HTML 렌더러 | SSR·SSG·ISR 페이지 렌더링 |

실행 모드는 두 가지다. 독립 실행 Axum 서버와 Uvicorn 위의 ASGI 서버. ASGI 인프로세스 모드는 pytest가 모든 CI 잡에서 검사한다.

## 주요 기능

- **파일 기반 라우팅**: `app/` 디렉토리 구조가 URL이 된다. 동적 세그먼트(`[slug]`), catch-all(`[...path]`), 중첩 레이아웃을 지원한다.
- **렌더링**: SSR·SSG·ISR. SSG·ISR 페이지는 `request`를 받을 수 없고 인증도 걸 수 없다 (공개 콘텐츠 전용).
- **API 라우트**: `app/api/` 아래에 `route.py`로 HTTP 메서드별 핸들러를 만든다. 스트리밍 응답을 지원한다.
- **Islands**: JS/TS island (esbuild 번들, 하이드레이션 load/visible/idle). 공유 island 모델은 제한된 부분집합이다. npm import, 외부 import, CSS import, 중첩 island은 불가하다. Props는 공개 JSON 16 KiB 이하.
- **세션**: `SessionMiddleware` + SQLite/Redis 세션 스토어. 쿠키 HttpOnly·Secure·SameSite=Lax. 로그인 후 `session.rotate_on_login()` 호출이 필요하다.
- **보안**: CSRF 토큰 (세션 결합), CSP·보안 헤더, 전역 HTTP 미들웨어, Origin 검사. WebSocket 업그레이드에는 전역 미들웨어와 `@require_auth`가 핸드셰이크 전에 적용된다.
- **속도 제한**: 전역 IP 토큰 버킷 (+Redis 공유). HTTP와 WebSocket이 공유 64개 판정 예산을 쓴다. 결정당 2초 타임아웃, 포화 시 503 + `Retry-After: 1`. 과금된 토큰은 환급하지 않는다.
- **DB**: SQLAlchemy async `Database` 리소스 (SQLite·PostgreSQL, Alembic 가이드 포함). Django ORM/form 리소스도 선택 사항으로 있다.
- **WebSocket**: `@websocket` 라우트, 프로세스 내 pub/sub.
- **배포**: `pynext init` 스캐폴드, Linux standalone 디렉터리 번들 (`pynext build --standalone`), 다중 워커 (`--workers`), `/healthz`·`/readyz` 헬스 프로브, 우아한 종료 (graceful shutdown).

전체 기능 목록은 코드에서 자동 생성된다. `docs/FEATURES.md`를 참고한다. Docs와 코드가 다르면 코드가 우선한다.

## 프로젝트 구조

~~~text
app/
  layout.py
  page.py
  blog/[slug]/page.py
  docs/[...path]/page.py
  api/users/route.py
public/
  styles/site.css
islands/
  <island>.ts
pynext.config.py
~~~

## 시작하기

CPython 3.13·3.14, Rust/Cargo, `uv`가 필요하다. islands를 빌드하려면 Node.js 18 이상과 npm(esbuild 0.28.1)도 필요하다.

~~~bash
git clone https://github.com/Duioolllll/PyNext.git
cd PyNext
uv sync --extra dev
npm ci
uv run pynext build --dir examples/basic
uv run pynext start --dir examples/basic
~~~

http://127.0.0.1:3000/ 에서 확인한다. `pynext dev`는 빌드 없이 소스를 제공하고 변경 시 서버를 다시 시작한다.

## 현재 상태 (0.1.1, 2026-11-09)

- 0.1.1 릴리즈 완료 (태그 `v0.1.1`). PyPI에는 아직 안 올라가 있다 (GitHub 릴리즈 휠만 있음).
- 리뷰 #7 결과: 치명 0건, 중요 1건 (커스텀 리미터의 인코딩된 `?` 속도 제한 우회 — 0.1.2에서 수정 예정), 참고 5건.
- 다음 릴리즈(0.1.2) 1순위는 위 중요 1건 수정이다.

## 더 알아보기

- **사용 설명서**: `docs/ko/manual.md` (한국어) · `docs/en/manual.md` (English) · `docs/ja/manual.md` (日本語) · `docs/zh-CN/manual.md` (简体中文)
- **위키**: `docs/wiki/ko/Home.md` (한국어) · `docs/wiki/en/Home.md` (English)
- **로드맵**: `docs/ROADMAP.md` (구현 현황과 후속 개발 방향) · `docs/PRODUCTION_ROADMAP.md` (프로덕션 게이트)
- **아키텍처**: `docs/ARCHITECTURE_SPEC.md`
- **변경 이력**: `CHANGELOG.md`