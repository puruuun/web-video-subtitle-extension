# AGENTS.md

`web-video-subtitle-extension` 저장소의 범용 개발·검증·보안 기준 문서입니다.  
(코디네이터 전용 GitHub Flow, Approval Gates, 릴리스 게이트, 오케스트레이션 규칙은 [docs/ORCHESTRATOR.md](docs/ORCHESTRATOR.md)를 참조하세요.)

---

## 1. 프로젝트 개요 및 계층 구조

- **프로젝트**: Web Video Subtitle Extension (**Chrome, Firefox (MV3), Safari/iOS Web Extension** 지원)
- **목적**: 영상 사이트가 원하는 언어의 자막을 지원하지 않을 때, 외부 자막 검색·웹 폴백·점진적 AI 번역을 통해 원하는 언어의 자막(및 선택적 원문 동시 자막)을 영상 위에 오버레이 렌더링합니다.
- **디렉토리 계층 (`src/`)**:
  - `src/sites/`: 지원 사이트별 작품·회차·내장 자막 감지 어댑터 (`miruro`, `reanime`, `generic/` (`GenericVideoAdapter.ts`), `adapter.ts`, `types.ts`)
  - `src/anime/`: 작품 메타데이터 정규화·AniList 해석·회차 파싱
  - `src/providers/`: 자막 제공자 (`anissia`, `web`, `jimaku`, `kitsunekko`, 일본어 통합 검색)
  - `src/subtitle/`: 자막 파이프라인, 파서(SRT/ASS/SMI/VTT/HLS), 렌더러, 압축/링크 리졸버(`links/*`), 캐시
  - `src/translation/`: 점진적 번역 큐, 번역 캐시, 번역 엔진(`gemini`, `openaiCompatible`, `lmstudio`)
  - `src/background/`: MV3 Service Worker, 메시지 라우터, 일본어 코디네이터, 프레임·네트워크·업데이트 관리
  - `src/content/`: ISOLATED world 라이프사이클/단축키 스크립트 및 MAIN world 응답 관찰 브릿지
  - `src/storage/`: 설정 스키마, IndexedDB, 회차별 싱크 저장소
  - `src/ui/`: 팝업(`popup/`) 및 설정 페이지(`settings/`)
  - `src/platform/`: 크로스 브라우저 플랫폼 추상화 (`browser.ts`)
  - `src/utils/`: 공통 유틸리티 (`deadline.ts`, `encoding.ts`, `errors.ts`, `logger.ts`, `retry.ts`)

---

## 2. 구현 규칙 및 Quality Gate

1. **원자적 구현 및 단위 테스트**: 작업 범위에 맞는 최소 변경으로 구현하고, 기능 추가·버그 수정 시 `tests/`에 단위 테스트를 추가·보강합니다.
2. **필수 Quality Gate 통과**: 변경 검증 시 아래 명령이 모두 통과해야 합니다(Windows PowerShell에서는 `npm.cmd` 사용).
   - **타입·단위 테스트**:
     - `npm run typecheck` (`tsc --noEmit` 에러 0건)
     - `npm test` (`vitest run` 전체 단위 테스트 통과)
   - **브라우저별 빌드 및 린트**:
     - Chrome: `npm run build:personal` 및 `npm run build:public`
     - Firefox: `npm run build:firefox:personal`, `npm run build:firefox:public` 및 두 타겟 모두 `npx --yes web-ext lint --source-dir ...`
     - Safari: `npm run build:safari:personal` 및 `npm run build:safari:public`
   - **아티팩트 및 보안 검증**:
     - `node scripts/verify-build-artifacts.mjs` (`--version-only` 및 브라우저별 `--personal-dir` / `--public-dir` 검증)
     - `npm audit --omit=dev --audit-level=high`
   - **실제 브라우저 E2E 게이트 (UI · CSS · Content Script · 렌더러 · 사이트 어댑터 변경 시 필수)**: 코드 읽기만으로 통과 금지. 빌드된 `dist/`로 Playwright 실제 Chromium 회귀 테스트를 모두 통과해야 합니다.
     - `npm run test:browser`, `test:browser:mobile`, `test:browser:auto`, `test:browser:dual`, `test:browser:settings`, `test:browser:progressive`, `test:browser:web-search`, `test:browser:anissia`, `test:anissia:distribution`, `test:browser:distribution`, `node scripts/browser-frames.mjs`
3. **커밋 및 작성자 규칙**:
   - Commit 메시지는 영문(English)으로 작성합니다.
   - Git Author / Committer는 `puruuun <188972188+puruuun@users.noreply.github.com>`으로 통일합니다.

---

## 3. 절대 안전·보안 불변 규칙 (Safety Invariants)

1. **스토리지 및 자격증명 격리**:
   - `chrome.storage.local` 및 `chrome.storage.session`의 `accessLevel: 'TRUSTED_CONTEXTS'` 설정을 약화시키지 않습니다.
   - API Key(Gemini, Local LLM, Jimaku, Google CSE) 및 GitHub 업데이트 토큰은 Service Worker와 신뢰된 확장 UI(`popup.html`, `settings.html`)에서만 다루며, Content Script·`pageBridge.ts`(MAIN world)·웹페이지 DOM/콘솔에 절대 노출하지 않습니다.
2. **빌드 프로필 분리 유지**:
   - `personal` 빌드(`<all_urls>`)와 `public` 빌드(선언 호스트 + 선택적 호스트)의 분리를 유지합니다.
   - AUTO 모드 실행 중 `chrome.permissions.request` 권한 팝업을 자동으로 띄우지 않습니다.
3. **미디어 무결성 정책**:
   - 영상·오디오 스트림이나 미디어 세그먼트(`.ts`, `.m4s`, `.mp4`, `.aac`, `.mp3`, `.webm`)를 다운로드하거나 전사하지 않습니다. 텍스트 기반 자막 파일만 처리합니다.
4. **저장소 청결 및 비밀정보 보호**:
   - `.env`, 실제 API Key, 개인 토큰, 저작권이 있는 실제 자막 원문 파일(`.srt`, `.ass`, `.smi`, `.vtt`), 빌드 산출물(`.zip`, `dist/`) 및 생성된 QA 이미지·임시 JSON을 Git에 커밋하지 않습니다.
