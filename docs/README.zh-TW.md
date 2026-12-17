<p align="center">
  <img src="logo.png" alt="ParallelU" width="120">
</p>

<h1 align="center">奇門算命師</h1>

<p align="center">
  <a href="../README.md">English</a> ·
  <b>繁體中文</b> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center"><b>以奇門遁甲與八字，為你的 AI 代理提供每日及人生解讀。</b></p>

<p align="center">命盤在你的電腦上計算，解讀由你的代理撰寫。</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/%E5%AE%89%E8%A3%9D%E6%8A%80%E8%83%BD-12172A?style=for-the-badge" height="40" alt="安裝技能"></a>&nbsp;
  <a href="https://parallelu.vitapia.app"><img src="https://img.shields.io/badge/%E7%B6%B2%E9%A0%81%E7%89%88_ParallelU-2E7D66?style=for-the-badge" height="40" alt="網頁版 ParallelU"></a>
</p>

<p align="center">
  <a href="#quick-start">快速開始</a> ·
  <a href="#what-you-can-ask">可以問甚麼</a> ·
  <a href="#how-it-works">運作方式</a> ·
  <a href="#privacy-and-limits">私隱</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center">
  <a href="hero.mp4"><img src="hero.webp" width="100%" alt="詢問今天運程：九宮盤逐格填滿，最旺的方位亮起"></a>
</p>

<p align="center"><sub>圖中命盤是程式在 2026 年 12 月 16 日 09:00 的實際輸出；回覆是節錄示例。</sub></p>

向你的代理詢問今天、一個抉擇、你的終身盤或一個夢。一個小型 Python 程式排出奇門盤，代理再按 [`references/`](../references) 的範本解讀。無需帳戶、伺服器或額外 API 金鑰。

## 使用方式

| | 適合 | 開始 |
|---|---|---|
| **你的編程代理** | 支援技能的 Claude Code、Codex、Cursor 等代理 | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude Code 外掛** | 以 `/plugin` 管理 | [外掛指令](#quick-start) |
| **視覺化頁面** | 在 artifact、canvas 或瀏覽器中顯示九宮盤、卡片與表格 | `python3 scripts/render.py --out chart.html` |
| **單獨使用程式** | 以 JSON 取得命盤 | `python3 scripts/reading.py` |
| **網頁版 ParallelU** | 無需安裝（需要登入） | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

<a id="what-you-can-ask"></a>

## 可以問甚麼

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="山上日出與指南針" width="100%"><br><b>今日運程</b><br><sub>「今天運程如何？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="兩盞燈籠照亮的分岔路" width="100%"><br><b>抉擇</b><br><sub>「這星期應否接受聘請？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="兩條互相環游的錦鯉" width="100%"><br><b>合盤</b><br><sub>「我們合適嗎？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="海浪上的彎月" width="100%"><br><b>解夢</b><br><sub>「我昨晚夢見水浸，解夢」</sub></td>
  </tr>
</table>

| 解讀 | 可以這樣問 | 需要提供 |
|---|---|---|
| 今天或未來兩小時 | 「今天運程如何？」 | 無 |
| 抉擇 | 「這星期應否接受聘請？」 | 你的問題 |
| 終身盤 | 「看看我的終身盤：1990年5月15日14:30出生，女。」 | 出生日期、時間、性別 |
| 理想伴侶 | 「甚麼類型的伴侶適合我？」 | 你的出生資料 |
| 流年桃花 | 「哪幾年感情運好？」 | 你的出生資料 |
| 合盤 | 「我們合適嗎？」 | 雙方出生時間 |
| 解夢 | 「我昨晚夢見水浸。解夢」 | 夢境內容 |
| 自我反思問答 | 「給我一個簡短的自我反思解讀。」 | 你的回答 |

解讀使用你的語言。提示範本為中文和英文；其他語言由代理按英文範本以你的語言撰寫。

<a id="quick-start"></a>

## 快速開始

**1. 安裝技能。** 使用 [skills](https://skills.sh) 命令列：

```bash
npx skills add ketherchau/chinese-fortune-teller
```

或安裝為 Claude Code 外掛：

```text
/plugin marketplace add ketherchau/chinese-fortune-teller
/plugin install chinese-fortune-teller@parallelu
```

或複製到代理的技能資料夾（Codex 請改用 `~/.codex/skills/`）：

```bash
git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller
```

**2. 安裝唯一的函式庫。** 需要 Python 3.10 或以上。

```bash
pip install sxtwl==2.0.7
```

`sxtwl` 在部分系統（包括 Apple Silicon Mac）沒有預先編譯的套件，pip 會即場編譯，因此需要 C++ 編譯器（Mac：`xcode-select --install`）。

**3. 發問。** 例如：_今天運程如何？_

如果你的 agent 支援建立應用程式或 space，它會在安裝時提議建立互動式的「奇門算命師」space：命盤、方位和解讀分頁顯示，另有「問事」收件匣，在 space 內提問，答案也會在那裡出現。想直接要求的話，可以說：_檢視並安裝這個 skill，並建立它的互動 space。_

在技能資料夾執行以下指令檢查安裝：

```bash
python3 scripts/test_reading.py
```

<a id="how-it-works"></a>

## 運作方式

```mermaid
flowchart LR
  A["你發問"] --> B["reading.py<br>排出命盤"]
  B --> C["代理選取<br>references/ 範本"]
  C --> D["以你的語言解讀"]
```

自行執行程式，查看代理讀到的內容：

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang zh
```

輸出 JSON，包含四柱八字、九宮盤、各方位評分及格局註記、梅花易數卦象；加上 `--gender` 時另附大運。省略 `--at` 即為當前時刻。

## 特點

- **計算而非猜測。** 代理被要求只使用程式輸出中出現的符號。
- **重視警示。** 評分高的方位若帶有極凶格局（如六儀擊刑），會列入注意事項，而非推薦。
- **在你的電腦上計算。** 程式不發出任何網絡請求。
- **自由使用。** MIT-0，無需署名。

<a id="privacy-and-limits"></a>

## 私隱與限制

- 你的代理背後的模型供應商仍會看到你輸入的內容和命盤，如同任何對話。
- 時間以出生地的鐘錶時間計算，沒有真太陽時校正。
- 方位評分只是粗略排序。
- 解讀僅供反思和娛樂，並非醫療、法律或財務意見。

## 授權

[MIT-0](../LICENSE)：隨意使用。

---

<p align="center">來自 <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>卡片插圖及頁首背景由 Google Gemini 生成；頁首動畫以 HyperFrames 製作。</sub></p>
