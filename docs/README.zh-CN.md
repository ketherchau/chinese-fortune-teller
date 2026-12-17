<p align="center">
  <img src="logo.png" alt="ParallelU" width="120">
</p>

<h1 align="center">奇门算命师</h1>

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

<p align="center"><b>用奇门遁甲与八字，为你的 AI 代理提供每日及人生解读。</b></p>

<p align="center">命盘在你的电脑上计算，解读由你的代理撰写。</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/%E5%AE%89%E8%A3%85%E6%8A%80%E8%83%BD-12172A?style=for-the-badge" height="40" alt="安装技能"></a>&nbsp;
  <a href="https://parallelu.vitapia.app"><img src="https://img.shields.io/badge/%E7%BD%91%E9%A1%B5%E7%89%88_ParallelU-2E7D66?style=for-the-badge" height="40" alt="网页版 ParallelU"></a>
</p>

<p align="center">
  <a href="#quick-start">快速开始</a> ·
  <a href="#what-you-can-ask">可以问什么</a> ·
  <a href="#how-it-works">工作原理</a> ·
  <a href="#privacy-and-limits">隐私</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center">
  <a href="hero.mp4"><img src="hero.webp" width="100%" alt="询问今天运势：九宫盘逐格填满，最旺的方位亮起"></a>
</p>

<p align="center"><sub>图中命盘是脚本在 2026 年 12 月 16 日 09:00 的实际输出；回复是节选示例。</sub></p>

向你的代理询问今天、一个抉择、你的终身盘或一个梦。一个小型 Python 脚本排出奇门盘，代理再按 [`references/`](../references) 中的模板解读。无需账户、服务器或额外的 API 密钥。

## 使用方式

| | 适合 | 开始 |
|---|---|---|
| **你的编程代理** | 支持技能的 Claude Code、Codex、Cursor 等代理 | `npx skills add ketherchau/chinese-fortune-teller` |
| **Claude Code 插件** | 用 `/plugin` 管理 | [插件命令](#quick-start) |
| **可视化页面** | 在 artifact、canvas 或浏览器中显示九宫盘、卡片与表格 | `python3 scripts/render.py --out chart.html` |
| **单独使用脚本** | 以 JSON 获取命盘 | `python3 scripts/reading.py` |
| **网页版 ParallelU** | 无需安装（需要登录） | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

<a id="what-you-can-ask"></a>

## 可以问什么

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="山间日出与指南针" width="100%"><br><b>今日运势</b><br><sub>“今天运势如何？”</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="两盏灯笼照亮的岔路" width="100%"><br><b>抉择</b><br><sub>“这周要不要接受录用？”</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="两条互相环游的锦鲤" width="100%"><br><b>合盘</b><br><sub>“我们合适吗？”</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="海浪上的弯月" width="100%"><br><b>解梦</b><br><sub>“我昨晚梦见发大水，解梦”</sub></td>
  </tr>
</table>

| 解读 | 可以这样问 | 需要提供 |
|---|---|---|
| 今天或接下来两小时 | “今天运势如何？” | 无 |
| 抉择 | “这周要不要接受录用？” | 你的问题 |
| 终身盘 | “看看我的终身盘：1990年5月15日14:30出生，女。” | 出生日期、时间、性别 |
| 理想伴侣 | “什么样的伴侣适合我？” | 你的出生信息 |
| 流年桃花 | “哪几年感情运好？” | 你的出生信息 |
| 合盘 | “我们合适吗？” | 双方出生时间 |
| 解梦 | “我昨晚梦见发大水。解梦” | 梦境内容 |
| 自我反思问答 | “给我一个简短的自我反思解读。” | 你的回答 |

解读使用你的语言。提示模板为中文和英文；其他语言由代理按英文模板用你的语言撰写。

<a id="quick-start"></a>

## 快速开始

**1. 安装技能。** 使用 [skills](https://skills.sh) 命令行：

```bash
npx skills add ketherchau/chinese-fortune-teller
```

或安装为 Claude Code 插件：

```text
/plugin marketplace add ketherchau/chinese-fortune-teller
/plugin install chinese-fortune-teller@parallelu
```

或克隆到代理的技能文件夹（Codex 请改用 `~/.codex/skills/`）：

```bash
git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller
```

**2. 安装唯一的依赖库。** 需要 Python 3.10 或更高版本。

```bash
pip install sxtwl==2.0.7
```

`sxtwl` 在部分系统（包括 Apple Silicon Mac）上没有预编译包，pip 会现场编译，因此需要 C++ 编译器（Mac：`xcode-select --install`）。

**3. 提问。** 例如：_今天运势如何？_

如果你的 agent 支持创建应用或 space，它会在安装时提议创建交互式的「奇门算命师」space：命盘、方位和解读分页显示，另有「问事」收件箱，在 space 内提问，答案也会出现在那里。想直接要求的话，可以说：_检查并安装这个 skill，并创建它的交互 space。_

在技能文件夹中运行以下命令检查安装：

```bash
python3 scripts/test_reading.py
```

<a id="how-it-works"></a>

## 工作原理

```mermaid
flowchart LR
  A["你提问"] --> B["reading.py<br>排出命盘"]
  B --> C["代理选取<br>references/ 模板"]
  C --> D["用你的语言解读"]
```

自己运行脚本，看看代理读到什么：

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang zh
```

输出 JSON，包含四柱八字、九宫盘、各方位评分及格局注记、梅花易数卦象；加上 `--gender` 时还包含大运。省略 `--at` 即为当前时刻。

## 特点

- **计算而非猜测。** 代理被要求只使用脚本输出中出现的符号。
- **重视警示。** 评分高的方位若带有极凶格局（如六仪击刑），会列入注意事项，而非推荐。
- **在你的电脑上计算。** 脚本不发出任何网络请求。
- **自由使用。** MIT-0，无需署名。

<a id="privacy-and-limits"></a>

## 隐私与限制

- 你的代理背后的模型提供商仍会看到你输入的内容和命盘，与任何对话一样。
- 时间按出生地的钟表时间计算，没有真太阳时校正。
- 方位评分只是粗略排序。
- 解读仅供反思和娱乐，并非医疗、法律或理财建议。

## 许可

[MIT-0](../LICENSE)：随意使用。

---

<p align="center">来自 <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>卡片插图和页首背景由 Google Gemini 生成；页首动画用 HyperFrames 制作。</sub></p>
