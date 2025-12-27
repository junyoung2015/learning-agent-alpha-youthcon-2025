# BMAD Learning MVP Pack (v0.1)

이 폴더는 (BMAD 에 영감을 받은) **“학습용 Expansion Pack”** 입니다.  
압축을 풀고(또는 repo로 clone) **그대로 IDE/CLI 에이전트 채팅에서 사용**하는 것을 목표로 합니다.

## 포함된 에이전트 (5명 학습팀)

- **Coach(🧠)**: 세션 진행자. 정답 금지/인출 우선/산출물 저장 강제
- **Skeptic(🕳️)**: 틀린 부분 찾기/반례/엣지케이스
- **Examiner(🧪)**: 퀴즈/면접/루브릭 평가
- **Librarian(📚)**: 1차 자료 우선, 출처/검증 게이트 운영
- **Builder(🛠️)**: 틀린 부분 1개만 “작은 실험/미니 구현”으로 증명

## 빠른 시작 (어떤 도구든 공통)

1. 채팅에서 `agents/coach.md` 를 컨텍스트로 포함시키고(드래그/첨부/참조)
2. 이렇게 시작하세요:

> "Coach로 시작하자. 주제는 {주제}. \*start 실행해줘."

에이전트 내부 메뉴는 `*help`로 확인합니다.

## Claude Code (권장: 슬래시 커맨드)

이 repo에는 `.claude/commands/bmadLearn/` 아래에 커맨드 파일을 같이 넣어뒀습니다.

- `/project:bmadLearn:coach`
- `/project:bmadLearn:skeptic`
- `/project:bmadLearn:examiner`
- `/project:bmadLearn:librarian`
- `/project:bmadLearn:builder`

각 커맨드는 해당 에이전트 모드로 전환시키는 “프롬프트”입니다.

## Codex CLI / Codex for VS Code

- `AGENTS.md`를 읽고, 원하는 에이전트를 지정해서 요청하세요.
- 예:  
  "Use the Coach agent. Run *prd for topic X, then *5lines."

## 산출물 위치(권장)

에이전트는 기본적으로 아래 경로에 문서를 남기도록 설계되어 있습니다.

- `docs/learning/learning-prd.md`
- `docs/learning/daily-log.md`

(폴더가 없으면 생성하라고 지시합니다.)

## 주의

- 해당 기능은 아직 개발 중에 있습니다.
- Librarian은 출처가 불확실하면 반드시 `[VERIFY]`로 표기합니다.
