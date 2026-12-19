<p align="center"><img src="logo.png" alt="ParallelU" width="120"></p>

<h1 align="center">奇門算命師</h1>

<p align="center"><sub>Chinese Fortune Teller</sub></p>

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

<p align="center"><b>不用算命 App。問你的 agent，就能得到根據真實命盤的解讀。</b></p>

<p align="center">奇門遁甲與八字的 agent skill：今日運程、決策、終身盤、合盤和解夢。命盤在你的電腦上計算，由你的 agent 用你的語言撰寫解讀。</p>

<p align="center">
  <a href="#quick-start">快速開始</a> ·
  <a href="../SKILL.md">Skill 本身</a> ·
  <a href="#muse">在 Muse 使用</a> ·
  <a href="#just-talk">可以問甚麼</a> ·
  <a href="#privacy">私隱</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center"><a href="hero.mp4"><img src="hero.webp" width="720" alt="詢問今天運程：九宮盤逐格填上，最強的方位亮起"></a></p>

<p align="center"><sub>圖中命盤是腳本在 2026 年 12 月 16 日 09:00 的輸出，回覆為節錄示例。</sub></p>

## 為甚麼選奇門算命師？

叫聊天機械人看奇門盤，它手上根本沒有盤，只能用猜測填補。這個 skill 先給你的 agent 一個真實的盤：小小的 Python 腳本把盤算出來，agent 再用經過測試的提示範本解讀。

- **不用 App，不用帳戶。** 適用於 Claude、Claude Code、Codex、Cursor 及任何支援 skill 的 agent。
- **計算而來，不是猜的。** agent 只能使用腳本輸出的天干、九星、八門和八神，嚴重的凶格比高分更重要。
- **留在你的電腦上。** 腳本不會連網，不需要伺服器或 API 金鑰。

<a id="quick-start"></a>
## 快速開始

| 方式 | 適合 | 如何開始 |
|---|---|---|
| **Skills 指令** | Claude Code、Codex、Cursor 及其他支援 skill 的 agent | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude Code 外掛** | 用 `/plugin` 管理 | `/plugin marketplace add ketherchau/chinese-fortune-teller`，然後 `/plugin install chinese-fortune-teller@parallelu` |
| **Skills 資料夾** | 任何讀取 skills 資料夾的 agent | `git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller`（Codex：`~/.codex/skills/`） |
| **Muse** | Meta 的個人 agent，附互動 space | 貼上一句訊息——[步驟見下](#muse) |
| **沒有 agent** | 無需安裝（需要登入） | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

> **只需一個程式庫：** Python 3.10 或以上，再加上 `pip install sxtwl==2.0.7`。部分系統（包括 Apple Silicon Mac）需要現場編譯，因此要有 C++ 編譯器（Mac：`xcode-select --install`）。安裝任何東西前，agent 都會先問你。

<a id="get-started"></a>
## 一步一步開始

每一步都可以照樣對你的 agent 說。

1. **安裝 skill：** `npx skills add ketherchau/chinese-fortune-teller`
2. **加入程式庫：** 「安裝算命 skill 需要的東西。」
3. **測試：** 「執行算命 skill 的自我測試。」 (`python3 scripts/test_reading.py`，在 skill 資料夾內)
4. **建立 space：** 「建立互動的奇門算命師 space。」只適用於能建立應用程式或 space 的 agent。
5. **問今天：** 「今天運程如何？」
6. **深入一點：** 「看看我的終身盤：1990 年 5 月 15 日 14:30 出生，女。」

或者一次貼上這段：

```text
安裝 chinese-fortune-teller skill（https://github.com/ketherchau/chinese-fortune-teller），確認它能運作，可以的話建立它的互動 space，然後給我今天的解讀。安裝任何東西前先問我。
```

- 知道準確出生時間就提供。不知道就直說：解讀的可靠度會大減，agent 也不應該替你猜一個時間。
- 出生時間以出生地的當地時鐘時間為準。

<a id="muse"></a>
## 在 Muse 使用

[Muse](https://muse.ai) 是 Meta 的個人 AI agent。它有自己的電腦，可以從 GitHub 連結安裝 skill，也可以為這個 skill 建立一個互動 **space**——即 Muse 內的小型 app。無需人手安裝任何東西：貼上一句訊息，Muse 會處理其餘步驟，建立永久介面前會先問你。

### 1. 在 Muse 安裝 skill

開啟 Muse（app 或 muse.ai），傳送：

```text
Review and install this skill, and create its interactive space: https://github.com/ketherchau/chinese-fortune-teller
```

這一句就是整個安裝。Muse 會：

1. **先審查 repo**，告訴你它發現甚麼——skill 做甚麼、運行甚麼、有甚麼要注意——然後才安裝。
2. **安裝為 custom skill** 在它自己的電腦上，包括所需的一個 library（`sxtwl`，在 skill 自己的 Python 環境），並運行自我測試（`scripts/test_reading.py`）證明排盤引擎正常。
3. **建立 space 前先問你。** Space 是你 Muse 內的永久介面，只會在你同意後建立。想先在對話中使用也可以，之後隨時再要求建立。

想逐步來？以下可以分開傳送：

```text
Review this skill first: https://github.com/ketherchau/chinese-fortune-teller
Install it.
Create the interactive 奇門算命師 space for it.
```

### 2. 開始使用

安裝後直接跟 Muse 說話即可——不用指令，不用設定：

- 「今日運程如何？」
- 「應唔應該接受呢個 offer？」——決策占，以你發問一刻起盤
- 「幫我排終身盤」——Muse 會問出生日期、時間和性別；知道確實時間就給確實時間，不知道就明說
- 「我哋夾唔夾？」——合盤，需要雙方出生時間
- 「我尋晚發夢夢見水浸，幫我解夢」

Muse 會以你的本地時間起盤，用你的語言寫解讀，適當時以視覺頁面顯示九宮盤。出生資料只用於你要求的那次解讀；不想它記住就告訴它。

### 3. Muse 內的奇門算命師 space

Space 是 fullstack Muse app，有四個分頁：

- **命盤**——你選的兩小時時辰的九宮盤；點任何一宮看門、星、神、分數和格局註記。時辰每日向前滾動，選擇器永遠顯示今日。
- **方位**——該時辰八個方位的排名，警告格局（如入墓、六儀擊刑）會蓋過分數：高分但有嚴重格局的宮只會顯示為慎用，永遠不會是最佳方位。
- **解讀**——你最近一次解讀，以卡片顯示。
- **問事**——在 space 內發問，不用回到對話。你會即時看到盤面預覽；完整文字答案會在 Muse 下次檢查時（約每 15 分鐘）出現在同一位置，Muse 亦會在對話中通知你。

值得知道：

- **只有一個 space，持續更新。** 重新安裝或更新 skill 會更新你已有的 space，Muse 不會建立重複的。Skill 有更新時隨時說「更新奇門 space」。
- **問題會儲存在 space 內**，讓 Muse 讀取和回答，包括你隨問題提供的出生資料。不要放入密碼或秘密。
- **答案不是即時的。** 預覽即時，完整解讀要等 Muse 下次檢查。想即刻有答案就在對話中問。
- **移除：** 叫 Muse 刪除 space 即可，skill 仍在，對話解讀照常。

### Muse 疑難排解

- **Muse 說找不到 skill：** 再貼一次 GitHub 連結並說「install this skill」——安裝是從連結，不是從 app store。
- **Space 看似過期：** 命盤時辰每日更新；如有一日未更新，space 會顯示過期警告和更新按鈕，或直接叫 Muse 刷新。
- **解讀用了錯誤時間：** 告訴 Muse 你的時區；起盤應永遠用你的本地時間，不是伺服器時間。

<a id="just-talk"></a>
## 直接跟你的 agent 說

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="群山日出與羅盤" width="100%"><br><b>今天</b><br><sub>「今天運程如何？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="兩盞燈籠照亮的岔路" width="100%"><br><b>決策</b><br><sub>「這星期該接受這份 offer 嗎？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="兩條互相環繞的錦鯉" width="100%"><br><b>合盤</b><br><sub>「我們合得來嗎？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="浪上的一彎新月" width="100%"><br><b>解夢</b><br><sub>「我夢見水浸。解夢」</sub></td>
  </tr>
</table>

| 你說 | 你的 agent 會 |
|---|---|
| 「今天運程如何？」 | 起當下時辰的盤，排列方位並寫出你的運程 |
| 「這星期該接受這份 offer 嗎？」 | 起你發問那一刻的盤，針對你的問題解讀 |
| 「看看我的終身盤：1990 年 5 月 15 日 14:30 出生，女。」 | 解讀你的四柱、終身盤和大運 |
| 「甚麼樣的伴侶適合我？」 | 根據你的命盤描述理想伴侶 |
| 「哪幾年的感情運比較好？」 | 逐年看你的姻緣時機 |
| 「我們合得來嗎？」 | 為兩人各起一盤並比較；需要雙方的出生時間 |
| 「我昨晚夢見水浸。解夢」 | 以梅花易數卦象解夢 |
| 「給我一個簡短的自我反思解讀。」 | 問你幾條二選一的問題，再解讀你的答案 |
| 「用頁面顯示。」 | 畫出九宮盤、解讀卡片和方位表 |

- **卡片、表格或純文字。** 如果 agent 能顯示頁面（artifact、canvas、瀏覽器），`scripts/render.py` 會畫出九宮盤、解讀卡片和方位排名表。在對話中則用 Markdown 表格，其他地方用簡短清單。
- **任何語言。** 範本有中文和英文；agent 會用你的語言撰寫，奇門和八字術語保留中文並附簡短解釋。

### 互動 space

如果你的 agent 能建立應用程式或 space，它會在安裝時提議建立一個，只在你同意後才建立。

- **四個分頁：** 命盤、方位、解讀和問事。
- **在裡面發問：** 問題會顯示為「等候解讀中」。agent 大約每 15 分鐘檢查一次，答案會出現在同一位置，所以不是即時回覆。
- **一個 space，真實解讀：** 重新安裝會更新現有的 space，而且一開始就有一則真實解讀，絕不放示範資料。

不支援應用程式時，agent 會改為顯示視覺化頁面。

### 解讀是怎樣產生的

```mermaid
flowchart LR
  A["你發問"] --> B["reading.py<br>計算命盤"]
  B --> C["agent 從<br>references/ 選範本"]
  C --> D["用你的語言解讀"]
```

自己執行腳本，看看 agent 看到甚麼：

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

它會輸出 JSON，包括四柱（八字）、九宮、每個方位的評分與格局註記、梅花易數卦象，加上 `--gender` 時還有大運。省略 `--at` 即用當下時間。

<a id="privacy"></a>
## 私隱與坦白的限制

### 留在你電腦上的
- **命盤：** 腳本離線運作，沒有帳戶，沒有伺服器。
- **視覺化頁面：** 單一自足檔案，不執行任何腳本，也被禁止從網上載入任何東西。

### 坦白的限制
- **你的模型供應商看得到你的對話，** 包括命盤和任何出生資料。
- **space 會保存你的問題，** 以及你隨問題提供的出生資料，存放在 agent 的應用程式中。不要輸入密碼或其他機密。
- **沒有真太陽時校正。** 時間以當地時鐘時間計算。
- **評分只是粗略排名。** 像六儀擊刑這類極凶格局，無論分數多高都會列入注意事項。
- **僅供反思和娛樂，** 並非醫療、法律或財務意見。

## 授權

[MIT-0](../LICENSE)：隨你使用，不必註明出處。

---

<p align="center">來自 <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>卡片插圖及頁首背景以 <a href="https://gemini.google.com/">Gemini</a> 生成；頁首動畫以 <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a> 製作。</sub></p>
