<p align="center"><img src="logo.png" alt="ParallelU" width="120"></p>

<h1 align="center">奇门算命师</h1>

<p align="center"><sub>Chinese Fortune Teller</sub></p>

<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <b>简体中文</b> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center"><b>不用算命 App。问你的 agent，就能得到基于真实命盘的解读。</b></p>

<p align="center">奇门遁甲与八字的 agent skill：今日运势、决策、终身盘、合盘和解梦。命盘在你的电脑上计算，由你的 agent 用你的语言撰写解读。</p>

<p align="center">
  <a href="#quick-start">快速开始</a> ·
  <a href="../SKILL.md">Skill 本身</a> ·
  <a href="#just-talk">可以问什么</a> ·
  <a href="#privacy">隐私</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center"><a href="hero.mp4"><img src="hero.webp" width="720" alt="询问今天运势：九宫盘逐格填上，最强的方位亮起"></a></p>

<p align="center"><sub>图中命盘是脚本在 2026 年 12 月 16 日 09:00 的输出，回复为节选示例。</sub></p>

## 为什么选奇门算命师？

让聊天机器人看奇门盘，它手上根本没有盘，只能靠猜测填补。这个 skill 先给你的 agent 一个真实的盘：一个小小的 Python 脚本把盘算出来，agent 再用经过测试的提示模板解读。

- **不用 App，不用账户。** 适用于 Claude、Claude Code、Codex、Cursor 及任何支持 skill 的 agent。
- **计算得来，不是猜的。** agent 只能使用脚本输出的天干、九星、八门和八神，严重的凶格比高分更重要。
- **留在你的电脑上。** 脚本不联网，不需要服务器或 API 密钥。

<a id="quick-start"></a>
## 快速开始

| 方式 | 适合 | 如何开始 |
|---|---|---|
| **Skills 命令** | Claude Code、Codex、Cursor 及其他支持 skill 的 agent | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude Code 插件** | 用 `/plugin` 管理 | `/plugin marketplace add ketherchau/chinese-fortune-teller`，然后 `/plugin install chinese-fortune-teller@parallelu` |
| **Skills 文件夹** | 任何读取 skills 文件夹的 agent | `git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller`（Codex：`~/.codex/skills/`） |
| **没有 agent** | 无需安装（需要登录） | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

> **只需一个库：** Python 3.10 或以上，再加上 `pip install sxtwl==2.0.7`。部分系统（包括 Apple Silicon Mac）需要现场编译，因此要有 C++ 编译器（Mac：`xcode-select --install`）。安装任何东西前，agent 都会先问你。

<a id="get-started"></a>
## 一步一步开始

每一步都可以照原样对你的 agent 说。

1. **安装 skill：** `npx skills add ketherchau/chinese-fortune-teller`
2. **添加库：** 「安装算命 skill 需要的东西。」
3. **测试：** 「运行算命 skill 的自检。」 (`python3 scripts/test_reading.py`，在 skill 文件夹内)
4. **创建 space：** 「创建交互式的奇门算命师 space。」仅适用于能创建应用或 space 的 agent。
5. **问今天：** 「今天运势如何？」
6. **深入一点：** 「看看我的终身盘：1990 年 5 月 15 日 14:30 出生，女。」

或者一次粘贴这段：

```text
安装 chinese-fortune-teller skill（https://github.com/ketherchau/chinese-fortune-teller），确认它能运行，可以的话创建它的交互 space，然后给我今天的解读。安装任何东西前先问我。
```

- 知道准确出生时间就提供。不知道就直说：解读的可靠度会大大降低，agent 也不应该替你猜一个时间。
- 出生时间以出生地的当地时钟时间为准。

<a id="just-talk"></a>
## 直接跟你的 agent 说

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="群山日出与罗盘" width="100%"><br><b>今天</b><br><sub>「今天运势如何？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="两盏灯笼照亮的岔路" width="100%"><br><b>决策</b><br><sub>「这周该接受这份工作邀请吗？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="两条相互环绕的锦鲤" width="100%"><br><b>合盘</b><br><sub>「我们合得来吗？」</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="浪上的一弯新月" width="100%"><br><b>解梦</b><br><sub>「我梦见发大水。解梦」</sub></td>
  </tr>
</table>

| 你说 | 你的 agent 会 |
|---|---|
| 「今天运势如何？」 | 起当下时辰的盘，排列方位并写出你的运势 |
| 「这周该接受这份工作邀请吗？」 | 起你提问那一刻的盘，针对你的问题解读 |
| 「看看我的终身盘：1990 年 5 月 15 日 14:30 出生，女。」 | 解读你的四柱、终身盘和大运 |
| 「什么样的伴侣适合我？」 | 根据你的命盘描述理想伴侣 |
| 「哪几年的感情运比较好？」 | 逐年看你的姻缘时机 |
| 「我们合得来吗？」 | 为两人各起一盘并比较；需要双方的出生时间 |
| 「我昨晚梦见发大水。解梦」 | 用梅花易数卦象解梦 |
| 「给我一个简短的自我反思解读。」 | 问你几道二选一的问题，再解读你的回答 |
| 「用页面显示。」 | 画出九宫盘、解读卡片和方位表 |

- **卡片、表格或纯文本。** 如果 agent 能显示页面（artifact、canvas、浏览器），`scripts/render.py` 会画出九宫盘、解读卡片和方位排名表。在对话中则用 Markdown 表格，其他地方用简短列表。
- **任何语言。** 模板有中文和英文；agent 会用你的语言撰写，奇门和八字术语保留中文并附简短解释。

### 交互 space

如果你的 agent 能创建应用或 space，它会在安装时提议创建一个，只在你同意后才创建。

- **四个标签页：** 命盘、方位、解读和问事。
- **在里面提问：** 问题会显示为「等候解读中」。agent 大约每 15 分钟检查一次，答案会出现在同一位置，所以不是即时回复。
- **一个 space，真实解读：** 重新安装会更新现有的 space，而且一开始就有一则真实解读，绝不放示例数据。

不支持应用时，agent 会改为显示可视化页面。

### 解读是怎样产生的

```mermaid
flowchart LR
  A["你提问"] --> B["reading.py<br>计算命盘"]
  B --> C["agent 从<br>references/ 选模板"]
  C --> D["用你的语言解读"]
```

自己运行脚本，看看 agent 看到什么：

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

它会输出 JSON，包括四柱（八字）、九宫、每个方位的评分与格局注记、梅花易数卦象，加上 `--gender` 时还有大运。省略 `--at` 即用当前时间。

<a id="privacy"></a>
## 隐私与坦诚的限制

### 留在你电脑上的
- **命盘：** 脚本离线运行，没有账户，没有服务器。
- **可视化页面：** 单个独立文件，不运行任何脚本，也被禁止从网上加载任何内容。

### 坦诚的限制
- **你的模型提供商能看到你的对话，** 包括命盘和任何出生信息。
- **space 会保存你的问题，** 以及你随问题提供的出生信息，存放在 agent 的应用中。不要输入密码或其他机密。
- **没有真太阳时校正。** 时间以当地时钟时间计算。
- **评分只是粗略排名。** 像六仪击刑这类极凶格局，无论分数多高都会列入注意事项。
- **仅供反思和娱乐，** 并非医疗、法律或财务建议。

## 许可

[MIT-0](../LICENSE)：随意使用，无需署名。

---

<p align="center">来自 <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>卡片插图和页首背景用 <a href="https://gemini.google.com/">Gemini</a> 生成；页首动画用 <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a> 制作。</sub></p>
