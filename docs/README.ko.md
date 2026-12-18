<p align="center"><img src="logo.png" alt="ParallelU" width="120"></p>

<h1 align="center">중국식 운세 리더</h1>

<p align="center"><sub>奇門算命師</sub></p>

<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <b>한국어</b> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center"><b>운세 앱은 필요 없습니다. 에이전트에게 물으면 진짜 명반으로 풀이해 줍니다.</b></p>

<p align="center">기문둔갑(奇門遁甲)과 사주(八字)를 위한 에이전트 skill: 오늘의 운세, 결정, 평생 명반, 궁합, 꿈 풀이. 명반은 내 컴퓨터에서 계산하고, 풀이는 에이전트가 내 언어로 씁니다.</p>

<p align="center">
  <a href="#quick-start">빠른 시작</a> ·
  <a href="../SKILL.md">Skill 원문</a> ·
  <a href="#just-talk">물어볼 수 있는 것</a> ·
  <a href="#privacy">개인정보</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center"><a href="hero.mp4"><img src="hero.webp" width="720" alt="오늘의 운세를 물으면 구궁반이 채워지고 가장 좋은 방위가 빛난다"></a></p>

<p align="center"><sub>화면의 명반은 2026년 12월 16일 09:00 스크립트 출력입니다. 답변은 줄인 예시입니다.</sub></p>

## 왜 중국식 운세 리더인가?

챗봇에게 기문둔갑 풀이를 부탁해도 손에 명반이 없으니 추측으로 채울 수밖에 없습니다. 이 skill은 먼저 에이전트에게 진짜 명반을 줍니다. 작은 Python 스크립트가 명반을 계산하고, 에이전트가 검증된 프롬프트 템플릿으로 풀이합니다.

- **앱도 계정도 필요 없음.** Claude, Claude Code, Codex, Cursor 등 skill을 지원하는 모든 에이전트에서 작동합니다.
- **추측이 아닌 계산.** 에이전트는 스크립트가 돌려준 천간·구성·팔문·팔신만 쓸 수 있고, 심한 흉격은 높은 점수보다 우선합니다.
- **내 컴퓨터 안에서.** 스크립트는 네트워크에 접속하지 않습니다. 서버도 API 키도 없습니다.

<a id="quick-start"></a>
## 빠른 시작

| 방법 | 이런 분께 | 시작하기 |
|---|---|---|
| **Skills 명령** | Claude Code, Codex, Cursor 등 skill 지원 에이전트 | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude Code 플러그인** | `/plugin`으로 관리 | `/plugin marketplace add ketherchau/chinese-fortune-teller`, 이어서 `/plugin install chinese-fortune-teller@parallelu` |
| **Skills 폴더** | skills 폴더를 읽는 모든 에이전트 | `git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller`(Codex: `~/.codex/skills/`) |
| **에이전트 없이** | 설치 불필요(로그인 필요) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

> **라이브러리는 하나:** Python 3.10 이상과 `pip install sxtwl==2.0.7`. Apple Silicon Mac 등 일부 시스템에서는 컴파일하므로 C++ 컴파일러가 필요합니다(Mac: `xcode-select --install`). 무엇이든 설치하기 전에 에이전트가 먼저 묻습니다.

<a id="get-started"></a>
## 단계별로 시작하기

각 단계는 그대로 에이전트에게 말하면 됩니다.

1. **skill 설치:** `npx skills add ketherchau/chinese-fortune-teller`
2. **라이브러리 추가:** "운세 skill에 필요한 걸 설치해 줘."
3. **테스트:** "운세 skill 자체 테스트를 실행해 줘." (`python3 scripts/test_reading.py`, skill 폴더에서)
4. **space 만들기:** "대화형 奇門算命師 space를 만들어 줘." 앱이나 space를 만들 수 있는 에이전트만 해당됩니다.
5. **오늘 묻기:** "오늘 하루 어때?"
6. **더 깊이:** "내 평생 명반을 봐 줘: 1990년 5월 15일 14:30생, 여성."

또는 이것을 한 번 붙여 넣으세요:

```text
chinese-fortune-teller skill(https://github.com/ketherchau/chinese-fortune-teller)을 설치하고 작동하는지 확인한 뒤, 가능하면 대화형 space를 만들고 오늘의 풀이를 줘. 무엇이든 설치하기 전에 먼저 물어봐.
```

- 정확한 출생 시각을 알면 알려 주세요. 모르면 그렇다고 말하세요. 풀이의 신뢰도가 크게 떨어지며, 에이전트가 시각을 추측해서는 안 됩니다.
- 출생 시각은 태어난 곳의 현지 시계 시각입니다.

<a id="just-talk"></a>
## 에이전트에게 말만 하세요

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="산 위 일출과 나침반" width="100%"><br><b>오늘</b><br><sub>"오늘 하루 어때?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="두 등불이 비추는 갈림길" width="100%"><br><b>결정</b><br><sub>"이번 주에 이 제안을 받아들여야 할까?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="서로 맴도는 두 마리 잉어" width="100%"><br><b>궁합</b><br><sub>"우리 잘 맞아?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="파도 위 초승달" width="100%"><br><b>꿈</b><br><sub>"홍수 꿈을 꿨어. 解夢"</sub></td>
  </tr>
</table>

| 내가 하는 말 | 에이전트가 하는 일 |
|---|---|
| "오늘 하루 어때?" | 지금 시진의 명반을 세우고 방위 순위를 매겨 운세를 씀 |
| "이번 주에 이 제안을 받아들여야 할까?" | 질문한 순간의 명반을 세워 질문에 맞게 풀이 |
| "내 평생 명반을 봐 줘: 1990년 5월 15일 14:30생, 여성." | 사주, 평생 명반(終身盤), 대운을 풀이 |
| "나에게 맞는 짝은 어떤 사람이야?" | 명반으로 이상적인 짝을 그려 줌 |
| "연애운이 좋은 해는 언제야?" | 연애 시기를 해마다 살펴봄 |
| "우리 잘 맞아?" | 두 사람의 명반을 각각 세워 비교. 두 사람의 출생 시각 필요 |
| "어젯밤 홍수 꿈을 꿨어. 解夢" | 매화역수 괘로 꿈을 풀이 |
| "짧은 자기 성찰 풀이를 해 줘." | 양자택일 질문 몇 개를 한 뒤 답을 풀이 |
| "페이지로 보여 줘." | 구궁반, 풀이 카드, 방위 표를 그림 |

- **카드, 표, 또는 텍스트.** 에이전트가 페이지를 보여 줄 수 있으면(artifact, canvas, 브라우저) `scripts/render.py`가 구궁반, 풀이 카드, 방위 순위 표를 그립니다. 채팅에서는 Markdown 표, 그 밖에서는 짧은 목록입니다.
- **어떤 언어로든.** 템플릿은 중국어와 영어입니다. 에이전트는 내 언어로 쓰고, 기문과 사주 용어는 한자로 두고 짧게 설명합니다.

### 대화형 space

에이전트가 앱이나 space를 만들 수 있으면 설치할 때 만들자고 제안하며, 내가 동의할 때만 만듭니다.

- **네 개의 탭:** 命盤(명반), 方位(방위), 解讀(풀이), 問事(질문). 표시는 내 언어로 바뀝니다.
- **안에서 질문:** 질문은 等候解讀中(풀이 대기 중)으로 표시됩니다. 에이전트가 약 15분마다 확인해 같은 자리에 답을 올리므로 즉시 답하지는 않습니다.
- **space는 하나, 풀이는 진짜:** 다시 설치하면 기존 space를 업데이트하고, 처음부터 진짜 풀이 하나가 들어 있으며 데모 데이터는 쓰지 않습니다.

앱을 지원하지 않으면 에이전트가 대신 시각화 페이지를 보여 줍니다.

### 풀이가 만들어지는 과정

```mermaid
flowchart LR
  A["내가 묻는다"] --> B["reading.py<br>명반 계산"]
  B --> C["에이전트가<br>references/ 템플릿 선택"]
  C --> D["내 언어로 풀이"]
```

스크립트를 직접 실행하면 에이전트가 보는 것을 볼 수 있습니다:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

사주(八字), 구궁, 방위별 점수와 격국(格局) 메모, 매화역수 괘, 그리고 `--gender`를 주면 대운까지 JSON으로 출력합니다. `--at`을 빼면 지금 시각을 씁니다.

<a id="privacy"></a>
## 개인정보와 솔직한 한계

### 내 컴퓨터에 남는 것
- **명반:** 스크립트는 오프라인으로 작동하며 계정도 서버도 없습니다.
- **시각화 페이지:** 하나로 완결된 파일로, 스크립트를 실행하지 않고 웹에서 아무것도 불러오지 못하게 막혀 있습니다.

### 솔직한 한계
- **모델 제공업체는 내 채팅을 봅니다.** 명반과 출생 정보도 포함됩니다.
- **space는 내 질문을 저장합니다.** 질문과 함께 준 출생 정보도 에이전트의 앱에 저장됩니다. 비밀번호 같은 비밀은 입력하지 마세요.
- **진태양시 보정은 없습니다.** 시각은 현지 시계 시각으로 계산합니다.
- **점수는 대략적인 순위입니다.** 六儀擊刑 같은 심한 흉격은 점수와 관계없이 주의 사항에 들어갑니다.
- **성찰과 재미를 위한 것이며,** 의료·법률·재무 조언이 아닙니다.

## 라이선스

[MIT-0](../LICENSE): 마음대로 쓰세요. 출처 표기도 필요 없습니다.

---

<p align="center">제공: <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>카드 그림과 상단 배경은 <a href="https://gemini.google.com/">Gemini</a>로 생성했고, 상단 애니메이션은 <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a>로 만들었습니다.</sub></p>
