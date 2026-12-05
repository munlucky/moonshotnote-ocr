---
name: session-logger
description: >-
  세션 작업 내역을 기반으로 구조화되고 즉시 재개 가능한 핸드오프 문서(HANDOFF.md)와
  간결한 세션 로그를 작성합니다. 완료 내역, 핵심 결정, 실패한 시도(Dead Ends),
  검증 상태, Git 상태, 다음 세션 바로 시작용 Resume Prompt를 포함합니다.
  핸드오프 문서, 인수인계 문서, 세션 작업 내역 정리, 세션 로그, 작업 이어하기 요청 시 사용하세요.
metadata:
  layer: agent_extending
  policyDigest: 4b7cc941d22e448f65a900a26592f0a37bd7340222a4f2275b032561d46e83e4
  policyClauseIds:
    - session-logger.policy.use-when
    - session-logger.policy.routing
    - session-logger.policy.hard-stops
    - session-logger.policy.output-contract
  loads:
    - session-state
    - handoff-artifacts
  deepReferences:
    - references/handoff-template.md
    - references/compatibility-contract.md
  outputArtifacts:
    - HANDOFF.md
    - session-log
    - solution-asset
---

# Session Logger & Handoff 스킬

현재 세션의 작업 내역을 **도구 독립적인 핸드오프 문서(`HANDOFF.md`)**와 간결한 **세션 로그**로 정리하여, 다음 세션(Antigravity, Claude Code, Codex 등 어떤 에이전트든)이 맥락 손실이나 시행착오 반복 없이 즉시 작업을 이어갈 수 있게 합니다.

## 사용 시점

- 사용자가 **핸드오프 문서 작성, 인수인계 문서, 세션 작업 내역 정리, 세션 로그, 작업 마무리(wrap-up)**를 요청할 때
- 컨텍스트 창이 길어지거나, 도구/브랜치를 전환하거나, 작업을 일시 중단·마일스톤 종료할 때
- 활성 워크플로우가 종료/핸드오프 단계에 도달하여 `HANDOFF.md` 또는 세션 로그를 요구할 때

## 기본 출력 경로 규칙

아래 우선순위로 경로를 결정합니다:

1. **사용자 지정 경로**: 사용자가 경로를 명시하면 최우선으로 따릅니다.
2. **워크플로우 계약 경로**: 구조화된 태스크/페이즈 워크스페이스라면 `analysisContext.artifacts.handoffPath` 또는 `{tasksRoot}/{feature-name}/HANDOFF.md`를 사용합니다.
3. **일일/세션 로그**(핸드오프 대신 진행 기록을 남길 때):
   - 저장소에 `docs/daily/README.md`가 있으면 `docs/daily/YYYY-MM-DD/{runtime}.md` 우선
   - 그렇지 않고 `{tasksRoot}`가 있으면 `{tasksRoot}/{feature-name}/session-logs/day-YYYY-MM-DD.md`
4. **일반 저장소 기본값**: 저장소 루트의 `HANDOFF.md` (이력 보관이 필요하거나 `docs/handoff/`가 이미 있으면 `docs/handoff/YYYY-MM-DD-<topic>.md`)

## 실행 절차

### 1단계: 워크스페이스 실측 팩트 수집
문서를 쓰기 전에 추측하지 말고 실제 상태를 수집합니다:
- Git 저장소라면 `git branch --show-current`, `git status --short`, `git log -n 5 --oneline`, `git diff --stat` 확인
- 이번 세션에서 실제 실행한 검증 명령과 결과(`PASS`, `FAIL`, `NOT_RUN`) 정리
- 수정·미추적 파일, 미해결 블로커, 시도했으나 실패한 접근(Dead Ends) 파악

### 2단계: 표준 템플릿 로드
[references/handoff-template.md](./references/handoff-template.md)를 읽어 표준 형식에 맞춰 작성합니다.
하네스·워크플로우 호환성 감사가 필요할 때만 [references/compatibility-contract.md](./references/compatibility-contract.md)를 추가로 확인합니다.

### 3단계: 고신호 핸드오프 작성 (Context Engineering 원칙)
다음 세션이 깨끗한 상태("clean room")에서 바로 시작할 수 있도록 압축·구조화합니다:
- **요약 우선 & 분량 절제**: 60~150줄을 목표로 하며, 원문 대화록이나 장황한 로그 덤프를 넣지 않습니다.
- **코드 복사 대신 포인터**: 코드 전문 대신 `파일경로#L10-L30`, 커밋 해시, 실행 명령을 기록합니다.
- **실패한 시도(Dead Ends) 명시**: 이미 실패한 방법과 원인을 가드레일로 남겨 다음 세션의 무한 루프를 방지합니다.
- **정직한 검증 매트릭스**: `PASS` / `FAIL` / `NOT_RUN`을 실제 명령어와 함께 명확히 구분합니다.
- **상시 규칙 중복 금지**: `AGENTS.md` / `GEMINI.md` / `CLAUDE.md`에 이미 있는 전역 규칙을 반복 적지 않습니다.
- **복사·붙여넣기용 Resume Prompt 포함**: 문서 말미에 다음 세션에서 바로 붙여넣어 1턴 만에 이어갈 수 있는 3~5줄 프롬프트를 제공합니다.
- **교정 학습(Correction Lesson)** (세션 중 사용자 교정이 있었던 경우): 교정 내용, 재사용 패턴, 영향받는 가드레일, 영구 반영 여부를 기록합니다.

### 4단계: 완료 전 자가 점검
- [ ] 모든 파일 경로, 브랜치, 커밋 해시, 검증 결과가 실제 상태와 일치하는가?
- [ ] API 키, 토큰, 자격증명, 원시 계정 루트 지식 페이로드가 포함되지 않았는가?
- [ ] "Immediate Next Steps"가 모호하지 않은 첫 번째 구체적 행동으로 시작하는가?
- [ ] 세션 로그의 경우 기존 이력을 덮어쓰지 않고 추가(append)했는가?

## 중단 조건 (Hard Stops)

- 실행하지 않은 테스트·빌드를 `PASS`로 꾸며 쓰지 않습니다(미실행은 반드시 `NOT_RUN`).
- 원시 MemoryGraph, KG, 온톨로지, 대화록 원문, 민감 정보를 `HANDOFF.md`나 세션 로그에 붙여넣지 않습니다.
- 사용자가 명시적으로 요청하지 않는 한 지식 그래프 갱신이나 하네스 자동 쓰기를 수행하지 않습니다.
- 핸드오프/세션 로그 작성만 요청받은 경우 소스 코드나 Git 커밋을 임의로 변경하지 않습니다.

## 출력 계약

작성 완료 후 아래 내용을 간결하게 보고합니다:
1. **작성된 파일 경로**(클릭 가능한 링크) 및 문서 유형(`HANDOFF.md` / `session-log`)
2. **현재 상태, 검증 결과, 다음 첫 번째 액션** 2~3줄 요약
3. **생략되었거나 차단된 항목**(해당 시)
