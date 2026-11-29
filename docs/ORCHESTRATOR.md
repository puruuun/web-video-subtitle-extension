# ORCHESTRATOR.md

`web-video-subtitle-extension` 저장소의 코디네이터(오케스트레이터) 전용 거버넌스 및 파이프라인 기준 문서입니다.  
(범용 구현·빌드·테스트·보안 불변 규칙은 [AGENTS.md](../AGENTS.md)를 참조하세요.)

---

## 1. GitHub Flow & 릴리스 절차

모든 코드·설정·테스트·워크플로우 변경(`src/`, `tests/`, `scripts/`, `manifest.json`, `.github/` 등)은 아래 절차를 따릅니다.

1. **Issue 등록**: 작업 착수 전 GitHub Issue(`#N`)를 생성해 단일 작업 기준을 확보합니다.
2. **작업 브랜치 운용**: `main`에 직접 커밋·병합하지 않고 이슈 번호 기반 브랜치(`feat/issue-N-...`, `fix/issue-N-...`, `chore/issue-N-...`)에서 작업합니다.
3. **PR 및 CI 검증**: 원격 브랜치 푸시 후 `main` 대상 PR을 생성하고 본문에 `Closes #N`을 명시합니다. `.github/workflows/ci.yml` 통과 확인 후 저장소 관리자의 승인을 거쳐 병합합니다.
4. **작성 규칙**:
   - GitHub Issue, PR 제목 및 본문은 영문(English)으로 작성합니다.
   - 정식 Release 제목은 버전 태그만 표기합니다(예: `v0.5.6`).

---

## 2. 실사이트 스모크 및 베타 선검증 (Pre-release Gate)

- 정식 Release 태그(`vX.Y.Z`)는 바로 발행하지 않습니다.
- 배포 전 `node scripts/research-live.mjs`로 Miruro / Re:ANIME 실접속 어댑터 응답(`ok: true`)을 확인합니다.
- 이후 **로컬 `dist/` 또는 베타 빌드로 사용자 실사용 테스트를 거친 후에만** 정식 릴리스를 발행합니다.

---

## 3. 사전 확인 기준 (Approval Gates)

아래 변경은 독단적으로 진행하지 않고 사전에 저장소 관리자의 확인을 받습니다.

1. **보안·권한 변경**: `manifest.json`의 권한(`permissions`, `host_permissions`, `optional_host_permissions`), CSP, `TRUSTED_CONTEXTS`, 외부 통신 도메인 추가, API Key·토큰 저장/전달 방식 변경
2. **주요 설계·UX 변경**: 사용자에게 보이는 UI/UX 흐름 변경, 설정 스키마(`schemaVersion`) 변경, 아키텍처 트레이드오프 결정
3. **병합 및 배포**: `main` 브랜치 PR Merge 및 정식 Release 태그 발행 직전

---

## 4. 4-Stage Blind Pipeline

복잡한 작업이나 에이전트 협업 시 아래 4단계 블라인드 파이프라인을 따릅니다.

- **단계**: `Research -> Design -> Implement -> Verify`
- **엄격한 역할 분리**: `implementer != verifier` (구현자와 검증자는 반드시 분리하여 독립 검증을 수행합니다.)

---

## 5. Strata-First + Hydrogen Cross-Verification/Fallback Policy

- **Primary Local LLM (Strata)**: `qwen3.8-flash-next-coder-iq1_m` (`rl@192.168.0.24`, `http://127.0.0.1:8080/v1/chat/completions`, Windows PowerShell 호스트 — SSH 터널 `-L` 또는 따옴표로 감싼 `"@-"` 사용).
- **Cross-Verification / Fallback (Hydrogen)**: `gemini-4-hydrogen-medium`이 Strata 출력을 교차 검증하거나, Strata 타임아웃·실패·저품질 출력 시 즉시 대체 수행합니다. 보고 시 Strata 원안 출력과 Hydrogen 검증·보완 내역을 명시적으로 구분해 기록합니다.
