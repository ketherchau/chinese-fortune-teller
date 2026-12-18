<p align="center"><img src="logo.png" alt="ParallelU" width="120"></p>

<h1 align="center">中国占術リーダー</h1>

<p align="center"><sub>奇門算命師</sub></p>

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

<p align="center"><b>占いアプリは要りません。エージェントに尋ねれば、本物の命盤にもとづく鑑定が届きます。</b></p>

<p align="center">奇門遁甲と四柱推命（八字）のエージェント skill：今日の運勢、決断、生涯の命盤、相性、夢。命盤はあなたのパソコンで計算し、鑑定はエージェントがあなたの言語で書きます。</p>

<p align="center">
  <a href="#quick-start">クイックスタート</a> ·
  <a href="../SKILL.md">Skill 本体</a> ·
  <a href="#just-talk">聞けること</a> ·
  <a href="#privacy">プライバシー</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center"><a href="hero.mp4"><img src="hero.webp" width="720" alt="今日の運勢を尋ねると、九宮盤が埋まり、最も良い方位が光る"></a></p>

<p align="center"><sub>画面の命盤は 2026 年 12 月 16 日 09:00 のスクリプト出力です。返信は短くした例です。</sub></p>

## なぜ中国占術リーダー？

チャットボットに奇門遁甲の鑑定を頼んでも、手元に盤がないので推測で埋めるしかありません。この skill はまずエージェントに本物の盤を渡します。小さな Python スクリプトが盤を計算し、エージェントが検証済みのプロンプトテンプレートで読み解きます。

- **アプリもアカウントも不要。** Claude、Claude Code、Codex、Cursor など、skill に対応したエージェントで使えます。
- **推測ではなく計算。** エージェントはスクリプトが返した干・星・門・神だけを使い、重い凶格は高得点より優先されます。
- **あなたのパソコンの中で完結。** スクリプトはネットワークに接続しません。サーバーも API キーも不要です。

<a id="quick-start"></a>
## クイックスタート

| 方法 | 向いている人 | 始め方 |
|---|---|---|
| **Skills コマンド** | Claude Code、Codex、Cursor など skill 対応エージェント | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude Code プラグイン** | `/plugin` で管理したい | `/plugin marketplace add ketherchau/chinese-fortune-teller`、続けて `/plugin install chinese-fortune-teller@parallelu` |
| **Skills フォルダ** | skills フォルダを読むエージェント | `git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller`（Codex：`~/.codex/skills/`） |
| **エージェントなし** | インストール不要（サインインが必要） | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

> **ライブラリは一つだけ：** Python 3.10 以上と `pip install sxtwl==2.0.7`。Apple Silicon Mac など一部の環境ではコンパイルされるため、C++ コンパイラが必要です（Mac：`xcode-select --install`）。何かをインストールする前に、エージェントが確認します。

<a id="get-started"></a>
## ステップごとに始める

各ステップは、そのままエージェントに伝えられます。

1. **skill をインストール：** `npx skills add ketherchau/chinese-fortune-teller`
2. **ライブラリを追加：** 「占い skill に必要なものをインストールして。」
3. **テスト：** 「占い skill のセルフテストを実行して。」 (`python3 scripts/test_reading.py`、skill フォルダ内で)
4. **space を作る：** 「対話型の奇門算命師 space を作って。」アプリや space を作れるエージェントのみ。
5. **今日を尋ねる：** 「今日はどんな一日？」
6. **もっと深く：** 「私の生涯の命盤を見て：1990 年 5 月 15 日 14:30 生まれ、女性。」

または、これを一度貼り付けてください：

```text
chinese-fortune-teller skill（https://github.com/ketherchau/chinese-fortune-teller）をインストールして動作を確認し、できれば対話型の space を作ってから、今日の鑑定をください。何かをインストールする前に確認して。
```

- 正確な出生時刻がわかれば伝えてください。わからなければそう伝えましょう。鑑定の信頼性は大きく下がり、エージェントが時刻を推測してはいけません。
- 出生時刻は、生まれた土地の現地時刻です。

<a id="just-talk"></a>
## エージェントに話しかけるだけ

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="山の日の出とコンパス" width="100%"><br><b>今日</b><br><sub>「今日はどんな一日？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="二つの提灯が照らす分かれ道" width="100%"><br><b>決断</b><br><sub>「今週このオファーを受けるべき？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="互いに回る二匹の鯉" width="100%"><br><b>相性</b><br><sub>「私たちは相性がいい？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="波の上の三日月" width="100%"><br><b>夢</b><br><sub>「洪水の夢を見た。解夢」</sub></td>
  </tr>
</table>

| あなたが言うこと | エージェントがすること |
|---|---|
| 「今日はどんな一日？」 | 今の時辰の盤を出し、方位を順位づけして運勢を書く |
| 「今週このオファーを受けるべき？」 | 尋ねた瞬間の盤を出し、質問に沿って読む |
| 「私の生涯の命盤を見て：1990 年 5 月 15 日 14:30 生まれ、女性。」 | 四柱、生涯の命盤（終身盤）、大運を読む |
| 「どんなパートナーが合う？」 | 命盤から理想のパートナー像を描く |
| 「恋愛に良い年はいつ？」 | 恋愛のタイミングを年ごとに見る |
| 「私たちは相性がいい？」 | 二人の盤を出して比べる。両方の出生時刻が必要 |
| 「昨夜、洪水の夢を見た。解夢」 | 梅花易数の卦で夢を読む |
| 「短い自己内省の鑑定をして。」 | 二択の質問をいくつかして、答えを読む |
| 「ページで見せて。」 | 九宮盤、鑑定カード、方位表を描く |

- **カード、表、またはテキスト。** エージェントがページを表示できる場合（artifact、canvas、ブラウザ）、`scripts/render.py` が九宮盤、鑑定カード、方位ランキング表を描きます。チャットでは Markdown の表、それ以外では短いリストです。
- **どの言語でも。** テンプレートは中国語と英語。エージェントはあなたの言語で書き、奇門と四柱推命の用語は漢字のまま短い説明を添えます。

### 対話型の space

エージェントがアプリや space を作れる場合、インストール時に作成を提案し、あなたが了承したときだけ作ります。

- **四つのタブ：** 命盤、方位、解讀（鑑定）、問事（質問）。表示はあなたの言語になります。
- **中で質問：** 質問は「等候解讀中」（鑑定待ち）と表示されます。エージェントが約 15 分ごとに確認し、同じ場所に答えを置くので、即時ではありません。
- **space は一つ、鑑定は本物：** 再インストールすると既存の space を更新し、最初から本物の鑑定が一つ入ります。デモデータは使いません。

アプリに対応していない場合は、ビジュアルページを表示します。

### 鑑定ができるまで

```mermaid
flowchart LR
  A["あなたが尋ねる"] --> B["reading.py<br>命盤を計算"]
  B --> C["エージェントが<br>references/ のテンプレートを選ぶ"]
  C --> D["あなたの言語で鑑定"]
```

スクリプトを自分で実行すると、エージェントが見ているものがわかります：

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

四柱（八字）、九宮、方位ごとの点数と格局の注記、梅花易数の卦、`--gender` を付けると大運を含む JSON を出力します。`--at` を省くと現在の時刻になります。

<a id="privacy"></a>
## プライバシーと正直な限界

### パソコンの中に残るもの
- **命盤：** スクリプトはオフラインで動き、アカウントもサーバーもありません。
- **ビジュアルページ：** 一つで完結したファイルで、スクリプトを実行せず、ウェブから何も読み込めないようにしています。

### 正直な限界
- **モデル提供元はあなたのチャットを見られます。** 命盤や出生情報も含みます。
- **space は質問を保存します。** 質問と一緒に伝えた出生情報も、エージェントのアプリに保存されます。パスワードなどの秘密は入力しないでください。
- **真太陽時の補正はありません。** 時刻は現地の時計の時刻として扱います。
- **点数はおおまかな順位です。** 六儀擊刑のような重い凶格は、点数にかかわらず注意事項に入ります。
- **内省と娯楽のためのもので、** 医療・法律・金融の助言ではありません。

## ライセンス

[MIT-0](../LICENSE)：自由にお使いください。クレジット表記も不要です。

---

<p align="center">提供： <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>カードの絵とヘッダー背景は <a href="https://gemini.google.com/">Gemini</a> で生成し、ヘッダーは <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a> でアニメーション化しました。</sub></p>
