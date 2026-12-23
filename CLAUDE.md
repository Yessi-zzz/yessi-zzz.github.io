# CLAUDE.md

## 项目概述

这是一个基于 **Material for MkDocs** 搭建的个人网站，部署在 GitHub Pages。

- **站点名称**：Yessi的个人网站
- **线上地址**：https://yessi-zzz.github.io/
- **GitHub 用户**：Yessi-zzz

## 本地开发

```bash
# 激活虚拟环境
source .venv/bin/activate

# 本地预览（热重载）
mkdocs serve
```

本地预览地址：http://127.0.0.1:8000/

> 注意：`docs/Yessi/` 目录下的内容在本地对应 `/Yessi/` 子路径，编辑该目录时注意相对路径引用。

## 部署

推送到 `main` 分支后，GitHub Actions 自动触发部署：

```bash
git add .
git commit -m "update"
git push
```

CI 流程见 `.github/workflows/PublishMySite.yml`，使用 `mkdocs gh-deploy --force` 部署到 `gh-pages` 分支。

## 项目结构

```
mkdocs-site/
├── mkdocs.yml          # 站点配置（主题、导航、插件）
├── requirements.txt    # Python 依赖
├── docs/
│   ├── index.md        # 首页
│   ├── Math/           # 数学笔记（index.md 是数学目录页）
│   │   ├── Calculus/   # 微积分，按主题分子文件夹
│   │   ├── Linear Algebra/
│   │   └── Probability and Stochastic Processes/
│   ├── Physics/        # 物理笔记（index.md 是物理目录页），每篇先英文后中文
│   ├── DP/             # 动态规划笔记；yahtzee/index.md 是快艇骰子研究的成果页（手写）
│   ├── notes/
│   │   ├── codes/      # 算法代码
│   │   └── tools/      # 工具用法
│   ├── Yessi/          # "装备" 导航栏的内容
│   │   ├── index.md    # 装备目录页（卡片）
│   │   └── Desktop/    # 数码设备、穿搭等分类页
│   ├── images/         # 图片资源（按主题分子目录，如 images/DP/）
│   ├── blog/           # 博客（含 RSS），目前是空的
│   ├── stylesheets/
│   │   └── extra.css   # 自定义样式
│   └── javascripts/
│       └── mathjax.js  # MathJax 配置
└── .venv/              # Python 虚拟环境（不提交）
```

## 图片规范

- **统一存放**：所有图片放在 `docs/images/` 下，按主题分子目录（如 `docs/images/DP/`、`docs/images/math/`）。
- **命名**：文件名一律小写、单词用连字符 `-` 连接，不留空格、不含中文或其他特殊字符。
  - 例：`Fibonacci Tree image.png` → `fibonacci-tree.png`
- **引用**：Markdown 中用标准语法 `![alt](相对路径)`，不使用 Obsidian 的 `![[...]]` 嵌入语法。
  - 例（笔记在 `docs/DP/` 下）：`![Fibonacci Tree](../images/DP/fibonacci-tree.png)`
- 从 Obsidian 迁移图片时**复制**（不移动），保留 Obsidian 原件。

## 主题配置（2026-12 改版）

- **读者**：互联网上的陌生人。首页要让第一次来的人一眼看懂这里有什么。
- **主题**：Material，界面语言中文（`theme.language: zh`），浅色和深色可切换，默认跟随系统。
- **配色**：纸色背景、墨色文字，橙色只用来强调（取自 logo `docs/images/ye-icon.png` 的橙）。`mkdocs.yml` 里 palette 写的是 `primary: white / black`，真正的颜色全部在 `docs/stylesheets/extra.css` 顶部的 `--yx-*` 变量里，改颜色改那里。
- **字体**：标题思源宋体（Noto Serif SC），正文思源黑体（Noto Sans SC），代码 JetBrains Mono，都从 Google Fonts 加载。
- **导航**：首页 / 数学 / 物理 / 算法和工具 / 装备。`navigation.expand` 关掉了，侧栏只展开当前所在的那一组。
- **首页和目录页**：`docs/index.md`、`docs/Math/index.md`、`docs/Physics/index.md`、`docs/Yessi/index.md` 用 Material 的 grid cards 写成卡片。固定列数用 `yx-2`、`yx-3`、`yx-4` 这几个 class。
- **公式**：`docs/javascripts/mathjax.js` 里让 MathJax 也处理 `md-ellipsis`，这样标题里带公式时，右侧目录也能正常显示。
- **搜索**：界面是中文，但搜索分词固定用英文（`lang: en`，`pipeline: [stopWordFilter]`）。不要删掉 pipeline 这一项：中文主题默认会打开英文词干提取，整词（比如 probability）反而搜不到。

## 笔记从哪里来（2026-12 起）

- 数学、物理、动态规划、代码、工具这些笔记的原件在 Obsidian 的 yessi vault 里，网站上的是转换后的副本。**要改内容就改 Obsidian 里的原件，然后重新转换**，不要直接改 `docs/` 里的这些文件，否则下次转换会被覆盖。首页、目录页、装备页是直接在这里写的，可以直接改。
- 快艇骰子研究的成果页 `docs/DP/yahtzee/index.md` 也是直接在这里写的，不经过转换，要改就直接改这个文件。它的图在 `docs/images/yahtzee/`，图片加 `{ .yx-plot }` 会垫一块白底（原图底色透明，深色模式下不垫看不清）；图注用 `/// caption` 写。重新贴转换脚本生成的导航时，记得保留「快艇骰子研究」这一行。
- 转换脚本不在这个仓库里（它带本机路径），放在仓库外面的管家文件夹。它做的事：callout 转成提示框，`[[双链]]` 转成相对链接，`![[图片]]` 转成标准图片语法，行内的 `$$...$$` 拆成独立公式块，列表缩进统一成 4 个空格，Obsidian 的单个换行补成 `<br>`，并生成两个目录页和 nav 片段。
- 只发布学科笔记。个人计划、训练记录、研究项目材料不发布；社会学笔记没有发布（教材摘要太细，有版权顾虑）。
- 发布前要去掉只对本人有用或能认出学校的信息：课程代码、周次、考试板块、实验名、待办框。脚本会自动处理物理笔记里的这些内容，并在发现残留时报警。
- 网站的 Markdown 解析器（Python-Markdown）比 Obsidian 严格，手写页面时注意：`$$...$$` 必须独占一段（前后空行）；列表前面要有空行；嵌套列表缩进 4 个空格。

## 已启用插件

| 插件 | 用途 |
|------|------|
| `social` | 自动生成社交分享卡片 |
| `meta` | 支持页面级 meta 配置 |
| `blog` | 博客功能 |
| `tags` | 标签系统 |
| `search` | 全站搜索 |
| `rss` | 博客 RSS 订阅 |

## Markdown 扩展

- **arithmatex**：数学公式（MathJax / LaTeX 语法）
- **attr_list**：图像对齐等属性
- **md_in_html**：HTML 块内嵌 Markdown
- **pymdownx.blocks.caption**：图片标题
- **admonition** + **pymdownx.details**：callout / 可折叠提示框（`!!! note` / `???+ note`）

## 依赖管理

```bash
# 安装依赖
pip install -r requirements.txt

# 新增依赖后更新
pip freeze > requirements.txt
```

当前依赖：`mkdocs-material`、`mkdocs-rss-plugin`、`mkdocs-git-revision-date-localized-plugin`
