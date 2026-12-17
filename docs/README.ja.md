<p align="center">
  <img src="logo.png" alt="ParallelU" width="120">
</p>

<h1 align="center">中国占術リーダー</h1>

<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <b>日本語</b> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center"><b>奇門遁甲と四柱推命で、毎日と人生の鑑定をあなたの AI エージェントに。</b></p>

<p align="center">命盤はあなたのパソコンで計算し、鑑定文はエージェントが書きます。</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/%E3%82%B9%E3%82%AD%E3%83%AB%E3%82%92%E5%B0%8E%E5%85%A5-12172A?style=for-the-badge" height="40" alt="スキルを導入"></a>&nbsp;
  <a href="https://parallelu.vitapia.app"><img src="https://img.shields.io/badge/ParallelU_%E3%82%92_Web_%E3%81%A7%E9%96%8B%E3%81%8F-2E7D66?style=for-the-badge" height="40" alt="ParallelU を Web で開く"></a>
</p>

<p align="center">
  <a href="#quick-start">クイックスタート</a> ·
  <a href="#what-you-can-ask">聞けること</a> ·
  <a href="#how-it-works">仕組み</a> ·
  <a href="#privacy-and-limits">プライバシー</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center">
  <a href="hero.mp4"><img src="hero.webp" width="100%" alt="今日の運勢を尋ねると、九宮盤が埋まり、最も良い方位が光る"></a>
</p>

<p align="center"><sub>図の命盤は 2026 年 12 月 16 日 09:00 のスクリプトの実際の出力です。返答は短くした例です。</sub></p>

今日のこと、決断、生涯の命盤、夢についてエージェントに尋ねてください。小さな Python スクリプトが奇門盤を作り、エージェントが [`references/`](../references) のテンプレートを使って読み解きます。アカウントもサーバーも追加の API キーも不要です。

## 使い方

| | 向いている人 | 始め方 |
|---|---|---|
| **コーディングエージェント** | スキル対応の Claude Code、Codex、Cursor など | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude Code プラグイン** | `/plugin` で管理したい | [プラグインのコマンド](#quick-start) |
| **ビジュアルページ** | artifact、canvas、ブラウザに九宮盤・カード・表を表示 | `python3 scripts/render.py --out chart.html` |
| **スクリプト単体** | 命盤を JSON で取得 | `python3 scripts/reading.py` |
| **Web 版 ParallelU** | インストール不要（サインインが必要） | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

<a id="what-you-can-ask"></a>

## 聞けること

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="山の日の出と羅針盤" width="100%"><br><b>今日の運勢</b><br><sub>「今日はどんな一日？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="二つの提灯が照らす分かれ道" width="100%"><br><b>決断</b><br><sub>「今週、この内定を受けるべき？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="寄り添って泳ぐ二匹の鯉" width="100%"><br><b>相性</b><br><sub>「私たちの相性は？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="波の上の三日月" width="100%"><br><b>夢占い</b><br><sub>「昨夜、洪水の夢を見た」</sub></td>
  </tr>
</table>

| 鑑定 | 聞き方の例 | 必要な情報 |
|---|---|---|
| 今日・この先 2 時間 | 「今日はどんな一日？」 | なし |
| 決断 | 「今週、この内定を受けるべき？」 | 質問の内容 |
| 生涯の命盤（終身盤） | 「1990年5月15日14:30生まれ、女性。生涯の命盤を読んで。」 | 生年月日、時刻、性別 |
| 理想の相手 | 「どんな相手が合う？」 | 出生情報 |
| 年ごとの恋愛運 | 「恋愛運が良いのは何年？」 | 出生情報 |
| 相性 | 「私たちの相性は？」 | 二人の出生日時 |
| 夢占い | 「昨夜、洪水の夢を見た。」 | 夢の内容 |
| 自己内省クイズ | 「短い内省の鑑定をして。」 | あなたの回答 |

鑑定はあなたの言語で返ります。テンプレートは中国語と英語で、その他の言語ではエージェントが英語版をもとに書きます。

<a id="quick-start"></a>

## クイックスタート

**1. スキルを導入。** [skills](https://skills.sh) コマンドを使う場合：

```bash
npx skills add ketherchau/chinese-fortune-teller
```

Claude Code プラグインとして：

```text
/plugin marketplace add ketherchau/chinese-fortune-teller
/plugin install chinese-fortune-teller@parallelu
```

または、エージェントのスキルフォルダにクローン（Codex は `~/.codex/skills/`）：

```bash
git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller
```

**2. ライブラリを 1 つ追加。** Python 3.10 以上が必要です。

```bash
pip install sxtwl==2.0.7
```

`sxtwl` は Apple Silicon Mac など一部の環境にビルド済みパッケージがなく、pip がコンパイルします。C++ コンパイラが必要です（Mac：`xcode-select --install`）。

**3. 尋ねる。** 例：_今日はどんな一日？_

お使いのエージェントがアプリや space を作成できる場合は、インストール時に対話型の「奇門算命師」space の作成を提案します。命盤・方位・鑑定をタブで表示し、「問事」受信箱では space 内で質問すると答えも同じ場所に届きます。直接頼むには、次のように伝えてください：_この skill を確認してインストールし、対話型の space を作ってください。_

導入の確認は、スキルフォルダで次を実行します：

```bash
python3 scripts/test_reading.py
```

<a id="how-it-works"></a>

## 仕組み

```mermaid
flowchart LR
  A["質問する"] --> B["reading.py が<br>命盤を計算"]
  B --> C["エージェントが<br>references/ のテンプレートを選ぶ"]
  C --> D["あなたの言語で鑑定"]
```

スクリプトを直接実行すると、エージェントが読む内容を確認できます：

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

四柱（八字）、九宮盤、方位ごとのスコアと格局の注記、梅花易数の卦を JSON で出力します。`--gender` を指定すると大運も含まれます。`--at` を省くと現在時刻です。

## 特長

- **推測ではなく計算。** エージェントには、スクリプトの出力にある記号だけを使うよう指示しています。
- **警告を重視。** スコアが高くても、六儀撃刑のような非常に凶の格局がある方位は、おすすめではなく注意点として扱います。
- **計算は手元で。** スクリプトは通信を一切行いません。
- **自由に再利用。** MIT-0、クレジット表記は不要です。

<a id="privacy-and-limits"></a>

## プライバシーと制限

- 通常の会話と同じく、入力内容と命盤はエージェントのモデル提供者に送られます。
- 時刻は出生地の時計の時刻です。真太陽時の補正はありません。
- 方位のスコアは大まかな順位付けです。
- 鑑定は内省と娯楽のためのもので、医療・法律・金融の助言ではありません。

## ライセンス

[MIT-0](../LICENSE)：自由にお使いください。

---

<p align="center">提供： <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>カードの絵とヘッダー背景は Google Gemini で生成し、ヘッダーは HyperFrames でアニメーション化しました。</sub></p>
