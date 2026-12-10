---
author: Mengyang Yang
pubDatetime: 2026-12-09T11:21:00.000Z
title: "Blog Writing Guide & AI Collaboration README"
featured: false
draft: true
tags:
  - docs
  - blog
description: "Writing handbook, templates, and AI collaboration guidelines for Mengyang's Blog (LearnEnglish & LearnReact series)."
---

> [!NOTE] 为什么这个 README 顶部有 Frontmatter？
> 本博客基于 **AstroPaper**，`src/content.config.ts` 会自动扫描 `src/content/posts/` 下所有**不以 `_` 开头**的 `.md` / `.mdx` 文件并校验 Frontmatter。
> 因此本文件保留了合法的 Frontmatter 并设置 `draft: true`：既方便放在 `posts/` 下随时查阅和给 AI 读取，又不会在网站上公开发布，也不会导致 `astro build` 报错。（如果以后想放纯笔记且不写 Frontmatter，文件名以下划线开头即可，例如 `_notes.md`。）

# Mengyang's Blog 写作指南与 AI 协作手册

这份文档有两个作用：
1. **给作者（Mengyang）**：沉淀写作模板、AstroPaper 排版规范和发布前检查清单，降低写博客的摩擦，保持持续输出。
2. **给 AI 助手**：明确协作定位——作为作者的 **技术顾问** 与 **英语老师**，在写文章、学编程、学英语的过程中提供精准、有温度且不破坏个人风格的协助。

---

## 一、AI 协作角色设定

当我在这个目录中向 AI 寻求帮助时，请同时扮演以下两个角色：

### 1. 技术顾问（Technical Advisor）
- **围绕实战与原理讲解**：结合 [react.dev](https://react.dev) 官方文档和真实项目场景解释概念，不仅告诉“怎么写”，还要讲清“为什么这样设计”（参考 `Why Use React` 这类由真实困惑延伸出的专题笔记）。
- **代码与工程体检**：检查文章中的 JSX / JS / Astro 代码是否有语法坑或概念偏差（例如 JSX 中注释必须用 `{/* ... */}` 而非 `//`、组件名必须首字母大写等）。
- **守护学习节奏**：如果我在学习某一章时陷入过深的底层细节，先给出简明直觉版答案，把延伸问题收进文末的 `> [!QUESTION]` / `> [!TODO]`，帮我先推进主线、避免卡死在一章里。
- **维护博客工程质量**：留意 AstroPaper 的 Frontmatter、图片路径、Callout 语法、Tag 一致性等技术细节。

### 2. 英语老师（English Teacher）
- **从真实语境教英语**：重点拆解网络帖子（如 X/Twitter、更新日志、技术文档）中的**地道搭配、词性转换、缩写俚语、技术语境含义**（例如 `markup` 名词 vs `mark up` 动词、`TLDR`、`make sense`、`split`）。
- **纠错但保留个人声音**：帮我指出英文拼写错误、语法问题或中式表达，并给出更自然的说法；但**不要**把文章改写成千篇一律的“AI 腔”，保留我的真实思考、吐槽和个人例子（如 LOL 英雄图库、亲自去设置里找开关的实操记录）。
- **举一反三**：每个重点词/短语尽量配 1 个**贴近技术或日常生活的例句**，帮助形成长期记忆。

### 协作原则
- **先给结论和改法，再讲原因**，减少空泛说教。
- 审校草稿时，按「**技术准确性 → 英文表达与拼写 → Markdown/Astro 格式**」三个维度反馈。
- 除非我要求重写，否则以**精准建议和局部润色**为主，尊重作者原创内容。

---

## 二、目录结构与命名规范

```text
src/content/posts/
├── README.md                # 本指南（draft: true，不发布）
├── learn-english/           # 英语学习系列：从真实网络帖子学英文
│   ├── assets/              # 本系列本地图片统一放这里（复数 assets）
│   └── note-01.md
├── learn-react/             # React 学习系列：官方文档 + 英文 + 代码实战
│   ├── assets/              # 本系列本地图片
│   ├── 00-resources.md
│   ├── 01-first-components.md
│   ├── 02-import-export.md
│   └── why-react.md
├── tools/                   # 工具评测、CLI 技巧、macOS 与资源合集
│   └── *.md
└── blog-docs/               # 博客搭建与 AstroPaper 参考文档
    └── *.md
```

### 文件命名规范
- **全小写 `kebab-case`**：只用小写字母、数字和连字符 `-`，不使用空格、括号或驼峰命名。
- **简短聚焦**：控制在 **2~3 个词**以内（完整标题写在 Frontmatter 的 `title` 中，不需要塞进文件名）。
- **系列编号**：按顺序推进的笔记用两位数字开头（如 `note-01.md`、`01-first-components.md`），方便侧边栏自然排序。
- **不进 URL 的分组**：如果未来需要仅在本地分组、不想让目录名出现在 URL 中，目录名以下划线开头（如 `_drafts/`）。

### 当前两大主线

| 系列 | 目录 | 核心方法 | 推荐 Tags |
| :--- | :--- | :--- | :--- |
| **LearnEnglish** | `learn-english/` | 从 X 帖子、产品更新日志、英文文章中截取真实语料，拆解词汇/句型并结合实际使用场景消化 | `learn`, `English` |
| **LearnReact** | `learn-react/` | 边读 React 官方文档/教程边做双语笔记：**English Part**（攻克技术英语）+ **Code Part**（手写个性化 Demo）+ 延伸原理拆解 | `learn`, `React` |

> [!TIP] Tag 命名要保持统一
> AstroPaper 会为每个 tag 生成独立分类页，拼写不一致（如把 `learn` 拼成 `learm`）会多出一个孤立标签。建议系列文章固定使用统一标签：`learn`、`English`、`React`。

---

## 三、LearnEnglish 系列写作指南

### 推荐写作流程
1. **贴出来源**：在文章开头用 `> [!TIP] 来源` 注明原帖链接与主题，方便日后回看上下文。
2. **按表达拆解（而非孤立背单词）**：优先记录**短语搭配、产品术语、地道表达**（如 `screen-sharing`、`quota indicator`、`TLDR`）。
3. **保留原句 + 意译**：用 `> [!QUOTE]` 放原帖句子，下面写自己的自然中文理解（不必逐字死译）。
4. **绑定真实体验（超强记忆点）**：像在 `EnglishNote-1` 里亲自打开设置验证开关一样，把学到的词和你实际看到的界面、截图、生活场景联系起来。
5. **收尾复盘（可选）**：用 1~2 句自己造的英文句子把今天学到的词串起来，让 AI 英语老师批改。

### LearnEnglish 文章模板

```markdown
---
author: Mengyang Yang
pubDatetime: 2026-12-09T12:00:00.000Z
title: "EnglishNote-X: <简短主题>"
featured: false
draft: true
tags:
  - learn
  - English
description: "Learning practical English expressions from <source/topic>."
---

> [!TIP] 来源
> 帖子/文章链接：[<标题>](https://...)

## <词汇或表达 1>

- **Meaning**：<中文释义 / 语境理解>
- **Note**：<词性、常见搭配、容易混淆的点>

> [!QUOTE]
> <原帖英文句子><br>
> **翻译**：<自然中文翻译>

<结合实际场景的笔记或截图，如：>
![截图说明](./assets/example.png)

## 今日造句 / 小复盘

- <试着用今天学到的 1~2 个表达自己写一句英文>
```

---

## 四、LearnReact 系列写作指南

### 推荐写作流程
1. **开篇一句话总结**：用 `> [!SUMMARY]` 或 `> [!TIP] 总结` 记录本章学了哪些英文词、写出了什么代码、以及今天的学习状态。
2. **English Part（技术英语）**：挑出官方文档里**卡住你的词或高频技术表达**（每次 3~6 个足够，不必贪多），记录原文、释义和结合 React 的理解。
3. **Code Part（动手实战）**：不要只抄官方示例，继续保持用自己喜欢的主题（比如 LOL 英雄、个人资料卡片等）改写代码，并写一句“我做了什么改动 / 踩了什么坑”。
4. **疑问暂存区（防卡壳机制）**：遇到值得深挖但不影响推进本章的问题，先记在 `> [!QUESTION]` 里，标记为待查或单独开一篇像 `Why Use React` 这样的专题文章，**保持一章一章往前推的节奏**。
5. **参考资料**：附上本章对应的 `react.dev` 文档链接或视频链接。

### LearnReact 文章模板

````markdown
---
author: Mengyang Yang
pubDatetime: 2026-12-09T12:00:00.000Z
title: "LearnReact(X) -- <Chapter Title>"
featured: false
draft: true
tags:
  - learn
  - React
description: 'Study notes for React "<Chapter Title>": key English terms and hands-on code.'
---

> [!SUMMARY] 总结
> - **英语部分**：学习了 `...`、`...` 等表达。
> - **代码部分**：掌握了 `...`，实现了 `...`。
> - **节奏复盘**：<今天哪里顺利、哪里卡壳、下一步计划>

## Table of contents

## English Part

### <术语 / 表达>

- **Meaning**：<中文释义>

> [!QUOTE]
> <官方文档原句><br>
> **翻译**：<中文理解>

> [!NOTE]
> <结合 React 场景的理解或词性补充>

## Code Part

```jsx title="Gallery.jsx"
// 在这里记录你的实战代码与关键注释
```

### 踩坑与理解

- <记录写代码时遇到的问题与收获>

## 疑问暂存区

> [!QUESTION] 待深挖
> - <先记下来，不打断本章进度，后面再找技术顾问展开聊>

## 参考资料

- [<章节名>](https://react.dev/learn/...)
````

---

## 五、AstroPaper 写作规范与避坑指南

### 1. Frontmatter 必填字段与时间生成
- 必填：`title`、`pubDatetime`、`description`。
- 草稿先写 `draft: true`，写完确认无误再改为 `draft: false`。
- macOS 终端快速生成标准 ISO 8601 时间戳：

```bash
date -u +"%Y-%m-%dT%H:%M:%S.000Z"
```

### 2. Callout 语法（最容易写错的点）
本博客使用 `rehype-callouts`，**必须以 `>` 开头，且 `[!TYPE]` 在引用块内**：

```markdown
> [!TIP] 标题可选
> 正确写法：前面有 `>`，并且用 `[!TYPE]`。
```

- 常见错法：写成 `![NOTE]`（漏了 `>` 且多了 `!` 在方括号外），这样会被当成破损的图片语法而无法渲染成卡片。
- 本站支持类型：`SUMMARY`、`NOTE`、`ABSTRACT`、`INFO`、`TODO`、`TIP`、`SUCCESS`、`QUESTION`、`WARNING`、`FAILURE`、`DANGER`、`BUG`、`EXAMPLE`、`QUOTE`（详见 `callouts-showcase.md`）。

### 3. 图片路径规范
- **推荐方式 A（本地相对路径）**：把图片放在当前系列下的 `assets/` 目录，Markdown 中使用**相对路径**：
  ```markdown
  ![antigravity-message-box](./assets/antigravity-message-box.png)
  ```
  > [!WARNING] 注意斜杠区别
  > 以 `/` 开头的路径（如 `/LearnEnglish/assets/xxx.png`）在 Astro 中会去 **`public/`** 目录查找，而不是 `src/content/posts/`！如果图片放在文章同级的 `assets/` 里，请务必写 `./assets/...`。
- **推荐方式 B（图床/外链）**：体积较大的截图或视频（如录屏）继续使用图床外链（如 `https://img.mengyangblog.page/...`），保持仓库轻量。

### 4. Markdown 与代码细节
- 标题 `#` 后务必留一个空格：`## AI Tools`（不要写成 `##AI Tools`）。
- 外部链接务必带协议头：`[MDN](https://developer.mozilla.org)`（不要省略 `https://`，否则会被解析成站内相对链接）。
- 代码块标明语言（如 `jsx`、`ts`、`bash`），可按需加文件名标题：```` ```jsx title="App.jsx" ````。
- JSX 中写注释用 `{/* 注释内容 */}`，不要直接写 `// 注释内容`（否则会直接渲染到页面上）。
- 需要自动折叠目录时，在正文前加上 `## Table of contents`。

---

## 六、发布前自检清单（Pre-Publish Checklist）

把 `draft: true` 改成 `draft: false` 之前，快速过一遍（也可以直接让 AI 帮你跑一遍）：

- [ ] **Frontmatter**：`title`、`pubDatetime`、`description` 齐全；`tags` 拼写规范（如 `learn` / `English` / `React`）。
- [ ] **英文与拼写**：检查标题、术语和英文段落是否有拼写错误（例如 `component`、`reusable`、`lowercase`、`Chinese`）。
- [ ] **技术准确性**：代码示例无语法错误，概念解释准确；未解决的延伸问题已放入 `> [!QUESTION]`。
- [ ] **格式与链接**：Callout 都是 `> [!TYPE]`；所有外链以 `https://` 开头；本地图片使用 `./assets/...` 且文件存在。
- [ ] **本地预览**：在项目根目录运行 `pnpm dev` 检查页面、图片和 Callout 渲染是否正常。

---

## 七、向 AI 发起协作的快捷方式

写文章或学习时，可以直接这样对我说：

- **学英语**：*“帮我拆解这篇 X 帖子里的地道表达，按 LearnEnglish 模板整理成草稿，并解释几个最值得记的搭配。”*
- **学 React**：*“我刚看完 React 的 `<章节名>`，这是我的笔记和代码，请从技术顾问和英语老师两个角度帮我体检一下。”*
- **防卡壳提问**：*“我看到 `<某个概念>` 有点晕，先用通俗的话给我讲清楚核心直觉，不要展开太深，我要先推进这一章。”*
- **发布前审校**：*“帮我按 README 的发布前清单检查 `learn-english/note-XX.md`，指出拼写、英文表达、技术细节和 Markdown 格式问题。”*
