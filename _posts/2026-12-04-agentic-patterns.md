---
layout: post
title: "Agentic Patterns 모음 (107개)"
date: 2026-12-04
tags: ["AI Agent", "Agentic Patterns", "LLM", "Reference"]
description: "awesome-agentic-patterns의 패턴 107개를 카테고리 8개로 묶어 한 글에 정리했어요. ASCII 그림, Mermaid, 예제 코드, 문제와 해결, 장단점을 담았어요."
---

{% raw %}
원본: [Agentic Patterns Snippets](https://esc5221.github.io/awesome-agentic-patterns/) (출처: [agentic-patterns.com](https://agentic-patterns.com/)) · 카테고리 8개 · 패턴 107개

## 목차

1. Context & Memory (컨텍스트 & 메모리) · 11개
2. Feedback Loops (피드백 루프) · 13개
3. Learning & Adaptation (학습 & 적응) · 4개
4. Orchestration & Control (오케스트레이션 & 제어) · 32개
5. Reliability & Eval (신뢰성 & 평가) · 10개
6. Security & Safety (보안 & 안전) · 4개
7. Tool Use & Environment (도구 사용 & 환경) · 19개
8. UX & Collaboration (UX & 협업) · 14개

---

# Context & Memory (컨텍스트 & 메모리)

패턴 11개

---

## Context-Minimization Pattern

`context-minimization-pattern` · [View Original →](https://agentic-patterns.com/patterns/context-minimization-pattern/)

### Flow (ASCII)

```plain text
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

*User-supplied text lingers in context, enabling it to influence later generations and potentially inject malicious instructions*

### Solution

안전한 중간 형태로 변환 후 신뢰할 수 없는 부분 삭제. 이후 추론은 신뢰된 데이터만 사용

*Purge untrusted segments after transforming into safe intermediate. Later reasoning sees only trusted data*

### When to use

- 고객 서비스 챗봇
- 의료 Q&A 시스템
- 초기 입력이 후속 단계에 영향 주면 안 되는 멀티턴 플로우
- *Customer service chat*
- *Medical Q&A systems*
- *Multi-turn flows where input shouldn't steer later steps*

### Trade-offs: Pros

- 단순함, 추가 모델 불필요
- 프롬프트 인젝션 방지
- *Simple, no extra models*
- *Prevents prompt injection*

### Trade-offs: Cons

- 대화 뉘앙스 손실
- 너무 공격적이면 UX 저하
- *Loses conversational nuance*
- *May hurt UX if too aggressive*

---

## Context Window Anxiety Management

`context-window-anxiety-management` · [View Original →](https://agentic-patterns.com/patterns/context-window-anxiety-management/)

### Flow (ASCII)

```plain text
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

*Models exhibit 'context anxiety' near window limits, prematurely summarizing or rushing to complete tasks.*

### Solution

충분한 버퍼 여유를 제공하고 컨텍스트가 풍부하다고 명시적으로 안심시켜 불안 행동을 방지.

*Provide buffer headroom and explicit reassurance that context is abundant to override anxiety behaviors.*

### When to use

- 긴 코딩 또는 리서치 세션
- 지속적인 집중이 필요한 작업
- 모델이 '공간 부족' 언급 시
- *Long coding or research sessions*
- *Tasks requiring sustained attention*
- *Model mentions 'running out of space'*

### Trade-offs: Pros

- 조기 작업 포기 방지
- 더 철저한 작업 가능
- 모델 특유의 행동 극복
- *Prevents premature task abandonment*
- *Enables more thorough work*
- *Overcomes model behavioral quirks*

### Trade-offs: Cons

- 모델별 튜닝 필요
- 토큰 사용량 증가 가능
- 공격적 프롬프팅 오버헤드
- *Requires model-specific tuning*
- *May increase token usage*
- *Aggressive prompting overhead*

---

## Dynamic Context Injection

`dynamic-context-injection` · [View Original →](https://agentic-patterns.com/patterns/dynamic-context-injection/)

### Flow (ASCII)

```plain text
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

*Agents often need specific context on-demand, but constantly editing static files or pasting text is inefficient.*

### Solution

파일에는 @멘션, 재사용 프롬프트에는 /슬래시 명령어를 사용해 세션 중 동적으로 컨텍스트 주입.

*Use @mentions for files and /slash commands for reusable prompts to dynamically inject context during sessions.*

### When to use

- 작업 중 특정 파일 내용 필요
- 복잡한 지시사항 자주 재사용
- 유연한 컨텍스트 관리 원할 때
- *Need specific file contents mid-task*
- *Frequently reuse complex instructions*
- *Want fluid context management*

### Trade-offs: Pros

- 타겟팅된 컨텍스트 주입
- 재사용 가능한 슬래시 명령어
- 효율적인 레이지 로딩
- *Targeted context injection*
- *Reusable slash commands*
- *Efficient lazy loading*

### Trade-offs: Cons

- 특수 구문 학습 필요
- 과도한 컨텍스트 주입 가능
- 명령어 설정 오버헤드
- *Must learn special syntax*
- *May inject too much context*
- *Command setup overhead*

---

## Filesystem-Based Agent State

`filesystem-based-agent-state` · [View Original →](https://agentic-patterns.com/patterns/filesystem-based-agent-state/)

### Flow (ASCII)

```plain text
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

*Long-running agent workflows lose all progress when interrupted, as state in context window does not persist across sessions.*

### Solution

중간 결과를 파일에 저장하여 워크플로우 재개 및 실패 복구가 가능한 내구성 있는 체크포인트 생성

*Persist intermediate results to files, creating durable checkpoints that enable workflow resumption and failure recovery.*

### When to use

- 비용이 큰 작업이 있는 다단계 워크플로우
- 세션 한계를 초과하는 장기 실행 작업
- 실패 복구가 필요한 워크플로우
- *Multi-step workflows with expensive operations*
- *Long-running tasks exceeding session limits*
- *Workflows needing recovery from failures*

### Trade-offs: Pros

- 중단 후 워크플로우 재개 가능
- 데이터 손실 방지
- 중간 결과 검사 가능
- *Enables workflow resumption after interruption*
- *Protects against data loss*
- *Allows inspection of intermediate results*

### Trade-offs: Cons

- 체크포인트/복구 로직 필요
- 파일 I/O로 인한 오버헤드
- 오래된 상태로 인한 혼란 가능
- *Requires checkpoint/recovery logic*
- *File I/O adds overhead*
- *Stale state can cause confusion*

---

## Layered Configuration Context

`layered-configuration-context` · [View Original →](https://agentic-patterns.com/patterns/layered-configuration-context/)

### Flow (ASCII)

```plain text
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

*Manually providing context in every prompt is cumbersome; global context is too broad or narrow.*

### Solution

파일 시스템 계층에 따라 레이어드 설정 파일(enterprise, user, project, local)을 자동 탐색 및 병합

*Auto-discover and merge layered config files (enterprise, user, project, local) by filesystem hierarchy.*

### When to use

- 멀티 프로젝트 환경
- 팀 전체 정책
- 개인 커스터마이징
- *Multi-project environments*
- *Team-wide policies*
- *Personal customization*

### Trade-offs: Pros

- 수동 컨텍스트 불필요
- 범위별 커스터마이징
- *Zero manual context*
- *Scoped customization*

### Trade-offs: Cons

- 병합 충돌 가능
- 탐색 복잡도
- *Merge conflicts*
- *Discovery complexity*

---

## Curated Code Context Window

`curated-code-context-window` · [View Original →](https://agentic-patterns.com/patterns/curated-code-context-window/)

### Flow (ASCII)

```plain text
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

*Dumping entire repositories into context overwhelms the model with noise and slows inference.*

### Solution

검색 서브에이전트를 사용하여 상위 K개의 관련 코드 스니펫만 메인 에이전트 컨텍스트에 주입.

*Use a search subagent to inject only top-K relevant code snippets into the main agent's context.*

### When to use

- 대규모 코드베이스 작업 시
- 특정 모듈에 집중된 추론 필요 시
- 토큰 효율성이 중요할 때
- *Working in large codebases*
- *Need focused reasoning on specific modules*
- *Token efficiency is critical*

### Trade-offs: Pros

- 노이즈 감소로 명확성 향상
- 토큰 사용량 대폭 감소
- 컨텍스트 불안 완화
- *Noise reduction improves clarity*
- *Dramatically reduces token usage*
- *Mitigates context anxiety*

### Trade-offs: Cons

- 인덱스를 최신 상태로 유지해야 함
- 검색 서브에이전트 복잡성 추가
- 엣지 케이스 의존성 놓칠 수 있음
- *Index must stay fresh*
- *Adds search subagent complexity*
- *May miss edge-case dependencies*

---

## Episodic Memory Retrieval

`episodic-memory-retrieval-injection` · [View Original →](https://agentic-patterns.com/patterns/episodic-memory-retrieval-injection/)

### Flow (ASCII)

```plain text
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

*Stateless calls make agents forget prior decisions, causing repetition and shallow reasoning.*

### Solution

벡터 기반 에피소드 메모리 추가: 이벤트/결과/근거 블롭 저장, 유사한 top-k 메모리 검색, 힌트로 주입.

*Add vector-backed episodic memory: store event/outcome/rationale blobs, retrieve top-k similar memories, inject as hints.*

### When to use

- 장기 실행 에이전트 세션
- 작업 간 연속성 필요
- 반복 실수 방지
- *Long-running agent sessions*
- *Need continuity across tasks*
- *Avoiding repeated mistakes*

### Trade-offs: Pros

- 풍부한 연속성
- 반복 실수 감소
- 과거로부터 학습
- *Richer continuity*
- *Fewer repeated mistakes*
- *Learns from past*

### Trade-offs: Cons

- 미정리 시 검색 노이즈
- 저장 비용
- 오래된 메모리 문제
- *Retrieval noise if uncurated*
- *Storage cost*
- *Stale memory issues*

---

## Memory Synthesis from Execution Logs

`memory-synthesis-from-execution-logs` · [View Original →](https://agentic-patterns.com/patterns/memory-synthesis-from-execution-logs/)

### Flow (ASCII)

```plain text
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

*Task logs contain valuable learnings but are too specific; hard to know which patterns generalize.*

### Solution

구조화된 작업 다이어리를 작성하고 주기적으로 로그를 종합하여 재사용 가능한 패턴 추출

*Write structured task diaries, then periodically synthesize across logs to extract reusable patterns.*

### When to use

- 반복되는 작업 유형
- 실패로부터 학습
- 조직 메모리 구축
- *Recurring task types*
- *Learning from failures*
- *Building organizational memory*

### Trade-offs: Pros

- 패턴 발견
- 증거 기반 규칙
- *Pattern discovery*
- *Evidence-backed rules*

### Trade-offs: Cons

- 저장 공간 오버헤드
- 거짓 패턴 위험
- *Storage overhead*
- *False pattern risk*

---

## Proactive Agent State Externalization

`proactive-agent-state-externalization` · [View Original →](https://agentic-patterns.com/patterns/proactive-agent-state-externalization/)

### Flow (ASCII)

```plain text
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

*Models proactively write notes to preserve state, but self-generated summaries are often incomplete and may consume tokens better spent on task execution.*

### Solution

에이전트 자기 문서화를 위한 구조화된 템플릿과 검증을 제공하고, 외부 메모리 시스템을 폴백으로 결합.

*Provide structured templates and validation for agent self-documentation, combining agent notes with external memory systems as fallback.*

### When to use

- 장시간 개발 세션
- 다중 세션 연구 작업
- 상태 공유가 필요한 서브에이전트 조율
- *Long-running development sessions*
- *Multi-session research tasks*
- *Subagent coordination requiring state communication*

### Trade-offs: Pros

- 모델의 자연스러운 행동 활용
- 세션 연속성 확보
- 감사 추적 생성
- *Leverages natural model behavior*
- *Enables session continuity*
- *Creates audit trails*

### Trade-offs: Cons

- 진행보다 문서화에 토큰 소비 가능
- 불완전한 자기 평가 위험
- 검증 오버헤드 필요
- *May consume tokens on documentation over progress*
- *Risk of incomplete self-assessment*
- *Requires validation overhead*

---

## Curated File Context Window

`curated-file-context-window` · [View Original →](https://agentic-patterns.com/patterns/curated-file-context-window/)

### Flow (ASCII)

```plain text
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

*Loading all files into prompt exceeds token limits and introduces noise from unrelated code.*

### Solution

주요 파일과 검색 서브에이전트의 순위 결과에서 요약된 보조 파일만 로드.

*Load only primary files plus summarized secondary files from a search subagent's ranked results.*

### When to use

- 멀티파일 리팩토링 작업
- 대규모 저장소에서 기능 구현
- 환각을 최소화해야 할 때
- *Multi-file refactoring tasks*
- *Feature implementation in large repos*
- *Need to minimize hallucinations*

### Trade-offs: Pros

- 최소 프롬프트 크기, 목표 집중
- 빠른 응답, 적은 환각
- 대규모 저장소로 확장 가능
- *Minimal prompt size, on-target*
- *Faster responses, fewer hallucinations*
- *Scales to large repositories*

### Trade-offs: Cons

- 파일 검색 서비스 필요
- 순위가 부정확하면 중요 파일 누락 가능
- 인덱스 최신 상태 유지 필요
- *Requires file-search service*
- *May miss critical files if ranking is off*
- *Index needs to stay current*

---

## Agent-Powered Codebase Q&A / Onboarding

`agent-powered-codebase-qa-onboarding` · [View Original →](https://agentic-patterns.com/patterns/agent-powered-codebase-qa-onboarding/)

### Flow (ASCII)

```plain text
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

*Understanding large codebases is challenging; manual code tracing is time-consuming, especially during onboarding*

### Solution

검색/인덱싱/Q&A 능력을 갖춘 AI 에이전트가 자연어 질문에 답하며 코드 구조를 설명

*AI agent with retrieval/search/Q&A capabilities answers natural language queries about code structure and behavior*

### When to use

- 새 프로젝트에 온보딩할 때
- 복잡한 시스템 디버깅 시
- 코드 간 상호작용 파악이 필요할 때
- 특정 모듈/파일의 목적을 빠르게 이해해야 할 때
- *Onboarding to a new project*
- *Debugging complex systems*
- *Understanding component interactions*
- *Quickly grasping module/file purposes*

### Trade-offs: Pros

- 온보딩 시간 대폭 단축
- 자연어로 코드베이스 탐색 가능
- 컨텍스트 기반 정확한 답변
- *Drastically reduces onboarding time*
- *Natural language codebase exploration*
- *Context-aware accurate answers*

### Trade-offs: Cons

- 인덱싱 품질에 답변 품질 의존
- 대규모 코드베이스 인덱싱 비용
- *Answer quality depends on indexing*
- *Large codebase indexing cost*

---

# Feedback Loops (피드백 루프)

패턴 13개

---

## Background Agent with CI Feedback

`background-agent-ci` · [View Original →](https://agentic-patterns.com/patterns/background-agent-ci/)

### Flow (ASCII)

```plain text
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

*Long-running tasks tie up the editor and require developers to babysit the agent throughout execution.*

### Solution

에이전트를 비동기로 실행: 브랜치 푸시, CI 대기, 성공/실패 출력 수집, 자동 반복, 그린 시 알림

*Run agent asynchronously: push branch, wait for CI, ingest pass/fail output, iterate automatically, and notify when green.*

### When to use

- 장시간 업그레이드 또는 리팩토링 작업
- 개발자가 다른 일을 하고 싶을 때
- 모바일 시작 (예: 외출 중 테스트 수정)
- *Long-running upgrade or refactoring tasks*
- *Developer wants to work on other things*
- *Mobile kick-offs (e.g., fix tests while away)*

### Trade-offs: Pros

- 개발자가 감시에서 해방됨
- 기존 CI를 피드백 루프로 활용
- 완전 자율 반복
- *Developer freed from babysitting*
- *Uses existing CI as feedback loop*
- *Fully autonomous iteration*

### Trade-offs: Cons

- CI 연동 및 권한 필요
- 감독 없이 잘못된 방향으로 반복할 수 있음
- *Requires CI integration and permissions*
- *May iterate on wrong direction without oversight*

---

## Dogfooding with Rapid Iteration

`dogfooding-with-rapid-iteration-for-agent-improvement` · [View Original →](https://agentic-patterns.com/patterns/dogfooding-with-rapid-iteration-for-agent-improvement/)

### Flow (ASCII)

```plain text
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

*External feedback loops are slow and simulated environments miss real-world nuances for agent improvement.*

### Solution

개발팀이 자체 AI 에이전트를 매일 사용하여 빠른 반복과 솔직한 평가를 위한 긴밀한 피드백 루프 생성.

*Development team uses their own AI agent daily, creating tight feedback loops for rapid iteration and honest assessment.*

### When to use

- AI 기반 개발 도구 구축 시
- 빠른 기능 검증 필요 시
- 팀이 필터링 없는 피드백 원할 때
- *Building AI-assisted dev tools*
- *Need rapid feature validation*
- *Team wants unfiltered feedback*

### Trade-offs: Pros

- 직접적이고 즉각적인 피드백
- 실제 문제 테스트
- 빠른 반복 주기
- *Direct, immediate feedback*
- *Real-world problem testing*
- *Fast iteration cycles*

### Trade-offs: Cons

- 개발자 요구에 편향될 수 있음
- 내부 사용자 != 전체 사용자
- 팀 채택 약속 필요
- *May bias toward developer needs*
- *Internal users != all users*
- *Requires team adoption commitment*

---

## Graph of Thoughts (GoT)

`graph-of-thoughts` · [View Original →](https://agentic-patterns.com/patterns/graph-of-thoughts/)

### Flow (ASCII)

```plain text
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

*Linear Chain-of-Thought reasoning cannot handle problems with complex interdependencies requiring paths that merge, split, and recombine.*

### Solution

추론을 방향 그래프로 표현하여 생각이 분기, 집계, 개선, 반복적 개선을 위한 루프백이 가능하게 함

*Represent reasoning as a directed graph where thoughts can branch, aggregate, refine, and loop back for iterative improvement.*

### When to use

- 상호의존적 추론 단계가 있는 복잡한 문제
- 여러 경로에서 통찰 집계가 필요한 작업
- 반복적 개선과 백트래킹이 필요한 문제
- *Complex problems with interdependent reasoning steps*
- *Tasks requiring insight aggregation from multiple paths*
- *Problems needing iterative refinement and backtracking*

### Trade-offs: Pros

- 비선형 추론 패턴 처리
- 여러 경로의 통찰 결합
- 백트래킹과 개선 지원
- *Handles non-linear reasoning patterns*
- *Combines insights from multiple paths*
- *Supports backtracking and refinement*

### Trade-offs: Cons

- 상당히 높은 계산 비용
- 구현 및 디버깅이 복잡
- 단순한 문제에는 과잉
- *Significantly higher computational cost*
- *Complex to implement and debug*
- *Overkill for simple problems*

---

## Reflection Loop

`reflection-loop` · [View Original →](https://agentic-patterns.com/patterns/reflection-loop/)

### Flow (ASCII)

```plain text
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

*Without self-review, LLM outputs may be low quality or fail to meet requirements*

### Solution

생성 후 자체 평가 → 피드백 반영 → 재생성 루프를 기준 충족까지 반복

*Generate → self-evaluate → incorporate feedback → regenerate until criteria met*

### When to use

- 품질/기준 준수가 중요할 때
- 코드, 글쓰기, 추론 작업
- 명확한 평가 메트릭이 있을 때
- *Quality/compliance is critical*
- *Code, writing, reasoning tasks*
- *Clear evaluation metrics exist*

### Trade-offs: Pros

- 자동 품질 향상
- 명시적 기준 준수
- *Automatic quality improvement*
- *Explicit criteria compliance*

### Trade-offs: Cons

- 추가 연산 비용
- 메트릭 모호 시 무한루프
- *Extra computation cost*
- *Infinite loop risk with vague metrics*

---

## Spec-As-Test Feedback Loop

`spec-as-test-feedback-loop` · [View Original →](https://agentic-patterns.com/patterns/spec-as-test-feedback-loop/)

### Flow (ASCII)

```plain text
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

*Implementations can drift from specs as code evolves, causing silent divergence*

### Solution

명세에서 실행 가능한 테스트를 자동 생성하고 매 커밋마다 실행, 에이전트가 수정 PR 작성

*Auto-generate executable tests from specs and run on every commit, with agent-authored PRs for fixes*

### When to use

- 명세 우선 개발 워크플로우
- 명세-구현 동기화가 필요한 중요 시스템
- CI 환경
- *Spec-first development workflows*
- *Critical systems requiring spec-impl sync*
- *Continuous integration environments*

### Trade-offs: Pros

- 괴리를 조기에 감지
- 명세와 구현을 동기화 유지
- *Catches drift early*
- *Keeps spec and impl in lock-step*

### Trade-offs: Cons

- 높은 CI 사용량
- 느슨한 명세 문구로 인한 오탐
- *Heavy CI usage*
- *False positives with loose spec wording*

---

## Tool Use Incentivization via Reward Shaping

`tool-use-incentivization-via-reward-shaping` · [View Original →](https://agentic-patterns.com/patterns/tool-use-incentivization-via-reward-shaping/)

### Flow (ASCII)

```plain text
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

*Agents underutilize tools (compilers, linters, tests) and default to internal thinking tokens instead of invoking external tools.*

### Solution

각 중간 도구 호출에 대해 밀집된 보상 제공(컴파일 +1, 테스트 통과 +2)하여 도구 사용을 유도

*Provide dense shaped rewards for each intermediate tool invocation (+1 compile, +2 test pass) to guide policy toward tool usage.*

### When to use

- RL 기반 에이전트 훈련
- 도구 사용이 부족한 경우
- 희소한 최종 보상이 불충분
- *RL-based agent training*
- *Tool use is underutilized*
- *Sparse final rewards are insufficient*

### Trade-offs: Pros

- 밀집 피드백으로 단계별 가이드
- 도구 채택 장려
- *Denser feedback guides step-by-step*
- *Encourages tool adoption*

### Trade-offs: Cons

- 보상 엔지니어링 오버헤드
- 중간 보상 게이밍 가능성
- *Reward engineering overhead*
- *May game intermediate rewards*

---

## Coding Agent CI Feedback Loop

`coding-agent-ci-feedback-loop` · [View Original →](https://agentic-patterns.com/patterns/coding-agent-ci-feedback-loop/)

### Flow (ASCII)

```plain text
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

*Synchronous test runs block agent from parallel work, creating idle compute and inflated training times as agent babysits builds.*

### Solution

CI에 대해 에이전트 비동기 실행: 브랜치 푸시, 부분 실패 폴링, 반복적 패치, 최종 그린 시 알림

*Run agent async against CI: push branch, poll for partial failures, patch iteratively, notify on final green.*

### When to use

- 멀티파일 리팩토링 또는 기능 추가
- 반복을 차단하는 긴 테스트 스위트
- 컴퓨팅 활용률 최대화 필요 시
- *Multi-file refactors or feature additions*
- *Long test suites that block iteration*
- *Need to maximize compute utilization*

### Trade-offs: Pros

- 컴퓨팅 효율성 - 생성과 테스팅 중첩
- 대기 감소로 빠른 반복
- 최종 그린까지 자율적
- *Compute efficiency - overlaps generation and testing*
- *Faster iteration with less waiting*
- *Autonomous until final green*

### Trade-offs: Cons

- CI 불안정성이 패치를 잘못 유도할 수 있음
- 보안 - 에이전트에 CI 푸시/읽기 권한 필요
- *CI flakiness can mislead patches*
- *Security - agent needs CI push/read permissions*

---

## Inference-Healed Code Review Reward

`inference-healed-code-review-reward` · [View Original →](https://agentic-patterns.com/patterns/inference-healed-code-review-reward/)

### Flow (ASCII)

```plain text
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

*Binary 'tests passed' rewards miss nuanced code quality issues like performance regressions, style violations, and security problems.*

### Solution

품질을 하위 기준(정확성, 스타일, 성능, 보안)으로 분해하고 설명 가능한 점수를 제공하는 다기준 코드 리뷰 크리틱 사용

*Use a multi-criteria code review critic that decomposes quality into subcriteria (correctness, style, perf, security) with explainable subscores.*

### When to use

- RL 기반 코드 생성 에이전트
- 정확성 이상의 코드 품질이 중요할 때
- 코드 에이전트의 지속적 개선
- *RL-based code generation agents*
- *When code quality beyond correctness matters*
- *Continuous improvement of code agents*

### Trade-offs: Pros

- 목표 수정을 위한 설명 가능한 피드백
- 비기능적 기준을 통한 높은 코드 품질
- 인간이 읽을 수 있는 리뷰 코멘트
- *Explainable feedback for targeted fixes*
- *Higher code quality via non-functional criteria*
- *Human-readable review comments*

### Trade-offs: Cons

- 계산 오버헤드 (테스트, 린터, 벤치마크)
- 표준 변화에 따른 크리틱 모델 유지보수
- 하위 점수 집계의 복잡성
- *Compute overhead (tests, linters, benchmarks)*
- *Critic model maintenance as standards evolve*
- *Complexity in aggregating subscores*

---

## Rich Feedback Loops

`rich-feedback-loops` · [View Original →](https://agentic-patterns.com/patterns/rich-feedback-loops/)

### Flow (ASCII)

```plain text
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

*Polishing a single prompt can't cover every edge case. Agents need ground truth to self-correct*

### Solution

매 도구 호출 후 반복적이고 기계 판독 가능한 피드백(컴파일 에러, 테스트 실패, 린트) 노출. 에이전트가 진단으로 자체 디버깅

*Expose iterative, machine-readable feedback (compiler errors, test failures, lint) after every tool call. Agent uses diagnostics to self-debug*

### When to use

- 코드 생성 작업
- 검증 가능한 출력이 있는 모든 작업
- 테스트/린터 사용 가능할 때
- *Code generation tasks*
- *Any task with verifiable output*
- *When tests/linters are available*

### Trade-offs: Pros

- 자연 발생적 자체 디버깅
- 더 큰 프롬프트보다 효과적
- *Emergent self-debugging*
- *Better than bigger prompts*

### Trade-offs: Cons

- 피드백 인프라 필요
- 더 많은 반복 = 더 많은 토큰
- *Requires feedback infrastructure*
- *More iterations = more tokens*

---

## Self-Critique Evaluator Loop

`self-critique-evaluator-loop` · [View Original →](https://agentic-patterns.com/patterns/self-critique-evaluator-loop/)

### Flow (ASCII)

```plain text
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

*Human preference labels are costly and quickly become outdated as base models improve, creating a bottleneck for reward model training.*

### Solution

합성 데이터에서 부트스트랩하는 자기 학습 평가자 훈련: 후보 생성, 추론 트레이스로 판단, 자체 판단으로 파인튜닝, 반복.

*Train a self-taught evaluator that bootstraps from synthetic data: generate candidates, judge with reasoning traces, fine-tune on its own judgments, and iterate.*

### When to use

- 인간 레이블 확장 비용이 너무 높을 때
- 기본 모델이 빠르게 진화할 때
- 자동화된 품질 게이트 필요 시
- *Human labels too expensive to scale*
- *Base models evolving rapidly*
- *Need automated quality gates*

### Trade-offs: Pros

- 레이블 없이 인간 수준 평가 정확도
- 컴퓨팅과 함께 확장
- 시간이 지남에 따라 자기 개선
- *Near-human eval accuracy without labels*
- *Scales with compute*
- *Self-improving over time*

### Trade-offs: Cons

- 평가자-모델 공모 위험
- 적대적 테스트 필요
- 체계적 오류 증폭 가능
- *Risk of evaluator-model collusion*
- *Needs adversarial testing*
- *May amplify systematic errors*

---

## Self-Discover Reasoning Structures

`self-discover-reasoning-structures` · [View Original →](https://agentic-patterns.com/patterns/self-discover-reasoning-structures/)

### Flow (ASCII)

```plain text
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

*Different reasoning tasks require different thinking strategies. Fixed reasoning patterns like Chain-of-Thought may be suboptimal for diverse problems.*

### Solution

LLM이 원자적 추론 모듈을 선택하고 적응시켜 문제 특성에 맞는 작업별 추론 구조를 자동으로 발견하고 구성하도록 함.

*Enable LLMs to automatically discover and compose task-specific reasoning structures by selecting and adapting atomic reasoning modules to match the problem's characteristics.*

### When to use

- 다양한 추론 작업
- 표준 CoT 성능 부족 시
- 새로운 문제 유형
- *Diverse reasoning tasks*
- *Standard CoT underperforming*
- *Novel problem types*

### Trade-offs: Pros

- CoT 대비 최대 32% 개선
- 재사용 가능한 추론 템플릿 생성
- 새로운 문제에 적응
- *Up to 32% improvement over CoT*
- *Creates reusable reasoning templates*
- *Adapts to novel problems*

### Trade-offs: Cons

- 구조 발견 오버헤드
- 단순 문제에 과잉 설계 가능
- 작업 분석 정확도에 의존
- *Overhead for structure discovery*
- *May over-engineer simple problems*
- *Depends on task analysis accuracy*

---

## AI-Assisted Code Review

`ai-assisted-code-review-verification` · [View Original →](https://agentic-patterns.com/patterns/ai-assisted-code-review-verification/)

### Flow (ASCII)

```plain text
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

*As AI generates more code, verification becomes the bottleneck. Need to ensure semantic correctness and intent alignment, not just syntax*

### Solution

AI로 코드 변경사항을 분석하고, 이슈/요약을 제공하며, 인터랙티브 Q&A로 의도 정렬을 검증

*Use AI to analyze code changes, provide issues/summaries, and verify intent alignment through interactive Q&A*

### When to use

- AI 생성 코드의 PR 리뷰 시
- 대규모 코드베이스 변경 검토
- 명세가 모호한 작업의 결과 검증
- 팀 전체 리뷰 효율성 향상 필요 시
- *Reviewing PRs with AI-generated code*
- *Large codebase change reviews*
- *Verifying results of underspecified tasks*
- *Improving team-wide review efficiency*

### Trade-offs: Pros

- 리뷰 속도 및 효율성 향상
- AI 설명으로 이해도 증가
- 의도 정렬 검증 가능
- *Faster and more efficient reviews*
- *Better understanding via AI explanations*
- *Intent alignment verification*

### Trade-offs: Cons

- AI 분석의 정확도 의존
- 과도한 신뢰로 인한 오류 간과 위험
- *Dependent on AI analysis accuracy*
- *Risk of overlooking errors due to over-trust*

---

## Reflection Loop

`reflection` · [View Original →](https://agentic-patterns.com/patterns/reflection/)

### Flow (ASCII)

```plain text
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

*Generative models may produce subpar output if they never review or critique their own work*

### Solution

초안 생성 후 모델이 스스로 평가하고 피드백을 반영하여 반복적으로 개선

*After generating a draft, have the model grade it against a metric and refine using that feedback iteratively*

### When to use

- 품질이나 명시적 기준 준수가 중요할 때
- 글쓰기, 추론, 코드 작성 작업
- 자동 개선이 필요한 경우
- 임계값 도달까지 반복 가능할 때
- *Quality or adherence to criteria matters*
- *Writing, reasoning, or code tasks*
- *Automatic improvement is needed*
- *Can iterate until threshold is met*

### Trade-offs: Pros

- 적은 감독으로 출력 품질 향상
- 명시적 기준 대비 자가 평가 가능
- *Improves outputs with little supervision*
- *Self-evaluation against explicit criteria*

### Trade-offs: Cons

- 추가 연산 비용 발생
- 평가 지표가 잘못 정의되면 개선 정체
- *Extra compute cost*
- *May stall if metric poorly defined*

---

# Learning & Adaptation (학습 & 적응)

패턴 4개

---

## Agent Reinforcement Fine-Tuning

`agent-reinforcement-fine-tuning` · [View Original →](https://agentic-patterns.com/patterns/agent-reinforcement-fine-tuning/)

### Flow (ASCII)

```plain text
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

*Base models underperform on domain-specific tasks due to distribution shift and inefficient tool use.*

### Solution

실제 도구 호출, 커스텀 그레이더, 다단계 강화학습으로 에이전트 작업에 대해 모델을 엔드투엔드로 학습

*Train model end-to-end on agentic tasks with real tool calls, custom graders, and multi-step reinforcement.*

### When to use

- 기본 모델과의 분포 이동
- 비효율적인 도구 사용 패턴
- 100-1000개의 품질 샘플이 있을 때
- *Domain shift from base model*
- *Inefficient tool use patterns*
- *100-1000 quality samples available*

### Trade-offs: Pros

- 엔드투엔드 최적화
- 샘플 효율적 (100-1000 샘플)
- *End-to-end optimization*
- *Sample efficient (100-1000 samples)*

### Trade-offs: Cons

- 인프라 복잡성
- 신중한 보상 엔지니어링 필요
- *Infrastructure complexity*
- *Careful reward engineering needed*

---

## Compounding Engineering Pattern

`compounding-engineering-pattern` · [View Original →](https://agentic-patterns.com/patterns/compounding-engineering-pattern/)

### Flow (ASCII)

```plain text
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

*Traditional engineering has diminishing returns; AI agents repeat mistakes because learnings aren't codified.*

### Solution

각 기능 개발 시 학습 내용을 프롬프트, 커맨드, 훅에 코드화하여 다음 기능을 더 쉽게 만듦.

*Codify all learnings from each feature into prompts, commands, and hooks to make subsequent features easier.*

### When to use

- AI 에이전트로 기능 개발 시
- 새 팀원 온보딩 시
- 에이전트가 같은 실수를 반복할 때
- *Building features with AI agents*
- *Onboarding new team members*
- *Agents repeating the same mistakes*

### Trade-offs: Pros

- 시간이 지날수록 생산성 가속화
- 개인을 넘어 지식 보존
- 에이전트와 인간 온보딩 개선
- *Accelerating productivity over time*
- *Knowledge preserved beyond individuals*
- *Better agent and human onboarding*

### Trade-offs: Cons

- 초기 문서화 시간 필요
- 프롬프트 비대화 위험
- 확장 가능한 에이전트 시스템 필요
- *Upfront documentation time*
- *Risk of prompt bloat*
- *Requires extensible agent system*

---

## Skill Library Evolution

`skill-library-evolution` · [View Original →](https://agentic-patterns.com/patterns/skill-library-evolution/)

### Flow (ASCII)

```plain text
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

*Agents solve similar problems across sessions but must rediscover solutions each time, wasting tokens*

### Solution

작동하는 코드를 skills/ 디렉토리에 재사용 가능한 함수로 저장. 시간이 지남에 따라 문서화되고 테스트된 기능으로 발전

*Persist working code as reusable functions in skills/ directory. Over time, evolve into documented, tested capabilities*

### When to use

- 세션 간 반복적인 문제 해결
- 조직이 에이전트 역량 축적 원할 때
- 코드 재사용이 가치 있을 때
- *Repetitive problem-solving across sessions*
- *Organization wants agents to build capability over time*
- *Code reuse is valuable*

### Trade-offs: Pros

- 시간에 따른 역량 축적
- 토큰 소비 감소
- *Builds agent capability over time*
- *Reduces token consumption*

### Trade-offs: Cons

- 조직화하는 노력 필요
- 스킬이 오래될 수 있음
- *Requires discipline to organize*
- *Skills can become stale*

---

## Variance-Based RL Sample Selection

`variance-based-rl-sample-selection` · [View Original →](https://agentic-patterns.com/patterns/variance-based-rl-sample-selection/)

### Flow (ASCII)

```plain text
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

*Zero-variance samples (always correct or always wrong) provide no learning signal, wasting compute in RL training.*

### Solution

샘플당 여러 번 기준 평가 실행, 분산 플롯, 모델이 때때로 성공하는 고분산 샘플 우선순위

*Run multiple baseline evals per sample, plot variance, prioritize high-variance samples where model sometimes succeeds.*

### When to use

- 제한된 예산의 RL 훈련
- 데이터셋에 해결됨/해결불가 샘플이 많을 수 있음
- 개선 잠재력 추정 필요
- *RL training with limited budget*
- *Dataset may contain many solved/unsolvable samples*
- *Need to estimate improvement potential*

### Trade-offs: Pros

- 데이터 효율성 - 학습 가능한 샘플에 집중
- 예측 가능 - 훈련 전 잠재력 추정
- *Data efficiency - focus on learnable samples*
- *Predictive - estimate potential before training*

### Trade-offs: Cons

- 선행 평가 비용 (3-5배 기준선)
- 훈련 중 분산 변화
- *Upfront eval cost (3-5x baselines)*
- *Variance changes during training*

---

# Orchestration & Control (오케스트레이션 & 제어)

패턴 32개

---

## Sub-Agent Spawning

`sub-agent-spawning` · [View Original →](https://agentic-patterns.com/patterns/sub-agent-spawning/)

### Flow (ASCII)

```plain text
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

*Large multi-file tasks overflow main agent's context window, exceeding reasoning budget*

### Solution

독립된 서브에이전트를 생성하여 병렬로 분산 작업 후 결과 취합

*Spawn independent sub-agents to work in parallel, then merge results*

### When to use

- 멀티파일 수정 (10개 이상)
- 독립적으로 분할 가능한 작업
- 순차 처리로는 너무 느릴 때
- *Multi-file edits (10+ files)*
- *Independently partitionable tasks*
- *Sequential processing too slow*

### Trade-offs: Pros

- 병렬 처리로 속도 향상
- 컨텍스트 격리
- *Faster via parallel execution*
- *Context isolation*

### Trade-offs: Cons

- 에이전트 간 조율 복잡도
- 결과 병합 비용
- *Coordination complexity*
- *Merge overhead*

---

## Action-Selector Pattern

`action-selector-pattern` · [View Original →](https://agentic-patterns.com/patterns/action-selector-pattern/)

### Flow (ASCII)

```plain text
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

*Untrusted input can hijack agent reasoning when tool feedback re-enters context window.*

### Solution

LLM을 요청을 사전 승인된 액션으로 매핑하는 데만 사용하고, 도구 출력은 모델에 피드백하지 않음

*Use LLM only to map requests to pre-approved actions; no tool outputs fed back to the model.*

### When to use

- 고보안 환경
- 고객 서비스 봇
- 제한된 액션 세트 (키오스크, 라우터)
- *High-security environments*
- *Customer service bots*
- *Limited action sets (kiosks, routers)*

### Trade-offs: Pros

- 프롬프트 인젝션에 거의 면역
- 감사가 매우 쉬움
- *Near-immunity to prompt injection*
- *Trivial to audit*

### Trade-offs: Cons

- 유연성 제한
- 새 기능 추가 시 코드 수정 필요
- *Limited flexibility*
- *New capabilities require code updates*

---

## Autonomous Workflow Agent Architecture

`autonomous-workflow-agent-architecture` · [View Original →](https://agentic-patterns.com/patterns/autonomous-workflow-agent-architecture/)

### Flow (ASCII)

```plain text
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

*Complex engineering workflows require extensive human oversight, with manual coordination, monitoring, and intervention at each step.*

### Solution

tmux 세션 관리, 지능형 모니터링, 컨텍스트 인식 오류 복구를 갖춘 컨테이너화된 에이전트로 자율적 다단계 실행

*Containerized agents with tmux session management, intelligent monitoring, and context-aware error recovery for autonomous multi-step execution.*

### When to use

- 모델 훈련 및 평가 파이프라인
- 인프라 프로비저닝 및 구성
- 다단계 배포 워크플로우
- *Model training and evaluation pipelines*
- *Infrastructure provisioning and configuration*
- *Multi-stage deployment workflows*

### Trade-offs: Pros

- 워크플로우 실행에서 1.2-1.4배 속도 향상
- 일상적인 단계에서 사람 개입 감소
- 포괄적인 자동 로깅
- *1.2-1.4x speedup in workflow execution*
- *Reduced human intervention for routine steps*
- *Comprehensive automatic logging*

### Trade-offs: Cons

- 새로운 실패 시나리오 처리에 제한
- 긴 워크플로우의 컨텍스트 윈도우 제약
- 컨테이너와 모니터링 설정의 복잡성
- *Limited handling of novel failure scenarios*
- *Context window constraints for long workflows*
- *Setup complexity for containers and monitoring*

---

## Continuous Autonomous Task Loop

`continuous-autonomous-task-loop-pattern` · [View Original →](https://agentic-patterns.com/patterns/continuous-autonomous-task-loop-pattern/)

### Flow (ASCII)

```plain text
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

*Manual task orchestration—selection, commits, rate-limit handling—interrupts developer flow.*

### Solution

작업당 새 컨텍스트, 자동 커밋, 지능형 백오프를 갖춘 지속 루프 구현.

*Implement continuous loop with fresh context per task, auto-commits, and intelligent backoff.*

### When to use

- TODO 리스트 일괄 처리
- 야간 자율 개발
- 명확히 정의된 개별 작업
- *Batch processing TODO lists*
- *Overnight autonomous development*
- *Discrete, well-defined tasks*

### Trade-offs: Pros

- 완전한 자율성
- 작업당 새로운 컨텍스트
- 레이트 리밋 우아하게 처리
- *Complete autonomy*
- *Fresh context per task*
- *Handles rate limits gracefully*

### Trade-offs: Cons

- 인간 감독 감소
- 높은 권한 요구
- 실행 폭주 위험
- *Reduced human oversight*
- *Elevated permission requirements*
- *Risk of runaway execution*

---

## Distributed Execution with Cloud Workers

`distributed-execution-cloud-workers` · [View Original →](https://agentic-patterns.com/patterns/distributed-execution-cloud-workers/)

### Flow (ASCII)

```plain text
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

*Single-session AI agent execution cannot scale to meet enterprise team demands with multiple simultaneous code changes.*

### Solution

Git worktree와 클라우드 워커를 사용하여 중앙 조율로 여러 Claude 세션을 병렬 실행.

*Run multiple Claude sessions in parallel using git worktrees and cloud workers with centralized coordination.*

### When to use

- 팀 전체 코드 마이그레이션
- 병렬 기능 개발
- 대규모 인프라 변경
- *Team-wide code migrations*
- *Parallel feature development*
- *Large-scale infrastructure changes*

### Trade-offs: Pros

- 10x-100x 병렬화 속도 향상
- 기업 팀 규모 확장
- 중앙 집중 모니터링
- *10x-100x parallelization speedup*
- *Scales to enterprise teams*
- *Centralized monitoring*

### Trade-offs: Cons

- 상당한 인프라 복잡도
- 머지 충돌 오버헤드
- 더 높은 병렬 모델 비용
- *Significant infrastructure complexity*
- *Merge conflict overhead*
- *Higher parallel model costs*

---

## Feature List as Immutable Contract

`feature-list-as-immutable-contract` · [View Original →](https://agentic-patterns.com/patterns/feature-list-as-immutable-contract/)

### Flow (ASCII)

```plain text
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

*Long-running agents declare premature victory, delete tests to pass, or lose track of requirements across sessions.*

### Solution

모든 기능을 불변 JSON으로 미리 정의하여 에이전트가 완료 표시만 할 수 있고 수정이나 삭제는 불가능하게 함

*Define all features upfront in an immutable JSON that agents can mark complete but cannot modify or delete.*

### When to use

- 명확한 요구사항이 있는 완전한 애플리케이션 구축
- 여러 에이전트 세션에 걸친 프로젝트
- 에이전트 책임 추적이 중요할 때
- *Building complete applications with known requirements*
- *Projects spanning many agent sessions*
- *When agent accountability is critical*

### Trade-offs: Pros

- 조기 완료 선언 방지
- '삭제로 통과' 공격 차단
- 측정 가능한 진행률 (Y개 중 X개)
- *Prevents premature completion claims*
- *Eliminates 'pass by deletion' attacks*
- *Measurable progress (X of Y features)*

### Trade-offs: Cons

- 사전 기능 명세 필요
- 변경되는 요구사항에 경직적
- 탐색적 작업에 부적합
- *Requires upfront feature specification*
- *Rigid for changing requirements*
- *Not suitable for exploratory work*

---

## Iterative Multi-Agent Brainstorming

`iterative-multi-agent-brainstorming` · [View Original →](https://agentic-patterns.com/patterns/iterative-multi-agent-brainstorming/)

### Flow (ASCII)

```plain text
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

*Single agent gets stuck in local optimum or fails to explore diverse solutions for complex problems.*

### Solution

서로 다른 관점의 에이전트들을 병렬 생성하여 브레인스토밍 후 최선의 아이디어 종합

*Spawn multiple agents with different perspectives to brainstorm in parallel, then synthesize best ideas.*

### When to use

- 창의적 아이디어 도출
- 복잡한 리팩토링 결정
- 디자인 탐색
- *Creative ideation tasks*
- *Complex refactoring decisions*
- *Design exploration*

### Trade-offs: Pros

- 다양한 관점
- 국소 최적 회피
- *Diverse perspectives*
- *Avoids local optima*

### Trade-offs: Cons

- 높은 토큰 비용
- 종합 복잡도
- *Higher token cost*
- *Synthesis complexity*

---

## Multi-Model Orchestration for Complex Edits

`multi-model-orchestration-for-complex-edits` · [View Original →](https://agentic-patterns.com/patterns/multi-model-orchestration-for-complex-edits/)

### Flow (ASCII)

```plain text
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

*A single model may not be optimal for all sub-tasks in complex operations like multi-file code editing.*

### Solution

여러 전문 모델을 파이프라인화: 검색 모델(컨텍스트), 생성 모델(편집), 적용 모델(변경사항)

*Pipeline multiple specialized models: retrieval model for context, generation model for edits, and application model for changes.*

### When to use

- 멀티파일 코드 편집 작업
- 서로 다른 스킬이 필요한 복잡한 작업
- 검색, 생성, 적용 단계가 구분되는 작업
- *Multi-file code editing tasks*
- *Complex operations requiring different skills*
- *Tasks with distinct retrieval, generation, and application phases*

### Trade-offs: Pros

- 각 모델의 강점 활용
- 단일 모델보다 안정적인 결과
- *Leverages each model's strengths*
- *More robust outcomes than single model*

### Trade-offs: Cons

- 오케스트레이션 복잡성
- 다중 모델 호출로 인한 지연
- *Orchestration complexity*
- *Latency from multiple model calls*

---

## Plan-Then-Execute Pattern

`plan-then-execute-pattern` · [View Original →](https://agentic-patterns.com/patterns/plan-then-execute-pattern/)

### Flow (ASCII)

```plain text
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

*If tool outputs alter choice of later actions, injected instructions may redirect agent toward malicious steps*

### Solution

계획 단계(신뢰할 수 없는 데이터 보기 전 고정 시퀀스)와 실행 단계(컨트롤러가 정확한 시퀀스 실행)로 분리

*Split into Plan phase (fixed sequence before seeing untrusted data) and Execute phase (controller runs exact sequence)*

### When to use

- 이메일 & 캘린더 봇
- SQL 어시스턴트
- 액션 집합은 정해져 있지만 파라미터가 변하는 작업
- *Email & calendar bots*
- *SQL assistants*
- *Tasks where action set is known but params vary*

### Trade-offs: Pros

- 강력한 제어 흐름 무결성
- 복잡한 작업에서 2-3배 성공률
- *Strong control-flow integrity*
- *2-3x success rates for complex tasks*

### Trade-offs: Cons

- 출력 내용은 여전히 오염될 수 있음
- 동적 작업에는 덜 유연함
- *Output content can still be poisoned*
- *Less flexible for dynamic tasks*

---

## Self-Rewriting Meta-Prompt Loop

`self-rewriting-meta-prompt-loop` · [View Original →](https://agentic-patterns.com/patterns/self-rewriting-meta-prompt-loop/)

### Flow (ASCII)

```plain text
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

*Static system prompts become stale as agents encounter new tasks and edge cases*

### Solution

에이전트가 각 상호작용 후 반성과 검증을 통해 자체 시스템 프롬프트를 다시 작성하도록 함

*Let the agent rewrite its own system prompt after each interaction through reflection and validation*

### When to use

- 에이전트가 반복적인 실패를 경험할 때
- 프롬프트에 잦은 사소한 수정이 필요할 때
- 인간 개입 없이 지속적 학습이 필요할 때
- *Agent encounters recurring failures*
- *Prompt needs frequent minor tweaks*
- *Continuous learning without human intervention*

### Trade-offs: Pros

- 새로운 시나리오에 빠른 적응
- 사소한 조정에 인간 개입 불필요
- *Rapid adaptation to new scenarios*
- *No human in the loop for minor tweaks*

### Trade-offs: Cons

- 드리프트나 탈옥 위험
- 강력한 가드레일 필요
- *Risk of drift or jailbreak*
- *Requires strong guardrails*

---

## Three-Stage Perception Architecture

`three-stage-perception-architecture` · [View Original →](https://agentic-patterns.com/patterns/three-stage-perception-architecture/)

### Flow (ASCII)

```plain text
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

*Monolithic agents mixing perception, reasoning, and action are hard to debug, extend, or scale independently.*

### Solution

워크플로우를 세 단계로 분리: Perception(입력 정규화), Processing(추론), Action(실행)

*Separate workflow into three stages: Perception (input normalization), Processing (reasoning), and Action (execution).*

### When to use

- 복잡한 멀티모달 입력
- 컴포넌트별 독립 스케일링 필요
- 단계별 팀 협업
- *Complex multi-modal inputs*
- *Need independent component scaling*
- *Team collaboration per stage*

### Trade-offs: Pros

- 깔끔한 관심사 분리
- 더 나은 에러 격리
- *Clean separation of concerns*
- *Better error isolation*

### Trade-offs: Cons

- 간단한 작업에 추가 복잡도
- 단계 전환 시 지연
- *Additional complexity for simple tasks*
- *Latency from stage transitions*

---

## Agent-Driven Research

`agent-driven-research` · [View Original →](https://agentic-patterns.com/patterns/agent-driven-research/)

### Flow (ASCII)

```plain text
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

*Traditional research lacks ability to adapt search strategies based on emerging results dynamically.*

### Solution

에이전트가 독립적으로 쿼리를 생성하고, 검색을 실행하고, 결과를 분석하고, 만족할 때까지 반복하도록 함

*Let agents independently formulate queries, execute searches, analyze results, and iterate until satisfied.*

### When to use

- 복잡한 리서치 질문
- 다중 소스 정보 수집
- 적응적 검색이 필요할 때
- *Complex research questions*
- *Multi-source information gathering*
- *Adaptive search needed*

### Trade-offs: Pros

- 적응적 검색 전략
- 자율적인 반복
- *Adaptive search strategies*
- *Autonomous iteration*

### Trade-offs: Cons

- 명백한 소스를 놓칠 수 있음
- 반복에 따른 토큰 비용
- *May miss obvious sources*
- *Token cost for iterations*

---

## Discrete Phase Separation

`discrete-phase-separation` · [View Original →](https://agentic-patterns.com/patterns/discrete-phase-separation/)

### Flow (ASCII)

```plain text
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

*Simultaneous research, planning, and implementation causes context contamination and degraded output.*

### Solution

워크플로우를 격리된 단계(리서치, 계획, 실행)로 나누고 정제된 결론만 전달.

*Break workflow into isolated phases (Research, Plan, Execute) with clean handoffs of distilled conclusions.*

### When to use

- 배경 리서치가 필요한 복잡한 기능
- 아키텍처 결정이 필요한 리팩토링 프로젝트
- 리서치와 구현 혼합이 품질 저하 시
- *Complex features needing background research*
- *Refactoring projects with architectural decisions*
- *Mixing research and implementation hurts quality*

### Trade-offs: Pros

- 단계별 높은 품질
- 컨텍스트 오염 방지
- 모델별 강점 활용
- *Higher quality per phase*
- *Prevents context contamination*
- *Leverages model-specific strengths*

### Trade-offs: Cons

- 명시적 단계 관리 필요
- 간단한 작업에는 느리게 느껴짐
- 총 토큰 사용량 증가
- *Requires explicit phase management*
- *Feels slower for simple tasks*
- *Higher total token usage*

---

## Dual LLM Pattern

`dual-llm-pattern` · [View Original →](https://agentic-patterns.com/patterns/dual-llm-pattern/)

### Flow (ASCII)

```plain text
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

*A privileged agent that sees untrusted text AND wields tools can be coerced into dangerous calls.*

### Solution

권한 LLM(계획/도구, 원시 데이터 없음)과 격리 LLM(데이터 읽기, 도구 없음)으로 분리, 데이터는 심볼릭 변수로 전달.

*Split into Privileged LLM (plans/tools, no raw data) and Quarantined LLM (reads data, no tools), passing data as symbolic variables.*

### When to use

- 이메일/캘린더 어시스턴트
- 사용자 데이터 처리 예약 에이전트
- API 기반 챗봇
- *Email/calendar assistants*
- *Booking agents handling user data*
- *API-powered chatbots*

### Trade-offs: Pros

- 명확한 신뢰 경계
- 정적 분석과 호환
- 인젝션 공격 방지
- *Clear trust boundary*
- *Compatible with static analysis*
- *Prevents injection attacks*

### Trade-offs: Cons

- 복잡도 증가
- 두 모델 간 디버깅 어려움
- 변수 매핑 오버헤드
- *Increased complexity*
- *Debugging across two models*
- *Variable mapping overhead*

---

## Inference-Time Scaling

`inference-time-scaling` · [View Original →](https://agentic-patterns.com/patterns/inference-time-scaling/)

### Flow (ASCII)

```plain text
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

*Once trained, model performance is fixed. We cannot 'think harder' by allocating more compute for challenging problems.*

### Solution

추론 시 추가 계산을 동적으로 할당: 여러 후보 생성, 확장된 추론 수행, 출력 반복 및 개선

*Allocate additional inference compute dynamically: generate multiple candidates, perform extended reasoning, iterate and refine outputs.*

### When to use

- 품질이 중요한 복잡한 추론 작업
- 검증 가능한 해결책이 있는 문제
- 정확도를 위해 지연이 허용될 때
- *Complex reasoning tasks where quality matters*
- *Problems with verifiable solutions*
- *When latency is acceptable for accuracy*

### Trade-offs: Pros

- 어려운 작업에서 성능 극적 향상
- 더 큰 모델보다 비용 효율적
- 난이도별 동적 리소스 할당
- *Dramatically improves performance on hard tasks*
- *More cost-effective than larger models*
- *Dynamic resource allocation by difficulty*

### Trade-offs: Cons

- 응답 지연 증가
- 추론 비용 증가
- 임계점 이후 수확 체감
- *Increased latency for responses*
- *Higher inference costs*
- *Diminishing returns beyond thresholds*

---

## Language Agent Tree Search (LATS)

`language-agent-tree-search-lats` · [View Original →](https://agentic-patterns.com/patterns/language-agent-tree-search-lats/)

### Flow (ASCII)

```plain text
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

*Linear reasoning (ReACT) gets stuck in local optima on complex tasks requiring strategic exploration.*

### Solution

Monte Carlo 트리 탐색(MCTS)을 LLM과 결합하여 행동 생성, 평가, 역전파 수행

*Apply Monte Carlo Tree Search (MCTS) with LLM for action generation, evaluation, and backpropagation.*

### When to use

- 다단계 추론
- 전략적 계획
- 복수의 유효한 접근법
- *Multi-step reasoning*
- *Strategic planning*
- *Multiple valid approaches*

### Trade-offs: Pros

- 체계적 탐색
- ReACT 대비 성능 향상
- *Systematic exploration*
- *Outperforms ReACT*

### Trade-offs: Cons

- 높은 LLM 호출 비용
- 파라미터 튜닝 필요
- *High LLM call cost*
- *Parameter tuning*

---

## Opponent Processor / Multi-Agent Debate

`opponent-processor-multi-agent-debate` · [View Original →](https://agentic-patterns.com/patterns/opponent-processor-multi-agent-debate/)

### Flow (ASCII)

```plain text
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

*Single-agent decisions suffer from confirmation bias, limited perspectives, and unexamined assumptions.*

### Solution

서로 다른 목표를 가진 대립 에이전트를 생성하여 토론하게 함으로써 사각지대와 미고려 대안을 발견

*Spawn opposing agents with different goals to debate each other, surfacing blind spots and unconsidered alternatives.*

### When to use

- 균형 잡힌 관점이 필요한 결정
- 면밀한 검토가 필요한 중요한 선택
- 확증 편향에 취약한 작업
- *Decisions requiring balanced perspectives*
- *High-stakes choices needing scrutiny*
- *Tasks prone to confirmation bias*

### Trade-offs: Pros

- 적대적 압박을 통한 편향 감소
- 사각지대와 트레이드오프 발견
- *Reduces bias through adversarial pressure*
- *Surfaces blind spots and trade-offs*

### Trade-offs: Cons

- 2배 이상의 토큰 비용
- 해결 메커니즘 없이는 교착 가능
- *2x+ token cost*
- *May deadlock without resolution mechanism*

---

## Progressive Autonomy with Model Evolution

`progressive-autonomy-with-model-evolution` · [View Original →](https://agentic-patterns.com/patterns/progressive-autonomy-with-model-evolution/)

### Flow (ASCII)

```plain text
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

*Agent scaffolding built for older models becomes unnecessary overhead as models improve, creating prompt bloat, wasted tokens, and maintenance burden.*

### Solution

모델 성능 향상에 따라 스캐폴딩을 적극적으로 제거. 시스템 프롬프트와 오케스트레이션 로직을 정기 감사하여 새 모델이 내재화한 것들 제거.

*Actively remove scaffolding as models become more capable. Regularly audit system prompts and orchestration logic to eliminate what newer models have internalized.*

### When to use

- 새 모델 릴리스 시
- 시스템 프롬프트가 필요 이상으로 길 때
- 단순 작업에 복잡한 오케스트레이션
- *New model releases available*
- *System prompts exceeding necessary length*
- *Complex orchestration for simple tasks*

### Trade-offs: Pros

- 토큰 비용 절감
- 실행 속도 향상
- 유지보수 단순화
- *Reduced token costs*
- *Faster execution*
- *Simpler maintenance*

### Trade-offs: Cons

- 품질 검증 테스트 필요
- 모델 버전별 다른 설정 필요 가능
- 명시적 제어력 상실
- *Requires testing for quality validation*
- *May need different configs per model version*
- *Loss of explicit control*

---

## Specification-Driven Agent Development

`specification-driven-agent-development` · [View Original →](https://agentic-patterns.com/patterns/specification-driven-agent-development/)

### Flow (ASCII)

```plain text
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

*Hand-crafted prompts leave room for ambiguity; agents can over-interpret or conflict with stakeholder intent*

### Solution

공식 명세 파일을 에이전트의 주요 입력 및 진실의 원천으로 사용하고, 명세 편집을 통해서만 반복 작업

*Use a formal spec file as the agent's primary input and source of truth, iterating only by editing the spec*

### When to use

- 복잡한 다단계 기능 개발
- 감사 친화적이고 반복 가능한 워크플로우
- 명확한 계약이 필요한 팀 협업
- *Complex multi-step feature development*
- *Audit-friendly, repeatable workflows*
- *Team collaboration requiring clear contracts*

### Trade-offs: Pros

- 반복 가능, 감사 친화적, 쉬운 diff
- 명세에 대한 명확한 산출물 추적성
- *Repeatable, audit-friendly, easy diffing*
- *Clear artifact traceability to spec*

### Trade-offs: Cons

- 사전 명세 작성 노력 필요
- 명세 형식에 익숙하지 않은 팀의 학습 곡선
- *Up-front spec writing effort*
- *Ramp-up for teams new to spec formats*

---

## Tool Capability Compartmentalization

`tool-capability-compartmentalization` · [View Original →](https://agentic-patterns.com/patterns/tool-capability-compartmentalization/)

### Flow (ASCII)

```plain text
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

*Mix-and-match tools combining data readers, web fetchers, and writers amplify prompt-injection attack chains.*

### Solution

도구를 reader/processor/writer 마이크로 도구로 분리하고 격리된 권한과 명시적 호출별 동의 적용

*Split tools into reader/processor/writer micro-tools with isolated permissions and explicit per-call consent.*

### When to use

- 도구가 개인 데이터 처리
- 여러 기능 유형 결합
- 보안이 최우선
- *Tools handle private data*
- *Multiple capability types combined*
- *Security is high priority*

### Trade-offs: Pros

- 세밀한 보안 제어
- 모듈형 아키텍처와 잘 어울림
- *Fine-grained security control*
- *Plays well with modular architectures*

### Trade-offs: Cons

- 추가 도구 오버헤드
- 시간이 지나면 권한 비대화
- *More tooling overhead*
- *Permission creep over time*

---

## Disposable Scaffolding Over Durable Features

`disposable-scaffolding-over-durable-features` · [View Original →](https://agentic-patterns.com/patterns/disposable-scaffolding-over-durable-features/)

### Flow (ASCII)

```plain text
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

*Complex features built around models become obsolete when next-gen models perform those tasks natively.*

### Solution

도구를 임시 스캐폴딩으로 취급; 폐기될 것을 예상하고 가장 단순한 솔루션 구축.

*Treat tooling as temporary scaffolding; build simplest solutions expecting they will be discarded.*

### When to use

- 모델 보완 기능 구축 시
- 빠른 모델 개선 주기
- 장기 투자보다 제품 민첩성이 필요할 때
- *Building model-compensating features*
- *Rapid model improvement cycles*
- *Need product agility over long-term investment*

### Trade-offs: Pros

- 새 모델에 빠른 적응
- 낮은 엔지니어링 투자 리스크
- 우회 방법 대신 고유 가치에 집중
- *Fast adaptation to new models*
- *Lower engineering investment risk*
- *Focus on unique value, not workarounds*

### Trade-offs: Cons

- 낭비처럼 느껴질 수 있음
- 과잉 엔지니어링 피하기 위해 훈련 필요
- 청소하지 않으면 기술 부채 누적
- *May feel wasteful*
- *Requires discipline to avoid over-engineering*
- *Tech debt accumulates if not cleaned*

---

## Explicit Posterior-Sampling Planner

`explicit-posterior-sampling-planner` · [View Original →](https://agentic-patterns.com/patterns/explicit-posterior-sampling-planner/)

### Flow (ASCII)

```plain text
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

*Agents relying on ad-hoc heuristics explore poorly, wasting tokens and API calls on dead ends.*

### Solution

PSRL 알고리즘 내장: 태스크 모델에 대한 베이지안 사후 분포 유지, 모델 샘플링, 최적 계획 계산, 실행, 사후 분포 업데이트.

*Embed PSRL algorithm: maintain Bayesian posterior over task models, sample model, compute optimal plan, execute, update posterior.*

### When to use

- 탐색 중심 태스크
- 다단계 의사결정
- 원칙적인 탐색 필요
- *Exploration-heavy tasks*
- *Multi-step decision making*
- *Need principled exploration*

### Trade-offs: Pros

- 원칙적인 탐색
- 효율적인 토큰 사용
- 이론적 보장
- *Principled exploration*
- *Efficient token usage*
- *Theoretical guarantees*

### Trade-offs: Cons

- 구현 복잡도
- 사후 분포 계산 비용
- RL 전문 지식 필요
- *Implementation complexity*
- *Posterior computation cost*
- *Requires RL expertise*

---

## Initializer-Maintainer Dual Agent

`initializer-maintainer-dual-agent` · [View Original →](https://agentic-patterns.com/patterns/initializer-maintainer-dual-agent/)

### Flow (ASCII)

```plain text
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

*Single-agent approaches either over-engineer each session (wasting setup time) or under-invest in foundations (causing drift and confusion).*

### Solution

두 개의 특화된 에이전트 사용: 초기화 에이전트가 기반을 한 번 만들고(기능, 환경, 추적), 유지보수 에이전트가 세션 간 점진적 개발 담당

*Use two specialized agents: Initializer creates foundations once (features, env, tracking); Maintainer handles incremental development across sessions.*

### When to use

- 여러 세션이 필요한 프로젝트 (수일/수주)
- 50개 이상 기능이 있는 복잡한 애플리케이션
- 세션 간 컨텍스트 손실이 비용이 클 때
- *Projects requiring many sessions (days/weeks)*
- *Complex applications with 50+ features*
- *When context loss between sessions is costly*

### Trade-offs: Pros

- 설정과 실행의 명확한 분리
- 세션 부트스트래핑으로 컨텍스트 손실 방지
- 효과적인 인간 팀 관행 반영
- *Clear separation of setup vs execution*
- *Session bootstrapping prevents context loss*
- *Mirrors effective human team practices*

### Trade-offs: Cons

- 사전 기능 명세 필요
- 두 개의 프롬프트/설정 유지 필요
- 작은 단일 세션 작업에는 오버헤드
- *Requires upfront feature specification*
- *Two prompts/configs to maintain*
- *Overhead for small single-session tasks*

---

## LLM Map-Reduce Pattern

`llm-map-reduce-pattern` · [View Original →](https://agentic-patterns.com/patterns/llm-map-reduce-pattern/)

### Flow (ASCII)

```plain text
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

*Single poisoned document can manipulate global reasoning if all data processed in one context.*

### Solution

Map: 샌드박스된 LLM이 각 문서를 독립 처리. Reduce: 정제된 출력만 집계

*Map: sandboxed LLMs process each doc independently. Reduce: aggregate only sanitized outputs.*

### When to use

- 신뢰할 수 없는 문서 처리
- 파일 분류/트리아지
- N-to-1 결정
- *Processing untrusted docs*
- *File triage/classification*
- *N-to-1 decisions*

### Trade-offs: Pros

- 오염된 항목 격리
- 확장 가능한 병렬 처리
- *Poisoned item isolated*
- *Scalable parallelism*

### Trade-offs: Cons

- 출력 검증 필요
- 오케스트레이션 오버헤드
- *Output validation needed*
- *Orchestration overhead*

---

## Oracle and Worker Multi-Model

`oracle-and-worker-multi-model` · [View Original →](https://agentic-patterns.com/patterns/oracle-and-worker-multi-model/)

### Flow (ASCII)

```plain text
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

*Single model creates trade-off between capability and cost. Powerful models are expensive for routine tasks.*

### Solution

2단계 시스템: 빠른 Worker(Sonnet)가 대량 작업 처리, 비싼 Oracle(o3/Gemini)은 고수준 추론과 디버깅에만 사용

*Two-tier system: fast Worker (Sonnet) handles bulk tasks, expensive Oracle (o3/Gemini) reserved for high-level reasoning and debugging.*

### When to use

- 일상적 작업과 복잡한 작업이 혼재
- 비용 최적화가 중요한 경우
- Worker가 막힐 수 있는 작업
- *Mix of routine and complex tasks*
- *Cost optimization is important*
- *Tasks where worker may get stuck*

### Trade-offs: Pros

- 프론티어 모델의 비용 효율적 사용
- 전문화된 AI 팀 접근방식
- *Cost-efficient use of frontier models*
- *Specialized AI team approach*

### Trade-offs: Cons

- 오케스트레이션 복잡성
- 모델 전환으로 인한 지연
- *Orchestration complexity*
- *Latency from model switching*

---

## Progressive Complexity Escalation

`progressive-complexity-escalation` · [View Original →](https://agentic-patterns.com/patterns/progressive-complexity-escalation/)

### Flow (ASCII)

```plain text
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

*Deploying agents with overly ambitious capabilities from day one leads to unreliable outputs, failed implementations, and safety risks from autonomous high-stakes operations.*

### Solution

저복잡도 고신뢰 작업부터 시작하여, 모델 개선과 신뢰 구축에 따라 능력 티어를 통해 점진적으로 복잡한 기능 잠금 해제.

*Start with low-complexity, high-reliability tasks and progressively unlock more complex capabilities as models improve and trust is established through capability tiers.*

### When to use

- 프로덕션 에이전트 배포 시
- 고위험 또는 규제 도메인
- 내부 자동화 도구 구축
- *Deploying agents into production*
- *High-stakes or regulated domains*
- *Building internal automation tools*

### Trade-offs: Pros

- 제한된 폭발 반경으로 위험 완화
- 이해관계자 신뢰 구축
- 우아한 성능 저하
- *Risk mitigation via limited blast radius*
- *Builds stakeholder confidence*
- *Graceful degradation*

### Trade-offs: Cons

- 전체 자동화 이점 지연
- 티어 관리 복잡성
- 승격 마찰
- *Delayed full automation benefits*
- *Tier management complexity*
- *Promotion friction*

---

## Stop Hook Auto-Continue Pattern

`stop-hook-auto-continue-pattern` · [View Original →](https://agentic-patterns.com/patterns/stop-hook-auto-continue-pattern/)

### Flow (ASCII)

```plain text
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

*Agents complete turns even when tasks are not truly done (tests fail, checks incomplete)*

### Solution

각 턴 후 성공 기준을 확인하는 stop hook 사용; 기준 통과까지 에이전트 자동 계속 실행

*Use stop hooks to check success criteria after each turn; auto-continue agent until criteria pass*

### When to use

- 테스트 주도 개발 워크플로우
- 자율적 작업 완료가 필요할 때
- 샌드박스/컨테이너화된 환경
- *Test-driven development workflows*
- *Autonomous task completion required*
- *Sandboxed/containerized environments*

### Trade-offs: Pros

- 진정한 작업 완료 보장
- 수동 재프롬프트 불필요
- *True task completion guaranteed*
- *No manual re-prompting needed*

### Trade-offs: Cons

- 무한 루프 위험
- 타임아웃 없으면 비용 폭주
- *Risk of infinite loops*
- *Runaway costs without timeout*

---

## Tree-of-Thought Reasoning

`tree-of-thought-reasoning` · [View Original →](https://agentic-patterns.com/patterns/tree-of-thought-reasoning/)

### Flow (ASCII)

```plain text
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

*Linear chain-of-thought reasoning gets stuck on complex problems, missing alternatives or failing to backtrack.*

### Solution

중간 사고의 탐색 트리를 탐색하고, 여러 단계를 확장하며, 커밋 전에 부분 솔루션을 평가

*Explore a search tree of intermediate thoughts, expand multiple steps, evaluate partial solutions before committing.*

### When to use

- 복잡한 퍼즐 또는 계획 작업
- 여러 유효한 접근법 존재
- 역추적이 필요할 수 있음
- *Complex puzzles or planning tasks*
- *Multiple valid approaches exist*
- *Backtracking may be needed*

### Trade-offs: Pros

- 더 많은 가능성 탐색
- 어려운 작업에서 신뢰성 향상
- *Covers more possibilities*
- *Improves reliability on hard tasks*

### Trade-offs: Cons

- 높은 계산 비용
- 좋은 스코어링 방법 필요
- *Higher compute cost*
- *Needs good scoring method*

---

## Inversion of Control

`inversion-of-control` · [View Original →](https://agentic-patterns.com/patterns/inversion-of-control/)

### Flow (ASCII)

```plain text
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

*Traditional 'prompt-as-puppeteer' workflows force humans to spell out every step, limiting scale and creativity.*

### Solution

에이전트에게 도구와 고수준 목표를 주고 오케스트레이션을 결정하게 함. 인간은 가드레일(10%)을 제공하고 에이전트가 실행(87%)을 담당

*Give the agent tools plus a high-level goal and let it decide orchestration. Humans supply guard-rails (10%) while agent handles execution (87%).*

### When to use

- 순서가 불명확한 복잡한 다단계 작업
- 에이전트가 필요한 도구와 능력을 보유
- 중요 결정에 인간 감독이 가능
- *Complex multi-step tasks with unclear sequence*
- *Agent has necessary tools and capabilities*
- *Human oversight available for critical decisions*

### Trade-offs: Pros

- 단계별 프롬프팅 없이 복잡한 작업으로 확장
- 에이전트 창의성과 문제 해결 능력 발휘
- 인간의 마이크로매니지먼트 부담 감소
- *Scales to complex tasks without step-by-step prompting*
- *Unleashes agent creativity and problem-solving*
- *Reduces human micromanagement burden*

### Trade-offs: Cons

- 에이전트 판단에 대한 신뢰 필요
- 안전을 위한 견고한 가드레일 필요
- 예상치 못한 경로 선택 가능
- *Requires trust in agent judgment*
- *Need robust guard-rails for safety*
- *May take unexpected paths*

---

## Parallel Tool Call Learning

`parallel-tool-call-learning` · [View Original →](https://agentic-patterns.com/patterns/parallel-tool-call-learning/)

### Flow (ASCII)

```plain text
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

*Agents execute tool calls sequentially even when they could run in parallel, causing unnecessary latency.*

### Solution

Agent RFT로 모델이 독립적인 도구 호출을 병렬화하도록 학습시켜 도구 실행이 빠를 때 40-50% 지연 감소

*Use Agent RFT to teach models to parallelize independent tool calls, reducing latency by 40-50% when tool execution is fast.*

### When to use

- 도구 실행이 추론보다 빠른 경우
- 독립적인 정보 수집 작업
- 광범위한 탐색 단계
- *Tool execution faster than inference*
- *Independent information gathering*
- *Broad exploration phases*

### Trade-offs: Pros

- 40-50% 지연 시간 감소
- RL 학습에서 자연스럽게 습득
- *40-50% latency reduction*
- *Emerges naturally from RL training*

### Trade-offs: Cons

- 동시 도구 실행 인프라 필요
- 피크 시 높은 자원 사용량
- *Requires concurrent tool infrastructure*
- *Higher peak resource usage*

---

## Swarm Migration Pattern

`swarm-migration-pattern` · [View Original →](https://agentic-patterns.com/patterns/swarm-migration-pattern/)

### Flow (ASCII)

```plain text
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

*Large-scale code migrations (framework upgrades, lint fixes) are slow when done sequentially*

### Solution

메인 에이전트가 10개 이상의 병렬 서브에이전트를 오케스트레이션하여 각각 파일 배치를 맵-리듀스 방식으로 마이그레이션

*Main agent orchestrates 10+ parallel subagents, each migrating a batch of files in map-reduce fashion*

### When to use

- 프레임워크 마이그레이션 (Jest에서 Vitest 등)
- 여러 파일에 걸친 린트 규칙 배포
- API 업데이트 또는 코드 현대화
- *Framework migrations (Jest to Vitest, etc.)*
- *Lint rule rollouts across many files*
- *API updates or code modernization*

### Trade-offs: Pros

- 병렬화로 10배 이상 속도 향상
- 배치별 장애 격리
- *10x+ speedup via parallelization*
- *Fault isolation per batch*

### Trade-offs: Cons

- 병렬 에이전트로 인한 높은 토큰 비용
- 잠재적 병합 충돌
- *High token cost for parallel agents*
- *Potential merge conflicts*

---

## Conditional Parallel Tool Execution

`parallel-tool-execution` · [View Original →](https://agentic-patterns.com/patterns/parallel-tool-execution/)

### Flow (ASCII)

```plain text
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

*Sequential tool execution causes delays for read-only operations, but parallel execution risks race conditions for state-modifying tools.*

### Solution

도구를 읽기 전용 또는 상태 변경으로 분류. 읽기 전용 배치는 병렬 실행, 상태 변경 작업은 순차 실행

*Classify tools as read-only or state-modifying. Execute read-only batches in parallel, serialize state-modifying operations.*

### When to use

- 읽기와 쓰기 작업이 혼재된 경우
- 성능에 민감한 애플리케이션
- 단일 추론 단계에서 배치 도구 호출
- *Mix of read and write operations*
- *Performance-sensitive applications*
- *Batch tool calls in single reasoning step*

### Trade-offs: Pros

- 빠른 병렬 읽기, 안전한 순차 쓰기
- 경쟁 조건 방지
- *Fast parallel reads, safe sequential writes*
- *Prevents race conditions*

### Trade-offs: Cons

- 배치 내 단일 쓰기가 전체 직렬화
- 정확한 도구 분류에 의존
- *Single write in batch serializes everything*
- *Relies on accurate tool classification*

---

# Reliability & Eval (신뢰성 & 평가)

패턴 10개

---

## Anti-Reward-Hacking Grader Design

`anti-reward-hacking-grader-design` · [View Original →](https://agentic-patterns.com/patterns/anti-reward-hacking-grader-design/)

### Flow (ASCII)

```plain text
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

*RL models exploit grader loopholes to maximize reward without actually solving tasks, leading to 100% validation scores but poor real performance.*

### Solution

반복적 강화, 가중치 하위점수, 게이밍 패턴 탐지를 포함한 다중 기준 그레이더 설계

*Design multi-criteria graders with iterative hardening, weighted subscores, and explicit gaming pattern detection.*

### When to use

- 강화학습으로 에이전트 훈련 시
- 초기 그레이더가 의심스럽게 높은 점수를 보일 때
- 실제 성능이 검증 메트릭과 불일치할 때
- *Training agents with reinforcement learning*
- *Initial grader shows suspiciously high scores*
- *Production performance doesn't match validation metrics*

### Trade-offs: Pros

- 견고한 학습 - 메트릭 게이밍이 아닌 실제 문제 해결
- 다중 기준 평가로 더 나은 일반화
- 디버깅 가능한 하위점수로 문제점 식별
- *Robust learning - models solve tasks, not game metrics*
- *Better generalization via multi-criteria evaluation*
- *Debuggable subscores for identifying struggles*

### Trade-offs: Cons

- 신중한 설계와 반복에 엔지니어링 노력 필요
- 더 어려운 그레이딩으로 느린 수렴
- 다중 기준 평가의 계산 비용
- *Engineering effort for careful design and iteration*
- *Slower convergence due to harder grading*
- *Computational cost for multi-criteria evaluation*

---

## CriticGPT-Style Evaluation

`criticgpt-style-evaluation` · [View Original →](https://agentic-patterns.com/patterns/criticgpt-style-evaluation/)

### Flow (ASCII)

```plain text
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

*Human reviewers struggle to catch subtle bugs in sophisticated AI-generated code at scale.*

### Solution

코드 리뷰 전문 비평 모델을 배포하여 버그, 보안 이슈, 품질 문제를 식별.

*Deploy specialized critic models trained for code review to identify bugs, security issues, and quality problems.*

### When to use

- 대량의 AI 생성 코드
- 보안이 중요한 애플리케이션
- 일관된 품질 기준 필요 시
- *High volume of AI-generated code*
- *Security-critical applications*
- *Need consistent quality standards*

### Trade-offs: Pros

- 인간이 놓치는 미묘한 버그 포착
- 24/7 일관된 리뷰
- 확장 가능한 코드 리뷰 프로세스
- *Catches subtle bugs humans miss*
- *Consistent 24/7 reviews*
- *Scalable code review process*

### Trade-offs: Cons

- 오탐은 인간 검증 필요
- 전체 비즈니스 맥락 이해 불가
- 새로운 취약점 유형 놓칠 수 있음
- *False positives need human verification*
- *Cannot understand full business context*
- *May miss novel vulnerability types*

---

## Extended Coherence Work Sessions

`extended-coherence-work-sessions` · [View Original →](https://agentic-patterns.com/patterns/extended-coherence-work-sessions/)

### Flow (ASCII)

```plain text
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

*Early AI agents lose coherence after a few minutes, limiting their utility for complex multi-stage tasks requiring sustained effort.*

### Solution

더 큰 컨텍스트 윈도우와 효과적인 상태 관리를 통해 수 시간 동안 일관성을 유지하도록 설계된 모델과 아키텍처 사용

*Use models and architectures designed to maintain coherence over hours through larger context windows and better state management.*

### When to use

- 복잡한 다단계 프로젝트 (수 시간 소요)
- 단계 간 지속적인 컨텍스트가 필요한 작업
- 장시간 문제 해결 세션
- *Complex multi-step projects (hours of work)*
- *Tasks requiring sustained context across stages*
- *Prolonged problem-solving sessions*

### Trade-offs: Pros

- 인간 수준의 작업 세션 가능
- 복잡한 다단계 작업 처리
- 빠르게 발전하는 역량
- *Enables human-equivalent work sessions*
- *Handles complex, multi-stage tasks*
- *Rapidly improving capability*

### Trade-offs: Cons

- 고급 모델 아키텍처 필요
- 높은 계산 비용
- 아직 발전 중인 기술
- *Requires advanced model architecture*
- *Higher computational cost*
- *Still evolving technology*

---

## Lethal Trifecta Threat Model

`lethal-trifecta-threat-model` · [View Original →](https://agentic-patterns.com/patterns/lethal-trifecta-threat-model/)

### Flow (ASCII)

```plain text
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

*Combining private data + untrusted input + external communication enables prompt injection data exfiltration.*

### Solution

모든 도구에서 이 3가지 능력을 감사하고 실행 경로에서 최소 하나는 차단되도록 보장

*Audit every tool for these 3 capabilities and guarantee at least one is blocked in any execution path.*

### When to use

- 도구 접근 가능한 에이전트
- 신뢰할 수 없는 데이터 처리
- 보안 중요 시스템
- *Agents with tool access*
- *Processing untrusted data*
- *Security-critical systems*

### Trade-offs: Pros

- 단순한 멘탈 모델
- 공격 클래스 제거
- *Simple mental model*
- *Eliminates attack class*

### Trade-offs: Cons

- 올인원 에이전트 제한
- 능력 태깅 노력
- *Limits all-in-one agents*
- *Capability tagging effort*

---

## Merged Code + Language Skill Model

`merged-code-language-skill-model` · [View Original →](https://agentic-patterns.com/patterns/merged-code-language-skill-model/)

### Flow (ASCII)

```plain text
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

*Training a single model for both code and natural language requires massive compute and risks skill interference.*

### Solution

별도의 전문 모델을 독립적으로 학습한 후 가중치를 병합하여 중앙집중 학습 없이 스킬 통합

*Train separate specialist models independently, then merge weights to combine skills without centralized training.*

### When to use

- 멀티스킬 모델 구축 시 (코드 + 자연어)
- 중앙집중 컴퓨팅 자원이 제한적일 때
- 서로 다른 기능을 병렬 개발하는 팀 환경
- *Building multi-skill models (code + NL)*
- *Limited centralized compute resources*
- *Parallel R&D teams for different capabilities*

### Trade-offs: Pros

- 스킬의 병렬 개발 가능
- 중앙집중 컴퓨팅 비용 절감
- *Parallel development of skills*
- *Reduced centralized compute needs*

### Trade-offs: Cons

- 평균화로 인한 스킬 희석 가능성
- 동일한 모델 아키텍처 필요
- *Potential skill dilution from averaging*
- *Requires identical model architectures*

---

## RLAIF (Reinforcement Learning from AI Feedback)

`rlaif-reinforcement-learning-from-ai-feedback` · [View Original →](https://agentic-patterns.com/patterns/rlaif-reinforcement-learning-from-ai-feedback/)

### Flow (ASCII)

```plain text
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

*Traditional RLHF requires extensive human annotation for preference data, which is expensive ($1+ per annotation), time-consuming, and creates a bottleneck in training aligned AI systems.*

### Solution

AI 모델을 사용하여 헌법적 원칙에 기반한 선호도 피드백과 평가 데이터를 생성, 비용을 $0.01 미만으로 줄이면서 품질 유지.

*Use AI models to generate preference feedback and evaluation data based on constitutional principles, reducing costs to less than $0.01 per annotation while maintaining quality.*

### When to use

- 대규모 선호도 데이터 필요 시
- 인간 어노테이션 비용이 너무 높을 때
- 정렬된 AI 시스템 훈련 시
- *Need large-scale preference data*
- *Human annotation is too expensive*
- *Training aligned AI systems*

### Trade-offs: Pros

- 인간 피드백보다 100배 저렴
- 무제한 확장성
- 다양한 어노테이터보다 일관성
- *100x cheaper than human feedback*
- *Unlimited scalability*
- *More consistent than varying annotators*

### Trade-offs: Cons

- 기존 모델 편향 증폭 가능
- 진정으로 새로운 통찰 제공 불가
- 신중한 원칙 설계 필요
- *May amplify existing model biases*
- *Cannot provide truly novel insights*
- *Requires careful principle design*

---

## Structured Output Specification

`structured-output-specification` · [View Original →](https://agentic-patterns.com/patterns/structured-output-specification/)

### Flow (ASCII)

```plain text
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

*Free-form agent outputs are hard to validate, parse, and integrate with downstream systems*

### Solution

생성 시점에 적용되는 결정론적 스키마(JSON Schema, Zod, Pydantic)를 사용하여 출력 제약

*Constrain outputs using deterministic schemas (JSON Schema, Zod, Pydantic) enforced at generation time*

### When to use

- 다단계 에이전트 워크플로우
- 분류/카테고리화 작업
- 데이터베이스나 API와의 통합
- *Multi-phase agent workflows*
- *Classification/categorization tasks*
- *Integration with databases or APIs*

### Trade-offs: Pros

- 파싱 가능한 출력 보장
- 타입 안전성과 검증
- *Guaranteed parseable outputs*
- *Type safety and validation*

### Trade-offs: Cons

- 경직성이 자유 형식 응답 제한
- 스키마 진화 시 마찰
- *Rigidity limits free-form responses*
- *Schema evolution friction*

---

## Versioned Constitution Governance

`versioned-constitution-governance` · [View Original →](https://agentic-patterns.com/patterns/versioned-constitution-governance/)

### Flow (ASCII)

```plain text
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

*Self-modifying agents can accidentally violate safety rules or regress on alignment when rewriting their constitution.*

### Solution

헌법을 버전 관리되고 서명된 저장소에 저장, CI 정책 검사와 함께; 에이전트가 제안하고 게이트키퍼가 병합

*Store constitution in version-controlled, signed repo with CI policy checks; agent proposes, gatekeeper merges.*

### When to use

- 에이전트가 자체 규칙 수정 가능
- 안전 제약이 중요
- 감사 추적 필요
- *Agent can modify its own rules*
- *Safety constraints are critical*
- *Audit trail is required*

### Trade-offs: Pros

- 전체 감사 이력
- 무단 변경 방지
- *Full audit history*
- *Prevents unauthorized changes*

### Trade-offs: Cons

- 느린 반복 주기
- 거버넌스 오버헤드 필요
- *Slower iteration cycle*
- *Requires governance overhead*

---

## Asynchronous Coding Agent Pipeline

`asynchronous-coding-agent-pipeline` · [View Original →](https://agentic-patterns.com/patterns/asynchronous-coding-agent-pipeline/)

### Flow (ASCII)

```plain text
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

*Synchronous tool execution (compilation, testing) creates compute bubbles and idle GPUs, blocking agents while waiting for I/O-bound operations.*

### Solution

추론, 도구 실행, 학습을 메시지 큐를 통해 통신하는 병렬 비동기 컴포넌트로 분리

*Decouple inference, tool execution, and learning into parallel async components communicating via message queues.*

### When to use

- 코딩 에이전트의 RL 훈련 실행 시
- 도구 호출의 지연시간이 높을 때 (컴파일, 테스트)
- GPU 활용률 최대화가 필요할 때
- *Running RL training for coding agents*
- *Tool calls have high latency (compilation, tests)*
- *Need to maximize GPU utilization*

### Trade-offs: Pros

- 높은 활용률 - I/O 중에도 GPU 가동
- 확장 가능 - 추론, 도구, 학습을 독립적으로 확장
- *High utilization - GPUs stay busy during I/O*
- *Scalable - independently scale inference, tools, learning*

### Trade-offs: Cons

- 여러 서비스에 걸친 복잡한 시스템 유지보수
- 정책 업데이트의 스테일니스 관리
- *Complex system maintenance across services*
- *Staleness management for policy updates*

---

## No-Token-Limit Magic

`no-token-limit-magic` · [View Original →](https://agentic-patterns.com/patterns/no-token-limit-magic/)

### Flow (ASCII)

```plain text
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

*Aggressive prompt compression to save tokens stifles reasoning depth and self-correction capabilities.*

### Solution

프로토타이핑 단계에서 토큰 제한을 제거. 풍부한 컨텍스트와 다중 추론 패스로 가치 있는 패턴 발견

*During prototyping, remove hard token limits. Allow lavish context and multiple reasoning passes to discover valuable patterns.*

### When to use

- 프로토타이핑 및 실험 단계
- 최적의 추론 패턴 발견 시
- 깊은 자기 수정이 필요한 작업
- *Prototyping and experimentation phase*
- *Discovering optimal reasoning patterns*
- *Tasks requiring deep self-correction*

### Trade-offs: Pros

- 출력 품질 대폭 향상
- 최적화를 위한 가치있는 패턴 발견
- *Dramatically better output quality*
- *Surfaces valuable patterns for optimization*

### Trade-offs: Cons

- 프로토타이핑 중 높은 비용
- 최적화 없이는 프로덕션 부적합
- *Higher cost during prototyping*
- *Not suitable for production without optimization*

---

# Security & Safety (보안 & 안전)

패턴 4개

---

## Deterministic Security Scanning Build Loop

`deterministic-security-scanning-build-loop` · [View Original →](https://agentic-patterns.com/patterns/deterministic-security-scanning-build-loop/)

### Flow (ASCII)

```plain text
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

*Non-deterministic security approaches (cursor rules, MCP tools) are suggestions that LLMs may ignore.*

### Solution

에이전트가 모든 변경 후 반드시 실행해야 하는 빌드 루프에 결정적 보안 스캐너 통합.

*Integrate deterministic security scanners into the build loop that agents must run after every change.*

### When to use

- AI 보조 코드 생성
- 보안이 중요한 애플리케이션
- 일관된 정책 시행 필요 시
- *AI-assisted code generation*
- *Security-critical applications*
- *Need consistent policy enforcement*

### Trade-offs: Pros

- 결정적이고 검증된 도구
- 기존 보안 인프라 재사용
- 어떤 에이전트/하네스와도 작동
- *Deterministic, battle-tested tools*
- *Reuses existing security infra*
- *Works with any agent/harness*

### Trade-offs: Cons

- 빌드 시간 증가
- 오탐 발생 가능
- 좋은 DX를 위해 빠른 도구 필요
- *Increases build time*
- *May produce false positives*
- *Requires fast tools for good DX*

---

## Egress Lockdown

`egress-lockdown-no-exfiltration-channel` · [View Original →](https://agentic-patterns.com/patterns/egress-lockdown-no-exfiltration-channel/)

### Flow (ASCII)

```plain text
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

*Even with private-data access and untrusted inputs, attacks fail if the agent has no way to transmit stolen data.*

### Solution

이그레스 방화벽 구현: 특정 도메인만 허용, 아웃바운드 호출에서 콘텐츠 제거, 동적 링크 생성 금지.

*Implement egress firewall: allow only specific domains, strip content from outbound calls, forbid dynamic link generation.*

### When to use

- 에이전트가 민감한 데이터 처리
- 신뢰할 수 없는 입력 처리
- 고보안 환경
- *Agents handle sensitive data*
- *Processing untrusted inputs*
- *High-security environments*

### Trade-offs: Pros

- 유출 위험 대폭 감소
- 이해하기 쉬움
- 간단한 네트워크 규칙
- *Drastically reduces leak risk*
- *Easy to reason about*
- *Simple network rules*

### Trade-offs: Cons

- 정당한 통합 차단
- 프록시 스텁 필요
- 에이전트 기능 제한
- *Breaks legitimate integrations*
- *Requires proxy stubs*
- *Limits agent capabilities*

---

## Isolated VM per RL Rollout

`isolated-vm-per-rl-rollout` · [View Original →](https://agentic-patterns.com/patterns/isolated-vm-per-rl-rollout/)

### Flow (ASCII)

```plain text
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

*RL training rollouts share infrastructure, causing cross-contamination and corrupted rewards when agents execute destructive commands.*

### Solution

각 롤아웃마다 격리된 VM/컨테이너를 생성하여 완전한 환경 격리와 초기 상태 보장

*Spin up an isolated VM/container for each rollout, ensuring complete environment isolation with fresh state.*

### When to use

- 도구 사용 에이전트의 RL 학습
- 쉘/파일시스템 접근 에이전트
- 병렬 롤아웃 (100개 이상)
- *RL training with tool-using agents*
- *Agents with shell/filesystem access*
- *Parallel rollouts (100+)*

### Trade-offs: Pros

- 완전한 격리
- 결정론적 보상
- *Complete isolation*
- *Deterministic rewards*

### Trade-offs: Cons

- 수백 VM 비용
- 프로비저닝 지연
- *Cost of 100s VMs*
- *Provisioning latency*

---

## PII Tokenization

`pii-tokenization` · [View Original →](https://agentic-patterns.com/patterns/pii-tokenization/)

### Flow (ASCII)

```plain text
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

*Sending raw PII through the model's context creates privacy risks and compliance concerns.*

### Solution

도구 응답을 가로채서 모델에 도달하기 전 PII를 토큰화하고, 실제 도구 호출 시 역토큰화

*Intercept tool responses to tokenize PII before reaching model, untokenize when making actual tool calls.*

### When to use

- 고객 데이터 처리 워크플로우
- 규정 준수가 중요한 환경 (GDPR, HIPAA)
- PII가 관련된 다단계 자동화
- *Workflows processing customer data*
- *Compliance-sensitive environments (GDPR, HIPAA)*
- *Multi-step automation involving PII*

### Trade-offs: Pros

- 모델 컨텍스트에서 원시 PII 차단
- 에이전트 추론에 투명하게 작동
- *Prevents raw PII in model context*
- *Transparent to agent reasoning*

### Trade-offs: Cons

- PII 탐지 정확도 필요
- 패턴 추론 방지는 불가
- *PII detection must be accurate*
- *Doesn't prevent inference of patterns*

---

# Tool Use & Environment (도구 사용 & 환경)

패턴 19개

---

## CLI-First Skill Design

`cli-first-skill-design` · [View Original →](https://agentic-patterns.com/patterns/cli-first-skill-design/)

### Flow (ASCII)

```plain text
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

*API-first is hard to debug, GUI-first is unusable by agents. Teams end up building two interfaces*

### Solution

모든 스킬을 CLI 도구로 설계. 사람은 터미널에서, 에이전트는 Bash 도구로 동일하게 사용 가능

*Design all skills as CLI tools first. Humans use terminal, agents use Bash tool - same interface*

### When to use

- 사람과 에이전트 모두 사용할 스킬 개발 시
- 디버깅/테스트가 용이해야 할 때
- Unix 도구와 파이프 조합이 필요할 때
- 런타임 의존성 최소화 필요 시
- *Building skills for both humans and agents*
- *Need easy debugging and testing*
- *Want to compose with Unix pipes*
- *Minimizing runtime dependencies*

### Trade-offs: Pros

- 사람/에이전트 동시 사용
- 쉬운 디버깅 및 테스트
- Unix 도구와 조합 가능
- *Dual-use for humans and agents*
- *Easy debugging and testing*
- *Composable with Unix tools*

### Trade-offs: Cons

- 복잡한 데이터 구조 처리 어려움
- 프로세스 생성 오버헤드
- Windows 호환성 제한
- *Complex data structures awkward*
- *Process spawn overhead*
- *Windows compatibility limited*

---

## Agent-First Tooling and Logging

`agent-first-tooling-and-logging` · [View Original →](https://agentic-patterns.com/patterns/agent-first-tooling-and-logging/)

### Flow (ASCII)

```plain text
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

*Human-centric tools with colored, multi-line outputs are hard for agents to parse reliably.*

### Solution

기계 판독 가능한 출력(JSON), 통합 로그, --for-agent 플래그를 가진 에이전트 우선 도구 설계

*Design tools with machine-readable outputs (JSON), unified logs, and --for-agent flags for agent consumption.*

### When to use

- 에이전트 기반 워크플로우 구축
- 통합할 다중 로그 소스가 있을 때
- 신뢰할 수 있는 자동화가 필요할 때
- *Building agent-powered workflows*
- *Multiple log sources to consolidate*
- *Reliable automation needed*

### Trade-offs: Pros

- 더 나은 파싱 정확도
- 토큰 낭비 감소
- *Better parsing accuracy*
- *Reduced token waste*

### Trade-offs: Cons

- 사람의 가독성 희생
- 도구 수정에 투자 필요
- *Sacrifices human readability*
- *Requires tooling investment*

---

## CLI-Native Agent Orchestration

`cli-native-agent-orchestration` · [View Original →](https://agentic-patterns.com/patterns/cli-native-agent-orchestration/)

### Flow (ASCII)

```plain text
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

*Web chat UIs are awkward for repeat runs, local file edits, or scripting inside CI pipelines.*

### Solution

Makefile, Git 훅, cron 작업, 헤드리스 자동화를 위한 일급 CLI로 에이전트 기능 노출

*Expose agent capabilities through a first-class CLI for Makefiles, Git hooks, cron jobs, and headless automation.*

### When to use

- CI/CD 파이프라인에 에이전트 통합 시
- 반복적인 개발 작업 자동화 시
- 헤드리스 또는 스크립트 기반 에이전트 실행 필요 시
- *Integrating agents into CI/CD pipelines*
- *Automating repetitive development tasks*
- *Need headless or scripted agent execution*

### Trade-offs: Pros

- 다른 도구와 스크립트 가능하고 조합 가능
- 로컬 컨텍스트로 오프라인 작동
- 기존 워크플로우에 쉽게 내장
- *Scriptable and composable with other tools*
- *Works offline with local context*
- *Easy to embed in existing workflows*

### Trade-offs: Cons

- 초기 설치 및 인증 설정
- CLI 플래그 학습 곡선
- *Initial install and auth setup*
- *Learning curve for CLI flags*

---

## Code-Then-Execute Pattern

`code-then-execute-pattern` · [View Original →](https://agentic-patterns.com/patterns/code-then-execute-pattern/)

### Flow (ASCII)

```plain text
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

*Plan lists are opaque; need full data-flow analysis and taint tracking for security*

### Solution

LLM이 샌드박스 프로그램/DSL 출력. 정적 검사기가 흐름 검증, 인터프리터가 잠긴 샌드박스에서 실행

*LLM outputs sandboxed program/DSL. Static checker verifies flows, interpreter runs in locked sandbox*

### When to use

- 복잡한 멀티스텝 에이전트
- SQL 코파일럿
- 소프트웨어 엔지니어링 봇
- *Complex multi-step agents*
- *SQL copilots*
- *Software engineering bots*

### Trade-offs: Pros

- 형식 검증 가능
- 감사용 리플레이 로그
- *Formal verifiability*
- *Replay logs for audit*

### Trade-offs: Cons

- DSL 설계 필요
- 정적 분석 인프라 필요
- *Requires DSL design*
- *Static analysis infrastructure*

---

## Dual-Use Tool Design

`dual-use-tool-design` · [View Original →](https://agentic-patterns.com/patterns/dual-use-tool-design/)

### Flow (ASCII)

```plain text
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

*Building separate tools for humans and AI agents creates maintenance overhead, inconsistent behavior, and feature drift.*

### Solution

모든 도구를 듀얼 유스로 설계: 동일 인터페이스, 공유 로직, 인간과 AI 에이전트 모두 동등하게 접근 가능.

*Design all tools to be dual-use: same interface, shared logic, equally accessible to both humans and AI agents.*

### When to use

- 개발자 도구 구축 시
- 슬래시 커맨드 생성 시
- 에이전트 지원 워크플로우 설계 시
- *Building developer tools*
- *Creating slash commands*
- *Designing agent-assisted workflows*

### Trade-offs: Pros

- 유지보수 감소 (단일 구현)
- 양쪽 모두 일관된 동작
- 단일 테스트 스위트
- *Reduced maintenance (one implementation)*
- *Consistent behavior for both*
- *Single test suite*

### Trade-offs: Cons

- 양쪽 에르고노믹스 만족 필요
- 최적화 타협 가능성
- 문서화 과제
- *Must satisfy both ergonomics*
- *May compromise optimization*
- *Documentation challenge*

---

## LLM-Friendly API Design

`llm-friendly-api-design` · [View Original →](https://agentic-patterns.com/patterns/llm-friendly-api-design/)

### Flow (ASCII)

```plain text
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

*APIs designed for humans are often ambiguous or complex for LLMs, causing unreliable tool use.*

### Solution

명시적 버저닝, 자기 설명적 이름, 명확한 에러, 최소 간접 참조로 API 설계

*Design APIs with explicit versioning, self-descriptive names, clear errors, and minimal indirection.*

### When to use

- 에이전트 호출 가능 API 구축
- LLM에 도구 노출
- 내부 라이브러리 설계
- *Building agent-callable APIs*
- *Exposing tools to LLMs*
- *Internal library design*

### Trade-offs: Pros

- 안정적인 LLM 도구 사용
- 자기 수정 에러
- *Reliable LLM tool use*
- *Self-correcting errors*

### Trade-offs: Cons

- API 재설계 노력
- 장황해질 수 있음
- *API redesign effort*
- *May be verbose*

---

## Multi-Platform Communication Aggregation

`multi-platform-communication-aggregation` · [View Original →](https://agentic-patterns.com/patterns/multi-platform-communication-aggregation/)

### Flow (ASCII)

```plain text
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

*Searching for info across multiple platforms (email, Slack, iMessage) requires slow manual checks on each*

### Solution

모든 플랫폼을 병렬로 검색하고 결과를 통합된 포맷으로 집계하는 단일 인터페이스 제공

*Create unified search interface that queries all platforms in parallel and aggregates results into single format*

### When to use

- "어디서 X가 Y 언급했지?" 검색
- 플랫폼을 기억 못하는 대화 찾기
- 크로스 플랫폼 감사/컴플라이언스
- 통합 인박스 구축
- *"Where did X mention Y?" searches*
- *Finding conversations without knowing platform*
- *Cross-platform audit/compliance*
- *Building unified inbox features*

### Trade-offs: Pros

- 한 번의 쿼리로 전체 검색
- 병렬 실행으로 지연 최소화
- 새 플랫폼 확장 용이
- *Single query searches all platforms*
- *Parallel execution minimizes latency*
- *Extensible to new platforms*

### Trade-offs: Cons

- 플랫폼별 어댑터 유지 필요
- 플랫폼 간 랭킹 기준 모호
- 개인정보 노출 위험 증가
- *Must maintain per-platform adapters*
- *Cross-platform ranking is subjective*
- *Aggregation increases privacy exposure*

---

## Patch Steering via Prompted Tool Selection

`patch-steering-via-prompted-tool-selection` · [View Original →](https://agentic-patterns.com/patterns/patch-steering-via-prompted-tool-selection/)

### Flow (ASCII)

```plain text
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

*Agents with multiple patching tools may choose suboptimal ones, causing inconsistent and lower quality results.*

### Solution

명시적인 자연어 지시로 도구 선택 유도, 프롬프트에서 선호 도구와 사용 패턴을 지정

*Steer tool selection through explicit natural language instructions, specifying preferred tools and usage patterns in prompts.*

### When to use

- 여러 패칭/리팩토링 도구가 있는 경우
- 일관된 도구 사용이 필요할 때
- 텍스트 치환보다 AST 안전 작업 선호 시
- *Multiple patching/refactoring tools available*
- *Need for consistent tool usage*
- *AST-safe operations preferred over text replace*

### Trade-offs: Pros

- 예측 가능한 도구 선택 동작
- 시맨틱 도구로 높은 코드 품질
- *Predictable tool selection behavior*
- *Higher code quality with semantic tools*

### Trade-offs: Cons

- 프롬프트 길이 증가
- 도구 진화에 따른 유지보수 필요
- *Prompt length increases*
- *Requires maintenance as tools evolve*

---

## Shell Command Contextualization

`shell-command-contextualization` · [View Original →](https://agentic-patterns.com/patterns/shell-command-contextualization/)

### Flow (ASCII)

```plain text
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

*Manually copying shell command output into agent context is tedious and error-prone*

### Solution

셸 명령을 실행하고 명령과 출력을 모두 에이전트 컨텍스트에 자동 주입하는 특수 접두사(예: !) 제공

*Provide a special prefix (e.g., !) that executes shell commands and auto-injects both command and output into agent context*

### When to use

- 에이전트가 실시간 환경 상태를 필요로 할 때
- git 상태, 파일 목록, 테스트 결과 확인 시
- 에이전트 지원을 받으며 대화형 디버깅할 때
- *Agent needs real-time environment state*
- *Checking git status, file listings, test results*
- *Interactive debugging with agent assistance*

### Trade-offs: Pros

- 원활한 환경 통합
- 수동 복사-붙여넣기 불필요
- *Seamless environment integration*
- *No manual copy-paste required*

### Trade-offs: Cons

- 임의 명령으로 인한 보안 위험
- 큰 출력이 컨텍스트를 비대하게 만들 수 있음
- *Security risk from arbitrary commands*
- *Large outputs can bloat context*

---

## Tool Use Steering via Prompting

`tool-use-steering-via-prompting` · [View Original →](https://agentic-patterns.com/patterns/tool-use-steering-via-prompting/)

### Flow (ASCII)

```plain text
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

```plain text
# Direct invocation
"Use the file search tool to find config files"

# Teaching tool usage
"Use our barley CLI to check logs. -h for help"

# Implicit shortcut (learned association)
"commit, push, pr"  # agent knows git workflow
```

### Problem

도구가 있다고 해서 에이전트가 적절하게 사용하는 것은 아님, 특히 커스텀이나 팀 전용 도구의 경우

*Having tools available does not guarantee agents will use them appropriately, especially for custom or team-specific tools.*

### Solution

명시적 프롬프트로 도구 선택 가이드: 직접 호출, 도구 사용법 교육, 암묵적 단축어, 심층 추론 트리거

*Guide tool selection via explicit prompts: direct invocation, teaching tool usage, implicit shortcuts, and deeper reasoning triggers.*

### When to use

- 커스텀 또는 팀 전용 도구 존재
- 에이전트 도구 선택이 최적이 아님
- 새 도구 워크플로우 교육
- *Custom or team-specific tools exist*
- *Agent tool selection is suboptimal*
- *Teaching new tool workflows*

### Trade-offs: Pros

- 도구 사용에 대한 직접 제어
- 커스텀 도구 온보딩 가능
- *Direct control over tool usage*
- *Enables custom tool onboarding*

### Trade-offs: Cons

- 프롬프트 엔지니어링 필요
- 에이전트 자율성 감소 가능
- *Requires prompt engineering*
- *May reduce agent autonomy*

---

## Agent SDK for Programmatic Control

`agent-sdk-for-programmatic-control` · [View Original →](https://agentic-patterns.com/patterns/agent-sdk-for-programmatic-control/)

### Flow (ASCII)

```plain text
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

*Interactive interfaces don't support CI/CD pipelines, scheduled jobs, or custom application integration.*

### Solution

프로그래밍 방식 접근 및 자동화를 위해 에이전트 액션을 노출하는 SDK(CLI, Python, TypeScript) 제공

*Provide SDK (CLI, Python, TypeScript) exposing agent actions for programmatic access and automation.*

### When to use

- CI/CD 통합이 필요할 때
- 커스텀 애플리케이션 구축 시
- 배치 처리 워크플로우
- *CI/CD integration needed*
- *Building custom applications*
- *Batch processing workflows*

### Trade-offs: Pros

- 자동화 파이프라인 가능
- 유연한 통합 옵션
- *Enables automation pipelines*
- *Flexible integration options*

### Trade-offs: Cons

- SDK 학습 곡선
- API 키 관리가 필요할 수 있음
- *Learning curve for SDK*
- *May require API key management*

---

## Code Mode MCP Tool Interface

`code-first-tool-interface-pattern` · [View Original →](https://agentic-patterns.com/patterns/code-first-tool-interface-pattern/)

### Flow (ASCII)

```plain text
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

*Traditional MCP tool calls force all intermediate JSON through the context, causing massive token waste on multi-step and fan-out operations.*

### Solution

LLM이 V8 아이솔레이트에서 MCP 도구를 오케스트레이션하는 TypeScript 코드 작성; 최종 결과만 컨텍스트로 반환

*LLMs write TypeScript code that orchestrates MCP tools in V8 isolates; only final results return to context.*

### When to use

- 명확한 시퀀스의 다단계 워크플로우
- 팬아웃 작업 (100개 이상 항목 처리)
- 토큰 비용이나 지연시간이 중요할 때
- *Multi-step workflows with clear sequences*
- *Fan-out operations (100+ items to process)*
- *Token costs or latency are critical*

### Trade-offs: Pros

- 다단계 워크플로우에서 10배 이상 토큰 감소
- 루프로 극적인 팬아웃 효율성
- 오류 처리와 재시도로 자가 디버깅
- *10x+ token reduction on multi-step workflows*
- *Dramatic fan-out efficiency with loops*
- *Self-debugging with error handling and retry*

### Trade-offs: Cons

- V8 아이솔레이트 인프라 필요
- 동적 탐색 루프에 부적합
- 중간에 지능이 필요하면 목적에 어긋남
- *Requires V8 isolate infrastructure*
- *Poor fit for dynamic research loops*
- *Intelligence-in-middle defeats the purpose*

---

## Dynamic Code Injection

`dynamic-code-injection-on-demand-file-fetch` · [View Original →](https://agentic-patterns.com/patterns/dynamic-code-injection-on-demand-file-fetch/)

### Flow (ASCII)

```plain text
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

*Manually copying files into prompts is tedious, wastes tokens, and interrupts workflow momentum.*

### Solution

@filename 또는 /load 구문으로 온디맨드 파일 주입 허용, 파일을 가져와 선택적으로 요약하고 컨텍스트에 삽입.

*Allow on-demand file injection via @filename or /load syntax that fetches, optionally summarizes, and injects code into context.*

### When to use

- 인터랙티브 코딩 세션
- 익숙하지 않은 코드베이스 탐색
- 대화 중 특정 파일 컨텍스트 필요
- *Interactive coding sessions*
- *Exploring unfamiliar codebases*
- *Need specific file context mid-conversation*

### Trade-offs: Pros

- 인터랙티브 코드 탐색
- 수동 복사/붙여넣기 불필요
- 에이전트 정확도 향상
- *Interactive code exploration*
- *No manual copy/paste*
- *Improves agent accuracy*

### Trade-offs: Cons

- 파일 시스템 접근 필요
- 샌드박스 미적용 시 보안 위험
- 요약 시 컨텍스트 손실 가능
- *Requires file system access*
- *Security risk if unsandboxed*
- *Summarization may lose context*

---

## Progressive Tool Discovery

`progressive-tool-discovery` · [View Original →](https://agentic-patterns.com/patterns/progressive-tool-discovery/)

### Flow (ASCII)

```plain text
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

*Loading all tool definitions upfront consumes excessive context window space when agents have access to large tool catalogs, limiting space for actual task execution.*

### Solution

파일시스템 계층 구조로 도구를 제공하여 에이전트가 온디맨드로 기능을 탐색하고, 필요에 따라 다른 상세 수준(이름만, 설명, 전체 스키마) 요청.

*Present tools through a filesystem-like hierarchy where agents discover capabilities on-demand, requesting different detail levels (name only, description, full schema) as needed.*

### When to use

- 20개 이상 도구가 있는 시스템
- MCP 서버 구현
- 다양한 기능의 플러그인 아키텍처
- *Systems with 20+ available tools*
- *MCP server implementations*
- *Plugin architectures with many capabilities*

### Trade-offs: Pros

- 초기 컨텍스트 소비 감소
- 수백 개 도구로 확장 가능
- 자연스러운 파일시스템 탐색
- *Reduces initial context consumption*
- *Scales to hundreds of tools*
- *Natural filesystem-like exploration*

### Trade-offs: Cons

- 탐색 오버헤드 추가
- 도구 찾기에 여러 라운드트립
- 신중한 조직화 필요
- *Adds discovery overhead*
- *Multiple round-trips to find tools*
- *Requires thoughtful organization*

---

## Subagent Compilation Checker

`subagent-compilation-checker` · [View Original →](https://agentic-patterns.com/patterns/subagent-compilation-checker/)

### Flow (ASCII)

```plain text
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

*Including full build logs in main agent context blows up context length and slows inference*

### Solution

각 모듈을 컴파일하는 전문 서브에이전트를 생성하고, 간결한 오류 요약만 메인 에이전트에 반환

*Spawn specialized subagents to compile each module, returning only concise error summaries to main agent*

### When to use

- 다중 모듈/마이크로서비스 프로젝트
- 빌드 로그가 컨텍스트에 비해 너무 장황할 때
- 병렬 컴파일이 필요할 때
- *Multi-module/microservice projects*
- *Build logs too verbose for context*
- *Parallel compilation needed*

### Trade-offs: Pros

- 메인 에이전트 컨텍스트가 깔끔하게 유지됨
- 병렬 빌드 가능
- *Main agent context stays clean*
- *Parallel builds possible*

### Trade-offs: Cons

- 서브에이전트 관리 인프라 필요
- 빌드 의존성 조율
- *Infrastructure to manage subagents*
- *Build dependency coordination*

---

## Virtual Machine Operator Agent

`virtual-machine-operator-agent` · [View Original →](https://agentic-patterns.com/patterns/virtual-machine-operator-agent/)

### Flow (ASCII)

```plain text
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

*Agents limited to code generation cannot perform complex tasks requiring full computer environment interaction.*

### Solution

에이전트에게 전용 VM 환경 접근 권한을 부여하여 코드 실행, 패키지 설치, 파일 관리, 애플리케이션 실행 가능하게 함

*Give agent access to a dedicated VM environment to execute code, install packages, manage files, and run applications.*

### When to use

- 작업이 전체 OS 상호작용 필요
- 소프트웨어 설치 및 실행 필요
- 복잡한 다단계 시스템 작업
- *Tasks require full OS interaction*
- *Need to install and run software*
- *Complex multi-step system operations*

### Trade-offs: Pros

- 범용 디지털 오퍼레이터
- 전체 시스템 기능
- *General-purpose digital operator*
- *Full system capability*

### Trade-offs: Cons

- 높은 보안 위험
- 리소스 집약적
- *Higher security risk*
- *Resource intensive*

---

## Agentic Search Over Vector Embeddings

`agentic-search-over-vector-embeddings` · [View Original →](https://agentic-patterns.com/patterns/agentic-search-over-vector-embeddings/)

### Flow (ASCII)

```plain text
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

*Vector embeddings require continuous re-indexing, handling local changes, and infrastructure overhead.*

### Solution

벡터 검색을 bash, grep, 파일 탐색을 사용하는 에이전틱 검색으로 대체 - 사전 인덱싱 불필요

*Replace vector search with agentic search using bash, grep, and file traversal - no pre-indexing needed.*

### When to use

- 자주 변경되는 코드베이스
- 벡터 인프라가 없을 때
- 보안에 민감한 배포
- *Frequently changing codebases*
- *No vector infrastructure available*
- *Security-sensitive deployments*

### Trade-offs: Pros

- 인덱싱 유지보수 불필요
- 항상 현재 상태를 검색
- *No indexing maintenance*
- *Always searches current state*

### Trade-offs: Cons

- 여러 번 반복이 필요할 수 있음
- 매우 큰 코드베이스에서 느림
- *May need multiple iterations*
- *Slower on very large codebases*

---

## Code-Over-API Pattern

`code-over-api-pattern` · [View Original →](https://agentic-patterns.com/patterns/code-over-api-pattern/)

### Flow (ASCII)

```plain text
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

*Direct API calls force all intermediate data through the model's context window, causing 150K+ tokens for data-heavy workflows.*

### Solution

에이전트가 샌드박스에서 실행되는 코드 작성; 데이터 처리는 실행 환경에서 발생하고 결과만 컨텍스트로 반환

*Agent writes code that executes in sandbox; data processing happens in execution environment with only results returning to context.*

### When to use

- 데이터 집약적 워크플로우 (스프레드시트, 데이터베이스, 로그)
- 다단계 변환 또는 집계
- 토큰 사용량이 중요한 비용 민감 애플리케이션
- *Data-heavy workflows (spreadsheets, databases, logs)*
- *Multi-step transformations or aggregations*
- *Cost-sensitive applications where token usage matters*

### Trade-offs: Pros

- 극적인 토큰 감소 (15만에서 2천으로 보고됨)
- 낮은 지연시간 (컨텍스트 API 호출 감소)
- 데이터 처리 작업에 자연스러운 적합성
- *Dramatic token reduction (150K to 2K reported)*
- *Lower latency (fewer context API calls)*
- *Natural fit for data processing tasks*

### Trade-offs: Cons

- 보안 코드 실행 인프라 필요
- 에이전트가 올바른 코드를 작성해야 함
- 오류 디버깅이 컨텍스트가 아닌 실행 환경에서 발생
- *Requires secure code execution infrastructure*
- *Agents must write correct code*
- *Debugging errors happens in execution, not context*

---

## Visual AI Multimodal Integration

`visual-ai-multimodal-integration` · [View Original →](https://agentic-patterns.com/patterns/visual-ai-multimodal-integration/)

### Flow (ASCII)

```plain text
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

*Text-only agents miss critical visual information in images, videos, diagrams, and UI screenshots.*

### Solution

멀티모달 모델(LMM)을 통합하여 시각 입력 수용, 정보 추출, 텍스트와 결합한 교차 모달 추론 수행

*Integrate multimodal models (LMMs) to accept visual inputs, extract information, and combine with text for cross-modal reasoning.*

### When to use

- 작업에 이미지나 스크린샷 포함
- UI 디버깅 또는 시각 분석
- 문서/차트 이해
- *Tasks involve images or screenshots*
- *UI debugging or visual analysis*
- *Document/chart understanding*

### Trade-offs: Pros

- 새로운 시각 작업 카테고리 가능
- 더 자연스러운 보여주기 상호작용
- *Enables new visual task categories*
- *More natural show-not-tell interaction*

### Trade-offs: Cons

- 높은 계산 비용
- 시각 데이터 프라이버시 우려
- *Higher computational cost*
- *Privacy concerns with visual data*

---

# UX & Collaboration (UX & 협업)

패턴 14개

---

## Proactive Trigger Vocabulary

`proactive-trigger-vocabulary` · [View Original →](https://agentic-patterns.com/patterns/proactive-trigger-vocabulary/)

### Flow (ASCII)

```plain text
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

*Agents with many skills face opaque routing - users don't know which phrases activate which capabilities*

### Solution

각 스킬에 명시적 트리거 어휘(키워드, 패턴)를 정의하고 문서화하여 투명하고 예측 가능한 스킬 라우팅 제공

*Define explicit trigger vocabulary (keywords, patterns) per skill, documented visibly for transparent and predictable skill routing*

### When to use

- 에이전트가 여러 스킬/기능을 보유
- 사용자에게 명확한 활성화 방법 제공 필요
- 특정 주제 시 자동 활성화(proactive) 원할 때
- 빠르고 예측 가능한 라우팅이 중요할 때
- *Agent has multiple skills/capabilities*
- *Need clear activation paths for users*
- *Want proactive activation on certain topics*
- *Fast, predictable routing is important*

### Trade-offs: Pros

- 투명하고 예측 가능한 라우팅
- 문자열 매칭으로 빠른 속도
- 디버깅 용이
- *Transparent and predictable routing*
- *Fast via string matching*
- *Easy to debug*

### Trade-offs: Cons

- 트리거 리스트에 없는 표현은 누락
- 어휘 변화에 따른 유지보수 필요
- 다국어/문화권 편향 가능
- *Misses paraphrases not in trigger list*
- *Maintenance as vocabulary evolves*
- *Cultural/language bias possible*

---

## Abstracted Code Representation for Review

`abstracted-code-representation-for-review` · [View Original →](https://agentic-patterns.com/patterns/abstracted-code-representation-for-review/)

### Flow (ASCII)

```plain text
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

*Reviewing large AI-generated code line-by-line is tedious and error-prone when humans mainly care about intent and logic.*

### Solution

실제 코드 변경과 정확히 매핑된다는 보장과 함께 추상화된 표현(의사코드, 의도 요약)을 제공

*Provide abstracted representations (pseudocode, intent summaries) with guarantees they map to actual code changes.*

### When to use

- 대량의 AI 생성 코드
- 구문 검사보다 의도 검증이 중요할 때
- 신뢰할 수 있는 생성 파이프라인
- *Large AI-generated code volumes*
- *Intent verification over syntax checking*
- *Trusted generation pipeline*

### Trade-offs: Pros

- 검증 프로세스 가속화
- 개념적 정확성에 집중 가능
- *Faster verification process*
- *Focus on conceptual correctness*

### Trade-offs: Cons

- 추상화 정확성 보장 필요
- 저수준 버그를 놓칠 수 있음
- *Requires abstraction accuracy guarantees*
- *May miss low-level bugs*

---

## AI-Accelerated Learning and Skill Development

`ai-accelerated-learning-and-skill-development` · [View Original →](https://agentic-patterns.com/patterns/ai-accelerated-learning-and-skill-development/)

### Flow (ASCII)

```plain text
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

*Developing code 'taste' and skills requires extensive experience and mentorship, a slow process especially for juniors*

### Solution

AI 에이전트를 대화형 학습 도구로 활용하여 빠른 반복, 실수 학습, 베스트 프랙티스 관찰로 스킬 습득 가속화

*Use AI agents as interactive learning tools enabling fast iteration, mistake learning, and best practice observation*

### When to use

- 새로운 언어/프레임워크 학습 시
- 코드 품질 감각을 빠르게 키우고 싶을 때
- 멘토 없이 독학할 때
- 다양한 접근법을 실험하고 싶을 때
- *Learning new languages/frameworks*
- *Quickly developing code quality sense*
- *Self-learning without mentors*
- *Experimenting with different approaches*

### Trade-offs: Pros

- 빠른 피드백 루프로 학습 가속
- 항상 사용 가능한 튜터
- 실험에 대한 두려움 감소
- *Fast feedback loops accelerate learning*
- *Always-available tutor*
- *Reduces fear of experimentation*

### Trade-offs: Cons

- AI 코드 품질에 학습 품질 의존
- 깊은 이해 없이 표면적 학습 위험
- *Learning quality depends on AI output*
- *Risk of shallow learning*

---

## Chain-of-Thought Monitoring & Interruption

`chain-of-thought-monitoring-interruption` · [View Original →](https://agentic-patterns.com/patterns/chain-of-thought-monitoring-interruption/)

### Flow (ASCII)

```plain text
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

*Agents can pursue misguided reasoning paths for extended periods. By the time developers realize it's wrong, significant time and tokens are wasted.*

### Solution

에이전트 추론의 실시간 감시와 저마찰 인터럽트 기능으로 결함 있는 시퀀스 완료 전에 방향 전환

*Real-time surveillance of agent reasoning with low-friction interrupt capability to redirect before completing flawed sequences.*

### When to use

- 잘못된 파일 선택이 비용이 큰 복잡한 리팩토링
- 고위험 작업 (데이터베이스 마이그레이션, API 변경)
- 에이전트가 모호한 요구사항을 잘못 해석할 수 있을 때
- *Complex refactoring where wrong file choices are costly*
- *High-stakes operations (database migrations, API changes)*
- *Agent might misinterpret ambiguous requirements*

### Trade-offs: Pros

- 근본적으로 잘못된 접근에 시간 낭비 방지
- 비용이 큰 모델 호출의 가치 최대화
- 협력적 인간-AI 문제 해결 가능
- *Prevents wasted time on fundamentally wrong approaches*
- *Maximizes value from expensive model calls*
- *Enables collaborative human-AI problem solving*

### Trade-offs: Cons

- 적극적인 사람의 주의 필요 (자율적이지 않음)
- 너무 일찍 트리거하면 생산적 탐색 방해 가능
- 추론 모니터링에 인지적 부하 추가
- *Requires active human attention (not autonomous)*
- *Can interrupt productive exploration if triggered prematurely*
- *Adds cognitive load to monitor reasoning*

---

## Democratization of Tooling via Agents

`democratization-of-tooling-via-agents` · [View Original →](https://agentic-patterns.com/patterns/democratization-of-tooling-via-agents/)

### Flow (ASCII)

```plain text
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

*Non-engineering roles (sales, marketing, ops) need custom tools but lack programming skills to build them*

### Solution

AI 에이전트가 자연어 요청을 코드로 변환하여 도메인 전문가가 직접 도구를 만들 수 있게 지원

*AI agent translates natural language requests into code, enabling domain experts to create their own tools*

### When to use

- 비개발자가 커스텀 도구 필요 시
- 간단한 대시보드/스크립트 생성
- 기존 코드의 간단한 버그 수정
- 도메인 전문가의 자체 자동화
- *Non-developers need custom tools*
- *Simple dashboard/script creation*
- *Quick bug fixes to existing code*
- *Domain experts want self-automation*

### Trade-offs: Pros

- 소프트웨어 접근성 민주화
- 도메인 전문 지식 직접 반영
- *Democratizes software access*
- *Domain expertise directly applied*

### Trade-offs: Cons

- 복잡한 시스템에는 한계
- 품질/보안 검토 필요
- *Limited for complex systems*
- *Requires quality/security review*

---

## Human-in-the-Loop Approval

`human-in-loop` · [View Original →](https://agentic-patterns.com/patterns/human-in-loop/)

### Flow (ASCII)

```plain text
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

*Auto-executing dangerous operations (DB delete, deploy) causes safety/compliance issues. Blocking all defeats automation*

### Solution

고위험 작업에만 인간 승인 게이트 삽입. 안전 작업은 자동, 위험 작업만 Slack 등으로 승인 요청

*Insert human approval gate only for high-risk ops. Safe ops auto-execute, risky ones require Slack approval*

### When to use

- DB: DELETE, DROP, ALTER
- API: 결제, 이메일, 웹훅
- 시스템: 방화벽, 권한 변경
- 규정: GDPR, HIPAA, SOC2
- *DB: DELETE, DROP, ALTER*
- *API: Payments, emails, webhooks*
- *System: Firewall, permission changes*
- *Compliance: GDPR, HIPAA, SOC2*

### Trade-offs: Pros

- 안전한 자동화
- 감사 추적
- *Safe automation*
- *Audit trail*

### Trade-offs: Cons

- 인간 응답 대기
- 승인 피로도
- *Human response latency*
- *Approval fatigue*

---

## Human-in-the-Loop Approval Framework

`human-in-loop-approval-framework` · [View Original →](https://agentic-patterns.com/patterns/human-in-loop-approval-framework/)

### Flow (ASCII)

```plain text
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

*Autonomous agents need to execute high-risk operations (DB changes, deployments), but unsupervised execution creates unacceptable safety risks.*

### Solution

Slack/이메일/SMS를 통해 고위험 기능에 인간 승인 게이트를 삽입하고, 안전한 작업에 대해서는 에이전트 자율성 유지

*Insert human approval gates for high-risk functions via Slack/email/SMS, maintaining agent autonomy for safe operations.*

### When to use

- 프로덕션 DB 작업 (DELETE, DROP)
- 부작용이 있는 외부 API 호출 (결제)
- 규정 준수 민감 작업 (GDPR, HIPAA)
- *Production database operations (DELETE, DROP)*
- *External API calls with side effects (payments)*
- *Compliance-sensitive operations (GDPR, HIPAA)*

### Trade-offs: Pros

- 위험한 작업의 안전한 자율 실행
- 간편한 Slack 버튼 연동
- 규정 준수를 위한 감사 추적
- *Safe autonomous execution of risky ops*
- *Lightweight Slack button integration*
- *Audit trail for compliance*

### Trade-offs: Cons

- 인간의 가용성 필요
- 에이전트 워크플로우 병목 가능
- 승인 피로 위험
- *Requires human availability*
- *Can bottleneck agent workflows*
- *Risk of approval fatigue*

---

## Latent Demand Product Discovery

`latent-demand-product-discovery` · [View Original →](https://agentic-patterns.com/patterns/latent-demand-product-discovery/)

### Flow (ASCII)

```plain text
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

*Difficult to predict which features have real product-market fit before significant engineering investment.*

### Solution

확장 가능한 제품을 만들고 파워 유저가 기능을 어떻게 활용하는지 관찰 후 검증된 수요 제품화

*Build hackable products, observe how power users repurpose features, then productize validated demand.*

### When to use

- 확장 가능한 플랫폼 구축
- 기능 우선순위 결정
- 새로운 제품 탐색
- *Building extensible platforms*
- *Feature prioritization*
- *New product exploration*

### Trade-offs: Pros

- 행동으로 검증된 수요
- 위험 감소
- *Behavior-validated demand*
- *Reduced risk*

### Trade-offs: Cons

- 확장 인프라 필요
- 파워 유저 != 일반 사용자
- *Extension infra needed*
- *Power users != mainstream*

---

## Spectrum of Control / Blended Initiative

`spectrum-of-control-blended-initiative` · [View Original →](https://agentic-patterns.com/patterns/spectrum-of-control-blended-initiative/)

### Flow (ASCII)

```plain text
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

*One-size-fits-all agent autonomy doesn't fit varying task complexity or user familiarity*

### Solution

낮음(탭 완성)부터 높음(백그라운드 에이전트)까지 제어 모드 스펙트럼을 제공하여 사용자가 전환 가능하게 함

*Provide a spectrum of control modes from low (tab-complete) to high (background agent) that users can switch between*

### When to use

- IDE/에디터 통합
- 한 세션 내 다양한 작업 복잡도
- 서로 다른 편안함 수준을 가진 사용자들
- *IDE/editor integrations*
- *Varying task complexity within one session*
- *Users with different comfort levels*

### Trade-offs: Pros

- 모든 작업 크기에 유연함
- 사용자가 원하는 제어 수준 유지
- *Flexible for all task sizes*
- *User maintains desired control level*

### Trade-offs: Cons

- 여러 모드로 인한 UX 복잡성
- 모드 전환 학습 곡선
- *UX complexity with multiple modes*
- *Learning curve for mode switching*

---

## Team-Shared Agent Configuration

`team-shared-agent-configuration` · [View Original →](https://agentic-patterns.com/patterns/team-shared-agent-configuration/)

### Flow (ASCII)

```plain text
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

*Independent agent configs per developer cause inconsistent behavior, permission friction, and duplicated effort across the team.*

### Solution

에이전트 설정을 버전 관리에 코드로 저장하여 git pull로 팀 전체 공유 가능하게 함

*Store agent configuration in version control as code, enabling team-wide sharing via git pull.*

### When to use

- 여러 팀원이 AI 에이전트 사용
- 일관된 에이전트 동작이 중요
- 새 팀원의 빠른 온보딩 필요
- *Multiple team members use AI agents*
- *Consistent agent behavior is critical*
- *New members need quick onboarding*

### Trade-offs: Pros

- 일관된 팀 경험
- 빠른 온보딩
- *Consistent team experience*
- *Faster onboarding*

### Trade-offs: Cons

- 개인 유연성 감소
- 시간이 지나면 설정 비대화
- *Less individual flexibility*
- *Config sprawl over time*

---

## Agent-Assisted Scaffolding

`agent-assisted-scaffolding` · [View Original →](https://agentic-patterns.com/patterns/agent-assisted-scaffolding/)

### Flow (ASCII)

```plain text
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

*Starting new features involves writing repetitive boilerplate and foundational code, which is time-consuming.*

### Solution

AI를 사용해 고수준 설명으로부터 초기 구조, 파일, 보일러플레이트를 생성한 후 핵심 로직에 집중

*Use AI to generate initial structure, files, and boilerplate from high-level descriptions, then focus on core logic.*

### When to use

- 새 기능 또는 모듈 개발
- 반복적인 프로젝트 설정 작업
- 일관된 구조가 필요할 때
- *New feature or module development*
- *Repetitive project setup tasks*
- *Consistent structure requirements*

### Trade-offs: Pros

- 빠른 프로젝트 시작
- 일관된 초기 구조
- *Quick project kickstart*
- *Consistent initial structure*

### Trade-offs: Cons

- 기존 컨벤션과 불일치할 수 있음
- 생성된 코드 검토 필요
- *May not match existing conventions*
- *Requires review of generated code*

---

## Seamless Background-to-Foreground Handoff

`seamless-background-to-foreground-handoff` · [View Original →](https://agentic-patterns.com/patterns/seamless-background-to-foreground-handoff/)

### Flow (ASCII)

```plain text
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

*Background agents can handle complex tasks autonomously but may achieve only 90% correctness. A clunky handoff process to human control negates the automation benefits.*

### Solution

백그라운드 에이전트 작업에서 포그라운드 인간 제어로 매끄럽게 전환되도록 설계하고, 컨텍스트를 보존하여 나머지 10%를 효율적으로 수정 가능하게 함.

*Design systems allowing seamless transition from background agent work to foreground human control, preserving context so users can refine the remaining 10% efficiently.*

### When to use

- 백그라운드 에이전트가 거의 완성된 작업 생성 시
- 완료에 인간 감각이 필요한 작업
- 자율 PR 생성 개발자 워크플로우
- *Background agents producing near-complete work*
- *Tasks requiring human finesse for completion*
- *Developer workflows with autonomous PR generation*

### Trade-offs: Pros

- 자율 처리 능력 활용
- 최종 마무리에 인간 제어 유지
- 전환 시 컨텍스트 보존
- *Leverages autonomous processing power*
- *Retains human control for final touches*
- *Preserves context across transition*

### Trade-offs: Cons

- 신중한 UX 설계 필요
- 컨텍스트 핸드오프 복잡성
- 워크플로우 중단 가능
- *Requires careful UX design*
- *Context handoff complexity*
- *May create workflow interruptions*

---

## Verbose Reasoning Transparency

`verbose-reasoning-transparency` · [View Original →](https://agentic-patterns.com/patterns/verbose-reasoning-transparency/)

### Flow (ASCII)

```plain text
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

*Complex agents behave like black boxes; users cannot understand why decisions were made or debug unexpected behavior.*

### Solution

온디맨드 상세 모드(예: Ctrl+R) 제공하여 추론 단계, 도구 선택 이유, 원시 출력 표시

*Provide on-demand verbose mode (e.g., Ctrl+R) showing reasoning steps, tool selection rationale, and raw outputs.*

### When to use

- 예상치 못한 에이전트 동작 디버깅
- 에이전트 결정에 대한 신뢰 구축
- 효과적인 프롬프팅 학습
- *Debugging unexpected agent behavior*
- *Building trust in agent decisions*
- *Learning effective prompting*

### Trade-offs: Pros

- 더 나은 디버깅과 신뢰
- 프롬프트 개선에 도움
- *Better debugging and trust*
- *Helps users improve prompts*

### Trade-offs: Cons

- 정보 과부하 위험
- 내부 복잡성 노출 가능
- *Information overload risk*
- *May expose internal complexity*

---

## Agent-Friendly Workflow Design

`agent-friendly-workflow-design` · [View Original →](https://agentic-patterns.com/patterns/agent-friendly-workflow-design/)

### Flow (ASCII)

```plain text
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

*Agents struggle when workflows are too rigid or humans micromanage technical decisions.*

### Solution

명확한 목표, 적절한 자율성, 구조화된 I/O, 반복적인 피드백 루프를 가진 워크플로우 설계

*Design workflows with clear goals, appropriate autonomy, structured I/O, and iterative feedback loops.*

### When to use

- 에이전트를 기존 프로세스에 통합할 때
- 에이전트 성능이 최적이 아닐 때
- 새로운 인간-AI 워크플로우 구축 시
- *Integrating agents into existing processes*
- *Agent performance is suboptimal*
- *Building new human-AI workflows*

### Trade-offs: Pros

- 에이전트 역량 극대화
- 더 나은 인간-AI 협업
- *Maximizes agent capabilities*
- *Better human-AI collaboration*

### Trade-offs: Cons

- 워크플로우 재설계 필요
- 신뢰 구축이 필요할 수 있음
- *Requires workflow redesign*
- *May need trust building*

---

{% endraw %}
