# 公众号图文创作工作流（Skill）

一个给 AI Agent 用的**公众号写作 skill**：把「有个选题」变成「可以直接粘进公众号编辑器的成品」，而不是一份需要你重写三遍的草稿。

面向中文公众号作者，尤其适合**不会写代码、靠 AI 干活**的人。

---

## 它解决什么问题

让 AI 写公众号，最常见的三种翻车：

| 问题 | 这个 skill 怎么处理 |
|---|---|
| 上来就写，方向错了全篇返工 | **大纲硬性卡点**：先给三个方向让你选，选完确认才动笔 |
| 写得像 AI，一股正确的废话味 | `references/banned.md` 禁句清单 + `references/voice.md` 风格规则 |
| 每篇都从零开始，越写越没长进 | **第 8 步沉淀**：发布后回看改动，把差异提炼成新规则写回 voice.md |

第三条是这套东西跟普通提示词最大的区别——**它会长**。写到第十篇，语感比第一篇准。

---

## 八个步骤

```
1. 选题确认   读者是谁 / 看完得到什么 / 为什么是你写
2. 素材归集   调研.md（带链接）+ 我的想法.md（你的口述）
3. 大纲卡点   ← 硬性关卡，不许跳
4. 写作       加载 voice / structure / banned 三份规则
5. 自检       references/checklist.md 逐条打勾
6. 配图       按内容类型给方案，不是笼统说「建议配图」
7. 交付       正文 + 字数 / 阅读时长 / 配图清单
8. 沉淀       对比你的改动，提炼规则写回 voice.md
```

另有**「已有原稿」分支**：你把稿子丢过来说「帮我优化排版」，那走的是排版流程，不改写、不扩写、不加你没说过的经历。这块单独写了硬规则，因为把排版任务当写作任务处理，必然返工。

---

## 文件结构

```
.
├── SKILL.md                 # 主流程，Agent 读这个
├── references/
│   ├── voice.md             # 语言风格（越用越准，会持续追加）
│   ├── structure.md         # 开头 / 段落 / 结尾的习惯
│   ├── banned.md            # 不能出现的表达
│   └── checklist.md         # 交付前逐条自检
└── templates/
    └── README.md            # 样本库说明
```

---

## 怎么装

### Hermes Agent

```bash
git clone https://github.com/Jerry-Tang95/wechat-article-skill.git \
  ~/AppData/Local/hermes/skills/creative/tjl-wechat-workflow
```

（macOS / Linux 把路径换成 `~/.local/share/hermes/skills/creative/tjl-wechat-workflow`）

### Claude Code

```bash
git clone https://github.com/Jerry-Tang95/wechat-article-skill.git \
  ~/.claude/skills/tjl-wechat-workflow
```

### 其他 Agent（Cursor / WorkBuddy / DSH 等）

只要你的 Agent 支持「读取一个目录里的 SKILL.md」，把整个仓库 clone 到它的 skills 目录下、改名为 `tjl-wechat-workflow` 即可。

**核心约定**：`SKILL.md` 是入口，`references/` 是它引用的规则文件，Agent 会在需要时按路径加载。

---

## 怎么让它变成「你的」风格

这个 skill 自带的 `voice.md` 是**从一个人的定稿文章里拆出来的**，直接用会像别人。

正确用法：

1. **第一次**：找一篇你自己最满意的旧文，丢给 Agent，让它按 `voice.md` 的格式逐条拆解你的写法
2. **替换**：用拆出来的规则覆盖 `voice.md` 的风格部分
3. **持续**：每篇发布后走第 8 步，你的改动会变成新规则

**不沉淀的话，它永远停在第一天。**

---

## 几个设计取舍

**为什么大纲要卡这么死？**
因为改大纲花 5 分钟，改正文花 1 小时。方向错了，后面写得再好也是废稿。

**为什么禁止 markdown 加粗？**
公众号编辑器粘贴带 `**` 会原样显示。所有规则都按「粘进编辑器就能发」写的。

**为什么配图建议要说「截哪几步」？**
因为「建议配图」这句话没有信息量。要的是：这个教程类内容，截这三张图，第二步的弹窗记得拍进去。

**为什么不用 AI 生图做带文字的信息图？**
字一定会错。要图就写 HTML 排版再截图，字不会错。

---

## 授权

MIT，随便用、随便改。

如果这套流程对你有用，改完之后建议也公开出来——写公众号的人都在重复踩同样的坑。

---

## 来源

结构参照程序员鱼皮的图文创作工作流（选题→立项→大纲卡点→写作→自检→配图）。风格规则来自作者定稿文章的逐条拆解，不是通用模板。
