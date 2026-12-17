<p align="center">
  <img src="logo.png" alt="ParallelU" width="120">
</p>

<h1 align="center">중국식 운세 리더</h1>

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

<p align="center"><b>기문둔갑과 사주로, AI 에이전트에게 오늘과 인생의 풀이를 맡기세요.</b></p>

<p align="center">명반은 내 컴퓨터에서 계산하고, 풀이는 에이전트가 씁니다.</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/%EC%8A%A4%ED%82%AC_%EC%84%A4%EC%B9%98-12172A?style=for-the-badge" height="40" alt="스킬 설치"></a>&nbsp;
  <a href="https://parallelu.vitapia.app"><img src="https://img.shields.io/badge/%EC%9B%B9%EC%97%90%EC%84%9C_ParallelU_%EC%97%B4%EA%B8%B0-2E7D66?style=for-the-badge" height="40" alt="웹에서 ParallelU 열기"></a>
</p>

<p align="center">
  <a href="#quick-start">빠른 시작</a> ·
  <a href="#what-you-can-ask">물어볼 수 있는 것</a> ·
  <a href="#how-it-works">작동 방식</a> ·
  <a href="#privacy-and-limits">개인정보</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center">
  <a href="hero.mp4"><img src="hero.webp" width="100%" alt="오늘 운세를 묻자 구궁 명반이 채워지고 가장 좋은 방위가 빛나는 모습"></a>
</p>

<p align="center"><sub>그림의 명반은 2026년 12월 16일 09:00 기준 스크립트의 실제 출력이며, 답변은 줄인 예시입니다.</sub></p>

오늘, 고민 중인 결정, 평생 명반, 꿈에 대해 에이전트에게 물어보세요. 작은 Python 스크립트가 기문 명반을 만들고, 에이전트가 [`references/`](../references)의 템플릿으로 풀이합니다. 계정, 서버, 추가 API 키가 필요 없습니다.

## 사용 방법

| | 이런 분께 | 시작하기 |
|---|---|---|
| **코딩 에이전트** | 스킬을 지원하는 Claude Code, Codex, Cursor 등 | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude Code 플러그인** | `/plugin`으로 관리 | [플러그인 명령어](#quick-start) |
| **시각화 페이지** | artifact, canvas, 브라우저에 구궁반·카드·표 표시 | `python3 scripts/render.py --out chart.html` |
| **스크립트만 사용** | 명반을 JSON으로 받기 | `python3 scripts/reading.py` |
| **웹 버전 ParallelU** | 설치 불필요(로그인 필요) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

<a id="what-you-can-ask"></a>

## 물어볼 수 있는 것

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="산 위의 일출과 나침반" width="100%"><br><b>오늘의 운세</b><br><sub>"오늘 하루 어때?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="두 등불이 비추는 갈림길" width="100%"><br><b>결정</b><br><sub>"이번 주에 제안을 수락할까?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="서로를 맴도는 두 마리 잉어" width="100%"><br><b>궁합</b><br><sub>"우리 잘 맞을까?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="파도 위의 초승달" width="100%"><br><b>꿈 해몽</b><br><sub>"홍수 꿈을 꿨어"</sub></td>
  </tr>
</table>

| 풀이 | 이렇게 물어보세요 | 필요한 정보 |
|---|---|---|
| 오늘 또는 앞으로 두 시간 | "오늘 하루 어때?" | 없음 |
| 결정 | "이번 주에 제안을 수락할까?" | 질문 내용 |
| 평생 명반(終身盤) | "1990년 5월 15일 14:30 출생, 여성. 평생 명반을 봐 줘." | 생년월일, 시간, 성별 |
| 이상형 | "어떤 상대가 나와 맞을까?" | 출생 정보 |
| 연도별 연애운 | "연애운이 좋은 해는 언제야?" | 출생 정보 |
| 궁합 | "우리 잘 맞을까?" | 두 사람의 출생 시각 |
| 꿈 해몽 | "어젯밤 홍수 꿈을 꿨어." | 꿈 내용 |
| 자기 성찰 퀴즈 | "짧은 성찰 풀이를 해 줘." | 나의 답변 |

풀이는 사용하는 언어로 나옵니다. 템플릿은 중국어와 영어이며, 다른 언어는 에이전트가 영어 템플릿을 바탕으로 작성합니다.

<a id="quick-start"></a>

## 빠른 시작

**1. 스킬 설치.** [skills](https://skills.sh) 명령줄을 사용합니다:

```bash
npx skills add ketherchau/chinese-fortune-teller
```

Claude Code 플러그인으로 설치:

```text
/plugin marketplace add ketherchau/chinese-fortune-teller
/plugin install chinese-fortune-teller@parallelu
```

또는 에이전트의 스킬 폴더에 클론(Codex는 `~/.codex/skills/`):

```bash
git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller
```

**2. 라이브러리 하나 추가.** Python 3.10 이상이 필요합니다.

```bash
pip install sxtwl==2.0.7
```

`sxtwl`은 Apple Silicon Mac을 비롯한 일부 시스템용 빌드 패키지가 없어 pip이 직접 컴파일하므로 C++ 컴파일러가 필요합니다(Mac: `xcode-select --install`).

**3. 물어보기.** 예: _오늘 하루 어때?_

에이전트가 앱이나 space를 만들 수 있다면, 설치할 때 대화형 ‘奇門算命師’ space를 만들지 제안합니다. 명반·방위·풀이를 탭으로 보여 주고, ‘問事’ 질문함에서는 space 안에서 질문하면 답도 그곳에 표시됩니다. 바로 요청하려면 이렇게 말하세요: _이 skill을 검토하고 설치한 뒤 대화형 space를 만들어 줘._

설치 확인은 스킬 폴더에서 실행합니다:

```bash
python3 scripts/test_reading.py
```

<a id="how-it-works"></a>

## 작동 방식

```mermaid
flowchart LR
  A["질문하기"] --> B["reading.py가<br>명반 계산"]
  B --> C["에이전트가<br>references/ 템플릿 선택"]
  C --> D["내 언어로 풀이"]
```

스크립트를 직접 실행하면 에이전트가 읽는 내용을 볼 수 있습니다:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

사주팔자, 구궁 명반, 방위별 점수와 격국 주석, 매화역수 괘를 JSON으로 출력합니다. `--gender`를 주면 대운도 포함됩니다. `--at`을 생략하면 현재 시각입니다.

## 특징

- **추측이 아닌 계산.** 에이전트는 스크립트 출력에 있는 기호만 사용하도록 지시받습니다.
- **경고를 우선.** 점수가 높아도 육의격형처럼 매우 흉한 격국이 있는 방위는 추천이 아니라 주의 사항으로 안내합니다.
- **내 컴퓨터에서 계산.** 스크립트는 네트워크 요청을 하지 않습니다.
- **자유롭게 사용.** MIT-0, 출처 표시가 필요 없습니다.

<a id="privacy-and-limits"></a>

## 개인정보와 한계

- 일반 대화와 마찬가지로 입력 내용과 명반은 에이전트의 모델 제공업체에 전달됩니다.
- 시간은 출생지의 시계 시각이며, 진태양시 보정은 하지 않습니다.
- 방위 점수는 대략적인 순위입니다.
- 풀이는 성찰과 재미를 위한 것이며 의료, 법률, 금융 조언이 아닙니다.

## 라이선스

[MIT-0](../LICENSE): 자유롭게 사용하세요.

---

<p align="center">제공: <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>카드 그림과 상단 배경은 Google Gemini로 생성했고, 상단 애니메이션은 HyperFrames로 만들었습니다.</sub></p>
