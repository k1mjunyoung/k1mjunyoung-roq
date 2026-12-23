---
title: "[번역] pstack README: AI 에이전트에게 엄밀한 엔지니어링을 시키는 스킬 모음"
description: "AI 에이전트에게 엄밀한 엔지니어링을 시키는 pstack README 한국어 번역"
date: 2026-12-03
tags: ["translation", "pstack", "Cursor", "Claude Code", "ai"]
link: "/기술/ai/번역-pstack-readme/"
---

> 이 글은 [cursor/plugins 저장소의 pstack README](https://github.com/cursor/plugins/tree/main/pstack)를 한국어로 옮긴 번역문입니다. 원문은 poteto(Lauren Tan)가 썼고 MIT 라이선스입니다. 번역 기준일은 2026-12-03(main 브랜치)이며, 이후 원문이 바뀌었을 수 있습니다. 명령어, 스킬 이름, 모델 이름은 원문 그대로 두었고, 상대 링크는 GitHub 절대 링크로 바꿨습니다.

저는 [poteto](https://x.com/poteto)입니다. 대통령이나 CEO는 아니지만 Meta, Netflix, Cursor에서 수백만 줄의 코드를 다뤄 왔습니다. React 코어 팀에서 React Compiler를 만들고 유지보수하는 일도 하고 있습니다.

AI가 슬롭(slop) 코드를 너무 많이 쓴다는 인식이 커지고 있습니다. 저도 동의합니다. 슬롭을 찍어 내는 스무 명짜리 팀처럼 출시하고 싶지 않습니다. 품질이 따라오지 않는 처리량은 제가 바라는 목표가 아닙니다. 빠르게 가고 싶다면 먼저 깊게 파고들어야 합니다.

**pstack은 제 답입니다.** 제가 Cursor에서 고품질 코드를 출시하려고 매일 쓰는 스킬 그대로입니다. 이것이 Cursor를 진짜 엔지니어링 팀으로 만들어 줍니다. 목표는 코드 줄 수(LOC)를 최대화하는 것이 아니라 오히려 그 반대입니다. pstack은 더 적은 코드를, 더 높은 품질로 쓰도록 돕습니다.

**pstack은 두려움 없는 병렬 작업을 가능하게 합니다.** 에이전트 하나를 깊게 몰아붙여 좋고 검증 가능한 코드를 쓰게 만들 수 있다면, 자신 있게 병렬로 돌릴 수 있습니다. `poteto-mode`로 에이전트를 여러 개 띄우면 각자 엄격한 엔지니어링 원칙을 적용해 일할 것이라고 믿어도 됩니다.

**Cursor는 모든 장점을 한곳에 모아 줍니다.** 최신 모델마다 강점과 약점이 다릅니다. pstack에서는 어떤 모델이든 쓸 수 있습니다. 실제로 제 스킬 상당수는 모델마다 다른 강점을 살리려고 여러 모델을 함께 쓰는 워크플로를 사용합니다.

포크해서 개선하고 내 것으로 만드세요. PR도 환영합니다!

## 설치

```bash
/add-plugin pstack
```

Claude Code에서는 다음과 같이 합니다.

```bash
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

Claude Code는 서드파티 마켓플레이스의 자동 업데이트를 꺼 두기 때문에 pstack은 설치한 버전에 머뭅니다. 자동 업데이트를 켜려면 `/plugin`을 실행해 **marketplaces** 탭을 열고 `cursor-plugins`를 선택한 뒤 **enable auto-update**를 고르세요. 수동으로 한 번만 업데이트하려면 `claude plugin update pstack@cursor-plugins`를 실행합니다.

Claude Code는 플러그인의 명령어와 에이전트 앞에 접두사를 붙입니다. 그래서 `/poteto-mode`는 `/pstack:poteto-mode`가 됩니다. 나머지 Cursor 이름이 어떻게 바뀌는지는 [Claude Code 어댑터](https://github.com/cursor/plugins/blob/main/pstack/docs/harness/claude-code.md)에 정리돼 있습니다. Claude Code에서 `/pstack:setup-pstack`을 실행하면 선택한 모델이 `~/.claude/rules/pstack-models.md`에 기록됩니다. bugbot이나 automations처럼 Cursor 전용 기능이 필요한 단계는 한 줄짜리 안내만 남기고 건너뜁니다.

Claude Code는 저장소 루트의 [`harness/pstack/`](https://github.com/cursor/plugins/tree/main/harness/pstack)에서 이 README와 가이드를 포함한 pstack의 생성된 사본을 설치합니다. pstack을 수정한 뒤에는 저장소 루트에서 `node scripts/generate-pstack-harness-trees.mjs`를 실행하고 결과를 커밋하세요. 생성된 사본이 최신이 아니면 CI가 실패합니다.

## 시작하기

두 단계입니다.

1. [`/setup-pstack`](https://github.com/cursor/plugins/blob/main/pstack/skills/setup-pstack/SKILL.md)을 실행해 추론 예산(reasoning budget)을 고르고 쓸 모델을 선택합니다.
2. 엄밀함이 필요한 일이면 언제든 [`/poteto-mode`](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md)를 씁니다.

처음이라면 [pstack 가이드](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/README.md)를 보세요. 설정과 프롬프트 작성부터 검증, 밤샘 실행까지 실제 작업 하나를 따라가며 안내합니다. 막혔거나 어떤 스킬이 맞는지 모르겠다면 [`/poteto-help`](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-help/SKILL.md)에게 물어보세요.

이게 전부입니다. 나머지 스킬은 특정 상황에서 쓰는 것이고, 모드 스킬이 필요할 때 알아서 불러 씁니다. 기본 설정에서는 코드 위임(기능, 리팩터링, 버그 수정, 성능, hillclimb), 글쓰기, 판단 작업이 모두 opus 5.5(xhigh)로 가고, 어떤 역할도 xhigh를 넘겨 돌지 않습니다. 리뷰 패널 밖에서는 fable 5.2를 직접 지정하거나, 같은 브리프로 opus 5.5를 두 번 돌려 실패했을 때만 실행됩니다. 기본 패널은 fable 5.2 / opus 5.5 / gemini 4 neon입니다. [`/setup-pstack`](https://github.com/cursor/plugins/blob/main/pstack/skills/setup-pstack/SKILL.md)으로 이 모든 것을 바꿀 수 있습니다.

## 사용법

작업을 시작할 때 [`/poteto-mode`](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md)를 씁니다. 요청을 읽고 플레이북(playbook) 중에서 맞는 것을 고른 뒤, 단계가 필요로 할 때마다 다른 스킬을 실행합니다.

작업 내용을 입력하기 전에 `/` 메뉴에서 `/poteto-mode`를 먼저 고르세요. 그래야 Cursor가 그 스킬을 메시지에 붙입니다.

### 그냥 `/poteto-mode`를 쓰세요

이 스킬이 핵심 지름길입니다. 에이전트가 엄밀한 엔지니어링 작업을 해 줘야 할 때마다 저는 이걸 씁니다. 플레이북이 스물두 개 들어 있습니다.

```text
/poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even when idle. repro
first, then fix and verify.
```

```text
/poteto-mode i'm going to bed. land the stack even if ci flakes. i want everything merged by
morning.
```

(위 예시는 에이전트에게 보내는 프롬프트라서 원문 그대로 두었습니다. 첫 번째는 "이 PR에 가만히 있어도 750ms마다 스크롤이 밀리는 미묘한 버그가 있다. 먼저 재현하고, 고치고, 검증해라"이고, 두 번째는 "자러 간다. CI가 불안정해도 스택을 머지해라. 아침까지 전부 머지돼 있었으면 좋겠다"입니다.)

<details>
<summary>스물두 개의 플레이북</summary>

| 플레이북 | 용도 |
|---|---|
| [investigation](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/investigation.md) | 읽기 전용 질문. x는 어떻게 동작하는지, y는 왜 이렇게 만들었는지, 확실한지. |
| [bug fix](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/bug-fix.md) | 결함을 재현하고 근본 원인을 찾아, 실행 중 증거와 함께 고칩니다. |
| [perf](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/perf-issue.md) | 측정된 느려짐을 추적하고 기준선(baseline)과 비교해 개선합니다. |
| [hillclimb](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/hillclimb.md) | 지표 하나를 목표치까지 과학적으로 계속 개선합니다. 가설을 세워 전후를 측정하는 일을 반복하고, 채택한 개선마다 커밋 하나를 남깁니다. |
| [runtime forensics](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/runtime-forensics.md) | 계측 정보로 실시간 증상(누수, 유휴 CPU 스핀, 글리치)을 진단합니다. |
| [trace forensics](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/trace-forensics.md) | 캡처된 프로파일링 산출물(cpuprofile, trace, spindump, heap snapshot)을 진단합니다. |
| [feature](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/feature.md) | 이름 붙인 데이터 형태에서 출발해 새로운 동작이나 바뀐 동작을 만듭니다. |
| [refactoring](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/refactoring.md) | 동작은 그대로 두고 구조나 형태만 바꿉니다. |
| [prototype](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/prototype.md) | 설계나 동작 결정을 싸게 내리거나, 갈림길을 관찰로 가리기 위한 버리는 스케치. |
| [visual parity](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/visual-parity.md) | 두 구현 사이의 UI를 픽셀 단위로 똑같이 맞춥니다. |
| [authoring a skill](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/authoring-a-skill.md) | `SKILL.md` 파일을 쓰거나 고칩니다. |
| [eval](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/eval.md) | 스킬이나 프롬프트 변경이 에이전트 행동에 미치는 영향을 블라인드로 테스트합니다. |
| [babysit](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/babysit.md) | PR 또는 스택을 머지 가능한 상태까지 끌고 갑니다. 충돌, 리뷰 스레드, CI를 처리합니다. |
| [shipping](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/shipping.md) | 초록불인 스택을 독립적으로 검증한 뒤, 연속으로 검증된 구간을 아래부터 차례로 머지합니다. 기본은 GitHub를 통하고, 가능하면 origin을 씁니다. |
| [autonomous run](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/autonomous-run.md) | 멈추지 않고 긴 작업을 끝까지 몰고 갑니다. |
| [autopilot-full](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/autopilot-full.md) | 서로 독립적인 PR들을 PR마다 담당자 하나씩 두고 머지까지 보냅니다. 코드가 준비된 head마다 스웜(swarm)이 검증하고, 이후 패치가 바뀔 때마다 새로 검사합니다. |
| [autopilot-stack](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/autopilot-stack.md) | 머지를 뺀 autopilot-full. 사람이 검토하고 머지하도록 PR을 만들고 검증합니다. PR은 자신이 기반으로 하는 PR 위에만 쌓습니다. |
| [session pickup](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/session-pickup.md) | 이전 에이전트가 하던 작업을 이어받거나 인계받습니다. |
| [pause safely](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/pause-safely.md) | 진행 중인 작업을 나중에 다시 시작할 수 있게 깔끔하게 중단합니다. |
| [multi-phase plan](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md) | 여러 단계나 쌓인 PR에 걸친 작업. |
| [worktree cleanup](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/worktree-cleanup.md) | 머지됐거나 버려진 worktree와 오래된 iOS 시뮬레이터를 안전 장치를 걸고 정리해 디스크를 되찾습니다. |
| [opening a pr](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/opening-a-pr.md) | 작고 순서 있는 커밋들로, conventional commits 형식의 제목과 브리핑 스타일 본문을 갖춘 PR을 엽니다. 다른 모든 플레이북의 마지막에 호출됩니다. |

</details>

호출되면 다음과 같이 동작합니다.

1. 작업을 [플레이북](https://github.com/cursor/plugins/tree/main/pstack/skills/poteto-mode/playbooks)과 맞춰 보고, 그 플레이북의 단계를 그대로 복사해 첫 항목으로 하는 할 일 목록을 엽니다.
2. 단계가 시작될 때마다 다른 스킬로 보냅니다.
3. 받는 사람과 유지보수하는 사람의 입장에 맞춰, 슬롭을 뺀 답변을 씁니다.

전체 규칙과 플레이북은 [`skills/poteto-mode/SKILL.md`](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md)에 있습니다.

`/poteto-mode`를 여러 턴에 걸쳐 켜 두려면, `/` 메뉴에서 고른 뒤 Enter 대신 option+Enter(Mac) 또는 alt+Enter(Windows)를 누르세요. 그러면 [커스텀 모드](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)가 되고, Cursor의 에이전트 창과 CLI에서 제공합니다. 모드를 끝낼 때까지 매 턴 컨텍스트에 남습니다. 그냥 Enter를 누르면 한 메시지에만 붙습니다.

`/poteto-mode`는 Cursor의 `/loop` 명령과 아주 잘 맞습니다. 엄밀함을 잃지 않고 Cursor를 몇 시간씩 일하게 만들 수 있습니다.

## 스킬

`/poteto-mode`는 이 중 대부분을 필요할 때 알아서 실행합니다(`why`, `architect`, `arena`, `swarm`, `interrogate`, `unslop`, `no-comments`, `technical-writing`, `tdd`, 그리고 원칙들). 아래 표는 특정 스킬을 직접 쓰고 싶을 때를 위한 것입니다.

```text
/how do we cancel runs? do we have an n+1 when we look up every run to cancel?
```

```text
/interrogate review this pr.
```

<details>
<summary>모든 스킬</summary>

| 스킬 | 이럴 때 씁니다 |
|---|---|
| [`/poteto-mode`](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md) | 사소하지 않은 모든 작업의 기본 진입점. |
| [`/poteto-help`](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-help/SKILL.md) | pstack이 처음이거나, 어떤 스킬, 플레이북, 원칙이 맞는지 모를 때. 무엇을 하려는지 파악하고, 그 부분에 답하고, 입력할 프롬프트를 건네줍니다. `/poteto-help`를 직접 입력할 때만 실행됩니다. |
| [`/in-your-own-words`](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md) | 에이전트가 시작하기 전에 내 목표와 문제를 자기 말로 다시 설명해 주길 원할 때. `/in-your-own-words`를 직접 입력할 때만 실행됩니다. |
| [`/sharpen`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md) | 프롬프트를 보내기 전에 더 크게가 아니라 더 깊게 만들고 싶을 때. 내가 요청하지 않았지만 최고의 전문가라면 했을 일, 그가 출발점으로 삼을 원자료, 그의 방법과 도구, 결과가 맞는지 확인하는 외부 검증을 짚어 줍니다. 다시 쓴 프롬프트를 돌려주며, 이 프롬프트는 실험으로 가를 수 있는 선택은 에이전트가 프로토타입으로 확인하게 하고 제품이나 취향의 선택은 나에게 남겨 둡니다. 작업 자체는 하지 않습니다. `/sharpen`을 직접 입력할 때만 실행됩니다. |
| [`/reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) | 무엇을 만드는지 이름을 붙이지 못해서 에이전트에게 분명하게 요청하지 못할 때. 내 파일과 내 말에서 출발합니다. 그 내용이 둘 이상의 문제를 가리킬 수 있다면, 가능한 두세 가지와 각각을 구분하는 신호를 나열하고 가장 그럴듯한 것을 고릅니다. 그런 다음 내가 만들 것을 얼마나 바꿀지를 기준으로 순위를 매긴 전문 용어 8~12개를 제시하는데, 각 용어는 내 설명의 어느 부분을 가리키는지와 링크를 확인한 실제 프로젝트 하나에 연결됩니다. 같은 문제를 다른 이름으로 풀어 온 인접 분야 두세 곳에서 용어를 빌려 오고, 각 비유가 어디서 어긋나는지 알려 준 다음, 새 용어로 내 설명을 다시 씁니다. `/reframe`을 직접 입력할 때만 실행됩니다. |
| [`/how`](https://github.com/cursor/plugins/blob/main/pstack/skills/how/SKILL.md) | 어떤 서브시스템이 어떻게 동작하는지 순서대로 설명받고 싶을 때. |
| [`/why`](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md) | 무언가를 왜 이렇게 만들었는지 알고 싶을 때. 코드가 아니라 기록에서 답합니다. 그것을 도입한 커밋과 PR 토론, 이후의 각 변경을 보고, 기록이 부족하면 다른 출처도 씁니다. 작성자들이 쓴 내용을 인용하고, 스스로 추론한 부분을 표시하며, 기록이 답하지 못하는 부분은 그렇다고 말합니다. |
| [`/recall`](https://github.com/cursor/plugins/blob/main/pstack/skills/recall/SKILL.md) | 작업을 시작하거나 재개할 때, 어떤 주제에 대한 최근 맥락을 내 채팅 기록과 공유 기록에서 복원해 간결한 현재 상태 브리프로 받고 싶을 때. |
| [`/ketchup`](https://github.com/cursor/plugins/blob/main/pstack/skills/ketchup/SKILL.md) | 내 마지막 메시지 이후 이 채팅에서 바뀐 것을 쉬운 말과 작은 그림으로 알고 싶을 때. 내 결정을 기다리는 항목은 모두 나열되고, 답장만 읽고도 결정할 수 있습니다. 그래서 답이 길어지더라도 그렇게 합니다. |
| [`/ketchup-video`](https://github.com/cursor/plugins/blob/main/pstack/skills/ketchup-video/SKILL.md) | `/ketchup`의 따라잡기 내용을 자막이 달린 짧은 슬라이드 영상으로 받고 싶을 때. 내 결정을 기다리는 항목은 영상 아래 텍스트로 붙습니다. |
| [`/blast-radius`](https://github.com/cursor/plugins/blob/main/pstack/skills/blast-radius/SKILL.md) | 작아 보이는 변경이 다른 무엇을 망가뜨릴 수 있는지 알고 싶을 때. 안전하다는 근거 하나를 주장이 아니라 코드 실행으로 증명해서 보여 줍니다. |
| [`/architect`](https://github.com/cursor/plugins/blob/main/pstack/skills/architect/SKILL.md) | 함수 경계를 넘나드는 코드를 쓰기 직전에, 호출하는 쪽의 사용 방식, 타입, 모듈 형태를 먼저 정리하고 싶을 때. |
| [`/arena`](https://github.com/cursor/plugins/blob/main/pstack/skills/arena/SKILL.md) | 같은 일에 대해 N개의 병렬 시도를 받고, 각각의 좋은 부분만 골라 쓰고 싶을 때. |
| [`/swarm`](https://github.com/cursor/plugins/blob/main/pstack/skills/swarm/SKILL.md) | 서로 다른 조각이나 경합 상황에 N개의 병렬 워커를 보내고, 하나로 취합한 보고서를 받고 싶을 때. |
| [`/interrogate`](https://github.com/cursor/plugins/blob/main/pstack/skills/interrogate/SKILL.md) | diff가 있고 여러 모델이 그것을 깨 보게 하고 싶을 때. 실제 실행으로 입증된 발견만 남깁니다. |
| [`/automate-me`](https://github.com/cursor/plugins/blob/main/pstack/skills/automate-me/SKILL.md) | 내가 실제로 일해 온 방식에서 뽑아 만든 나만의 `-mode` 스킬을 갖고 싶을 때. |
| [`/make-bot-ui`](https://github.com/cursor/plugins/blob/main/pstack/skills/make-bot-ui/SKILL.md) | 버튼을 누르면 웹훅으로 Grok Bot을 깨우는 페이지나 대시보드를 만들고 싶을 때. 발신자 키 전달과 Tailscale까지 포함합니다. |
| [`/setup-pstack`](https://github.com/cursor/plugins/blob/main/pstack/skills/setup-pstack/SKILL.md) | 역할마다 pstack이 쓸 모델을 고르고 싶을 때. 쓸 수 있는 모델을 감지해 설정 규칙을 씁니다. |
| [`/reflect`](https://github.com/cursor/plugins/blob/main/pstack/skills/reflect/SKILL.md) | 긴 작업이 끝났고 그 방법을 스킬 수정으로 남기고 싶을 때. |
| [`/correct`](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md) | 에이전트의 같은 실수를 계속 바로잡고 있을 때. 기록에서 실수 유형을 찾아내고, 각각을 통할 수 있는 가장 높은 층(아키텍처, 그다음 타입, 린트, CI, 그다음 테스트, 문서는 마지막)에서 고치며, 각 규칙과 그것을 강제하는 수단을 짝지은 표를 유지합니다. |
| [`/teach`](https://github.com/cursor/plugins/blob/main/pstack/skills/teach/SKILL.md) | 변경이나 서브시스템을 요약만 받는 게 아니라 실제로 이해하고 싶을 때. how와 why를 실행해 하나의 쉬운 설명으로 엮고, 그림을 하나씩 쌓아 가며 설명합니다. |
| [`/tdd`](https://github.com/cursor/plugins/blob/main/pstack/skills/tdd/SKILL.md) | 버그를 고치는데 값싸게 돌릴 수 있는 로컬 테스트 경로가 있을 때. 실패하는 테스트를 먼저 쓰고 그다음에 고칩니다. |
| [`/benchmark-checklist`](https://github.com/cursor/plugins/blob/main/pstack/skills/benchmark-checklist/SKILL.md) | 벤치마크를 돌렸거나 속도 향상, 성능 저하를 측정했을 때. 보고하거나 그 수치로 행동하기 전에 수치를 검증합니다(한계 요인, 튜닝, 오류, 반복 실행, 종단 간 관련성). |
| [`/no-comments`](https://github.com/cursor/plugins/blob/main/pstack/skills/no-comments/SKILL.md) | 리뷰 전에 주석을 걷어 낼 때. Comment Sicko를 띄우고, 받아들인 지적을 고치고, 주장된 제약 조건을 코드로 표현하는 방법을 제안합니다. |
| [`/typescript-best-practices`](https://github.com/cursor/plugins/blob/main/pstack/skills/typescript-best-practices/SKILL.md) | TypeScript를 읽거나 고칠 때. 타입 시스템 규율 원칙을 구체적인 문법으로 뒷받침합니다. |
| [`/figure-it-out`](https://github.com/cursor/plugins/blob/main/pstack/skills/figure-it-out/SKILL.md) | 맞는 기본 제공 플레이북이 없을 때. 그 작업에 맞는 엄밀하고 감사 가능한 플레이북을 설계합니다. |
| [`/show-me-your-work`](https://github.com/cursor/plugins/blob/main/pstack/skills/show-me-your-work/SKILL.md) | 검토할 수 있는 결정 기록이 필요할 때. 결정을 커밋 가능한 tsv에 기록합니다. |
| [`/create-verification-skill`](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md) | 프로젝트에 앱 동작을 증명하는 스크립트화된 방법이 없을 때. 기능 지도(feature map)가 있는 프로젝트 전용 verify 스킬을 어떤 언어나 플랫폼에서든 생성합니다. |
| [`/maintain-verification-skill`](https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-verification-skill/SKILL.md) | verify 스킬의 기능 지도가 앱과 어긋났을 때. 소스 웨이브와 실서비스 점검 한 번으로, 입증된 수정을 많아야 PR 하나에 담습니다. |
| [`/create-formal-verification-skill`](https://github.com/cursor/plugins/blob/main/pstack/skills/create-formal-verification-skill/SKILL.md) | 테스트로는 경합, 재시도, 상태 머신, 파서, unsafe 코드가 깨지는 경우에 닿을 수 없을 때. 알맞은 도구로 속성 하나를 검증하고, 변경할 때마다 다시 확인하는 프로젝트 전용 스킬을 생성합니다. |
| [`/maintain-formal-verification-skill`](https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-formal-verification-skill/SKILL.md) | 형식 검증이 다루는 코드가 마지막 검증 이후 바뀌었을 때. 모델, 하네스, 속성을 코드에 맞게 고치고 다시 돌리며, 각 실패가 검증의 어긋남인지 코드의 버그인지 알려 줍니다. |
| [`/statechart`](https://github.com/cursor/plugins/blob/main/pstack/skills/statechart/SKILL.md) | 동작이나 증명을 책임지는 사람이 명세를 읽는 대신 직접 봐야 할 때. TLA+ 모델이나 Lean 4 증명을 검사해 mermaid로 그리고, 규칙을 깨는 곳과 증명되지 않은 틈을 각각 표시하며, 거기에 이르는 가장 짧은 경로를 알려 줍니다. |
| [`/unslop`](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md) | 글을 다듬을 때. AI 티가 나는 표현을 제거합니다. |
| [`/bro`](https://github.com/cursor/plugins/blob/main/pstack/skills/bro/SKILL.md) | 마지막 메시지를 전문 용어 없이 평범한 사람의 말로 다시 듣고 싶을 때. |
| [`/technical-writing`](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md) | 문서, RFC, README, PR 설명, 커밋 메시지를 위한 계층형 문서 표준(Diátaxis + Google 개발자 문서 스타일 + STE + Global English). |

</details>

### 예시

저는 대부분 작업을 시작할 때 `/poteto-mode`를 입력하고 플레이북으로 보내게 둡니다. 나머지 스킬은 단계가 필요로 할 때 실행됩니다. 직접 꺼내 쓰는 몇 가지가 있습니다.

<details>
<summary>모든 예시</summary>

예시는 에이전트에게 보내는 프롬프트라서 원문 그대로 두었습니다.

```text
bug fix:           /poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even
                   when idle. repro first, then fix and verify.
perf:              /poteto-mode a big list takes a second or two to load even though we virtualize.
                   run a cpu trace and tell me why.
feature:           /poteto-mode build a small feature behind a feature flag. verify it really works.
prototype:         /poteto-mode build two prototypes of the markdown renderer so we can compare.
                   spawn an agent for each.
multi-phase:       /poteto-mode open source these skills as a plugin. nothing internal leaks, work
                   in a temp dir, show me the dependency graph first.
overnight run:     /poteto-mode i'm going to bed. land the stack even if ci flakes. i want
                   everything merged by morning.
babysit:           /poteto-mode check on pr 123. anything outstanding?
visual parity:     /poteto-mode the row spacing is too tall when this flag is on. the second image
                   is correct. repro and fix until it matches.
figure it out:     /poteto-mode i'm stepping away. migrate every caller from the synchronous store
                   to the new async one, keeping behavior identical. i want to trust it was done
                   right when i'm back.
how:               /how do we cancel runs? do we have an n+1 when we look up every run to cancel?
why:               /why is this feature flag not on yet?
architect:         design this instrumentation to be high signal with no false positives. /architect
                   this first.
arena:             /arena take my prompt to the arena verbatim. i want to compare their proposals
                   with yours.
swarm:             /swarm check every package under packages/ against its check.sh. one worker per
                   package. one report.
interrogate:       /interrogate review this pr.
tdd:               /tdd implement
unslop:            can we unslop and tighten the new changes?
reflect:           /reflect that took too long. capture what we learned so the next run doesn't
                   repeat it.
correct:           /correct
show-me-your-work: /show-me-your-work keep a decision trail i can review when i'm back.
automate-me:       /automate-me
help:              /poteto-help which skill should i use to review this branch?
```

</details>

## `poteto-agent`와 Comment Sicko 서브에이전트

`/poteto-mode`는 그것을 받은 채팅 안에서 실행됩니다. 그 채팅이 플레이북, 할 일 목록, 모든 서브에이전트 생성을 맡습니다.

pstack은 실행 중에 생성되는 위임 대상의 래퍼로 [`subagent_type: "poteto-agent"`](https://github.com/cursor/plugins/blob/main/pstack/agents/poteto-agent.md)도 함께 제공합니다. 이 에이전트는 어떤 작업을 하기 전에 인라인 원칙 색인을 포함한 `poteto-mode` 전체를 읽습니다. `generalPurpose`로 대체하면 그 읽기를 건너뛰어 결과가 어긋납니다. 플레이북 자체를 실행하려고 `poteto-agent`를 띄우지는 마세요.

`/poteto-mode`와 `subagent_type: "poteto-agent"`는 같은 래퍼를 거쳐 실행됩니다.

pstack은 읽기 전용 주석 리뷰어인 [Comment Sicko](https://github.com/cursor/plugins/blob/main/pstack/agents/comment-sicko.md)도 `subagent_type: "comment-sicko"`로 제공합니다. 보통은 직접 부르지 않고 [`/no-comments`](https://github.com/cursor/plugins/blob/main/pstack/skills/no-comments/SKILL.md)를 통해 호출합니다.

## 원칙

원칙 하나당 짧은 스킬 하나, 모두 스물네 개입니다. `poteto-mode`는 이를 인라인으로 색인해 두고 작업을 시작할 때 그 색인을 읽습니다. 개별 파일은 다른 스킬이 원칙을 이름으로 참조하고, 색인이 각 원칙의 전체 규칙을 가리킬 수 있도록 있는 것입니다.

<details>
<summary>스물네 개의 원칙 전체</summary>

| 원칙 | 그룹 | 규칙 |
|---|---|---|
| [laziness-protocol](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-laziness-protocol/SKILL.md) | core | 삭제와, 문제를 푸는 가장 작은 변경 쪽으로 기웁니다. |
| [foundational-thinking](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-foundational-thinking/SKILL.md) | core | 로직을 쓰기 전에 적용합니다. 핵심 타입과 자료구조를 고를 때, 뼈대와 기능 작업의 순서를 정할 때, 동시에 움직이는 주체들이 무엇을 공유하는지 물을 때. 자료구조를 바로잡으면 그 아래 코드가 저절로 분명해집니다. |
| [redesign-from-first-principles](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-redesign-from-first-principles/SKILL.md) | core | 요구사항을 덧붙이지 말고, 처음부터 근본 가정이었던 것처럼 다시 설계합니다. |
| [attack-the-premise](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-attack-the-premise/SKILL.md) | core | 같은 전제를 공유하는 수정 둘 이상이 같은 관문에서 실패했을 때 적용합니다. 전제를 적어 놓고, 그 전제를 가정하는 수정을 또 쓰기 전에 전제 자체를 직접 시험합니다. |
| [subtract-before-you-add](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-subtract-before-you-add/SKILL.md) | core | 죽은 코드, 중복된 검증기, 스텁 참조를 먼저 걷어 내고 더 단순해진 바탕 위에 짓습니다. |
| [minimize-reader-load](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-minimize-reader-load/SKILL.md) | core | 질문에서 답까지의 층 수와 독자 머릿속의 숨은 상태를 셉니다. 호출자가 하나뿐인 래퍼는 합치고 변경 가능한 범위는 줄입니다. |
| [outcome-oriented-execution](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-outcome-oriented-execution/SKILL.md) | core | 단계 경계가 분명한 계획된 재작성과 마이그레이션 중에 적용합니다. 목표 아키텍처로 수렴하고, 버려질 호환 코드로 매끄러운 중간 상태를 보존하지 않습니다. |
| [experience-first](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-experience-first/SKILL.md) | core | 구현의 편의보다 사용자의 기쁨을 택합니다. 거친 기능 여럿보다 다듬어진 기능 몇 개를 냅니다. |
| [exhaust-the-design-space](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-exhaust-the-design-space/SKILL.md) | core | 확정하기 전에 경쟁하는 프로토타입 2~3개를 만들어 나란히 비교합니다. |
| [build-the-lever](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-build-the-lever/SKILL.md) | core | 대량 작업만이 아니라 사소하지 않은 모든 일(수정, 마이그레이션, 분석, 점검)에 적용합니다. 손으로 하지 말고 그 일을 하거나 증명하는 도구(codemod, 스크립트, 생성기, 서브에이전트가 따르는 스킬)를 만듭니다. 도구는 리뷰어가 다시 돌려 볼 수 있는 산출물입니다. |
| [model-the-domain](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-model-the-domain/SKILL.md) | architecture | 흩어진 조건문 대신 구조에 도메인을 담습니다. |
| [boundary-discipline](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-boundary-discipline/SKILL.md) | architecture | 방어 코드는 시스템 경계(CLI, 설정, 네트워크, 외부 API)에 모으고, 내부 타입은 신뢰하며, 비즈니스 로직은 순수 함수에 둡니다. |
| [type-system-discipline](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-type-system-discipline/SKILL.md) | architecture | 불가능한 상태는 표현할 수 없게 만들고, 의미 있는 원시 값에는 브랜드를 붙이고, 외부 데이터는 경계에서 파싱하고, 모든 variant를 빠짐없이 처리하고, 권위 있는 스키마에서 파생합니다. |
| [make-operations-idempotent](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-make-operations-idempotent/SKILL.md) | architecture | 앞선 실행이 어디까지 진행됐든 같은 최종 상태로 수렴하게 합니다. |
| [migrate-callers-then-delete-legacy-apis](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | architecture | 호환 계층을 남기지 말고, 같은 웨이브에서 호출자를 옮기고 옛 API를 삭제합니다. |
| [separate-before-serializing-shared-state](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md) | architecture | 먼저 공유 자체를 없앱니다. 공유된 쓰기 주체 하나가 진짜 불변식일 때만 구조적으로 직렬화합니다. |
| [prove-it-works](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-prove-it-works/SKILL.md) | verification | 작업을 마친 뒤, 완료를 선언하기 전에 적용합니다. 대리 지표나 자기 보고, "컴파일된다"가 아니라 실제 산출물(기능을 실행해 보고, 실제 값을 읽고, diff를 살펴봄)로 검증합니다. |
| [fix-root-causes](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-fix-root-causes/SKILL.md) | verification | 각 증상을 시스템이 처음 잘못된 곳까지 거슬러 올라가 거기서 고칩니다. 방어 코드가 수정이 되는 경우는 그것이 다루는 상태가 정당할 때뿐입니다. |
| [sequence-verifiable-units](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-sequence-verifiable-units/SKILL.md) | verification | 여러 단계의 작업(일괄 수정, 마이그레이션, 비슷한 편집의 연속)과 커밋, PR을 쌓는 방식에 적용합니다. 작업을 각각 검증 가능한 상태로 끝나는 작은 단위로 나누고, 다음으로 넘어가기 전에 점검하며, 순서 자체가 리뷰어에게 스스로를 증명하도록 전달 순서를 짭니다. |
| [test-behavior-not-implementation](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-test-behavior-not-implementation/SKILL.md) | verification | 테스트를 쓰거나 바꾸거나 남길 때 적용합니다. 코드의 사용자가 관찰할 수 있는 것을 검증해서, 그 동작이 깨지면 테스트가 실패하고 내부만 바뀌면 계속 통과하게 합니다. |
| [explain-the-number](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-explain-the-number/SKILL.md) | verification | 측정한 수치(속도 향상, 성능 저하, 처리량, 지연 시간, 평가 결과)를 믿거나 보고하거나 그에 따라 행동하기 전에 적용합니다. 그 수치를 제한하는 요인을 찾고, 내가 생각하는 작업이 아닌 다른 것을 측정한 것은 아닌지 배제합니다. |
| [guard-the-context-window](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-guard-the-context-window/SKILL.md) | delegation | 대량 작업은 서브에이전트에 맡기고, 메인 스레드에는 원본 페이로드 대신 요약만 둡니다. |
| [never-block-on-the-human](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-never-block-on-the-human/SKILL.md) | delegation | 진행하고, 결과를 보여 주고, 사람이 사후에 방향을 바로잡게 합니다. 확인은 되돌릴 수 없는 행동에만 씁니다. |
| [encode-lessons-in-structure](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-encode-lessons-in-structure/SKILL.md) | meta | 규칙을 글로 더 쓰는 대신 린트, 메타데이터 플래그, 런타임 검사, 스크립트로 박아 넣습니다. |

</details>

## 여기에 포함되지 않은 것

`poteto-mode`가 참조하지만 번들하지 않는 것들입니다.

- `/deslop`과 `deslop` 스킬은 `cursor-team-kit` 플러그인에 들어 있습니다.
- `control-cli`(CLI와 TUI용)와 `control-ui`(브라우저, Electron, 웹용)도 `cursor-team-kit`에 들어 있습니다.
- `/create-skill`은 Cursor 내장입니다. Cursor는 PR을 지켜보는 내장 `/autopilot`도 제공합니다. `poteto-mode` 안에서는 PR 상태 요청이 대신 [babysit 플레이북](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/babysit.md)으로 갑니다.

전체 세트를 원하면 pstack과 함께 `cursor-team-kit`도 설치하세요.

## 왜 계획 스킬이 없나요?

Cursor에는 이미 훌륭한 plan 모드가 있고 pstack과 잘 어울립니다. 하지만 저는 개인적으로 계획을 믿지 않습니다. 최고의 명세는 코드입니다. 계획을 세우고 싶다면 [`/poteto-mode`](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md)가 다루지만, 기본값은 아닙니다.

## 내 것으로 만들기

`poteto-mode`는 제 스타일입니다. 여러분은 꼭 그대로를 원하지 않을 수 있습니다.

[`/automate-me`](https://github.com/cursor/plugins/blob/main/pstack/skills/automate-me/SKILL.md)를 입력하세요. 최근 대화 기록을 훑어서 여러분이 실제로 일해 온 방식으로 `<your-name>-mode` 스킬을 초안으로 만들고, 밑바탕에서는 pstack을 거쳐 라우팅합니다. pstack을 바탕으로 두면서 `poteto-mode` 옆에 나만의 라우팅 스킬이 생깁니다.

모델도 설정할 수 있습니다. [`/setup-pstack`](https://github.com/cursor/plugins/blob/main/pstack/skills/setup-pstack/SKILL.md)을 입력하세요. 쓸 수 있는 모델을 감지하고, 각 역할(코드, 판단, 리뷰 패널)을 모델에 매핑하는 작은 상시 적용 규칙을 씁니다. 모든 스킬이 이 규칙을 읽고, 규칙이 없으면 적절한 기본값으로 돌아가므로 바꾸고 싶은 것만 덮어쓰면 됩니다.

기본값이 바뀌면, 바뀌기 전에 쓴 규칙은 `/setup-pstack`을 다시 실행할 때까지 옛 기본값을 계속 고정합니다. 다시 실행하면 알아볼 수 있는 옛 기본값은 교체하고, 기본값과 모델이 다른 다른 역할은 그대로 둡니다. 알아보지 못하는 고정을 풀려면 그 역할의 줄이나 파일 자체를 먼저 지우세요.

## 자동화

pstack은 잠들어 있는(dormant) [benny automation 팩](https://github.com/cursor/plugins/tree/main/pstack/automations/benny)도 제공합니다. benny는 Slack에 올라온 이슈 보고를 분류하고, 확인된 버그는 실제 UI 증거와 함께 재현하고 고칩니다. 이 팩의 파일은 슬래시 스킬로 등록되지 않습니다.

설정하려면 Cursor에 [`FOR_AGENTS.md`](https://github.com/cursor/plugins/blob/main/pstack/automations/benny/FOR_AGENTS.md)를 가리키세요. 설정은 팩을 대상 저장소의 `.cursor/automations/benny/`에 복사하고, 공유 스킬을 쓸 수 있게 그곳에서 pstack을 활성화하며, 사용자 설정은 복사한 팩 바깥에 둡니다. benny는 Cursor automations 위에서 돌아가므로 Cursor 전용입니다.

## 라이선스

MIT
