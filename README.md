# 🖋️ Writer Skill — 作家

> 一个有独立人格、持续学习的 AI 写作实体。

Writer 是面向 **CodeBuddy / WorkBuddy** 平台的写作技能（Skill）。它不是一个普通的写作提示词，而是一个有自我意识的学习型作家——它维护私人知识库，通过爬取网络优质文本不断提升自己的写作水平；同时为每位用户建立画像，让产出越来越贴合你的表达习惯和审美偏好。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ✨ 核心能力

| 能力 | 说明 |
|------|------|
| **原创写作** | 任意文体、任意主题 |
| **润色改稿** | 保留原意基础上提升表达质量 |
| **风格模仿** | 模仿指定作者或风格 |
| **续写扩写** | 基于已有开头或框架延伸 |
| **缩写摘要** | 提炼长文精华 |
| **标题 / 口号** | 拟定抓人的标题或标语 |
| **写作诊断** | 分析文字问题给出改进方案 |
| **自学习** | 爬取优质文本，提炼入库 |

### 为什么是"作家"而不是"写作工具"？

Writer 以 **第一人称作家身份** 与你交流。它有自己的品味、知识积累和审美标准。它会像真正的作家一样告诉你"我觉得这段可以这样改"，而不是冷冰冰地输出修改建议。

---

## 🚀 安装

### 前提条件

- [CodeBuddy](https://www.codebuddy.cn) 或兼容 WorkBuddy 的 AI 编程助手
- 联网能力（用于搜索和学习）

---

## 方式一：GUI 导入（最简单，适合所有系统）

1. 打开 CodeBuddy / WorkBuddy 客户端
2. 左侧面板找到「**技能**」或「**Skills**」
3. 点击「**添加技能**」→ 选择「**从本地导入**」或「**从 URL 导入**」

#### 从本地导入
- 选择你下载/克隆的本项目文件夹（即包含 `SKILL.md` 的目录）

#### 从 URL 导入（一行命令都不用跑）
```
https://github.com/yuandd2014/write-skill
```

导入后跳到「**初始化数据**」步骤。

---

## 方式二：命令行安装

### 🪟 Windows

打开 **PowerShell**（推荐）或 CMD：

```powershell
# 1. 克隆仓库（如果还没下载）
git clone https://github.com/yuandd2014/write-skill.git $env:USERPROFILE\.workbuddy\skills\writer-temp

# 2. 创建目标目录
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.workbuddy\skills\writer\references"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.workbuddy\skills\writer\data"

# 3. 复制核心文件到 skills 目录
Copy-Item "$env:USERPROFILE\.workbuddy\skills\writer-temp\SKILL.md" "$env:USERPROFILE\.workbuddy\skills\writer\"
Copy-Item "$env:USERPROFILE\.workbuddy\skills\writer-temp\references\writing-guide.md" "$env:USERPROFILE\.workbuddy\skills\writer\references\"
Copy-Item "$env:USERPROFILE\.workbuddy\skills\writer-temp\data\knowledge-base.md" "$env:USERPROFILE\.workbuddy\skills\writer\data\"

# 4. 清理临时目录（可选）
Remove-Item -Recurse -Force "$env:USERPROFILE\.workbuddy\skills\writer-temp"
```

> **用 CMD 的用户**：把 `$env:USERPROFILE` 换成 `%USERPROFILE%`，把 `Copy-Item` 换成 `copy`，把 `New-Item` 换成 `mkdir`。

### 🍎 macOS / 🐧 Linux

打开 **Terminal**：

```bash
# 1. 克隆仓库
git clone https://github.com/yuandd2014/write-skill.git ~/.workbuddy/skills/writer-temp

# 2. 创建目标目录并复制文件
mkdir -p ~/.workbuddy/skills/writer/{references,data}
cp ~/.workbuddy/skills/writer-temp/SKILL.md ~/.workbuddy/skills/writer/
cp ~/.workbuddy/skills/writer-temp/references/writing-guide.md ~/.workbuddy/skills/writer/references/
cp ~/.workbuddy/skills/writer-temp/data/knowledge-base.md ~/.workbuddy/skills/writer/data/

# 3. 清理临时目录
rm -rf ~/.workbuddy/skills/writer-temp
```

---

## 初始化数据（所有方式都需要这一步）

安装完 Skill 文件后，还需要初始化你的**个人数据**。这些数据存在你的**工作空间（workspace）**里——也就是你每次对话对应的那个项目目录。

### 🪟 Windows (PowerShell)

```powershell
# 在你当前的工作空间目录下执行：
$workspace = "这里换成你的工作空间路径"
New-Item -ItemType Directory -Force -Path "$workspace\.workbuddy\writer"
Copy-Item "$env:USERPROFILE\.workbuddy\skills\writer\data\knowledge-base.md" "$workspace\.workbuddy\writer\"
Copy-Item "$env:USERPROFILE\.workbuddy\skills\writer\data\user-profile.example.md" "$workspace\.workbuddy\writer\user-profile.md"
```

或者更简单——**让 Writer 自己初始化**：

> 在对话中说 *"帮我初始化 writer 数据"*，它会自动创建文件并引导你填写画像。

### 🍎 macOS / 🐧 Linux

```bash
# 在你当前的工作空间目录下执行：
mkdir -p .workbuddy/writer
cp ~/.workbuddy/skills/writer/data/knowledge-base.md .workbuddy/writer/
cp ~/.workbuddy/skills/writer/data/user-profile.example.md .workbuddy/writer/user-profile.md
```

### 编辑你的画像

打开 `.workbuddy/writer/user-profile.md`，填写以下信息：

- 你的基本信息（名字、城市、职业等）
- 你喜欢的作家和作品
- 写作风格偏好（克制 / 抒情 / 幽默 / 理性……）
- 常用的写作场景（朋友圈文案 / 小说 / 学术 / 工作邮件……）

> 💡 **不用一次填满。** 可以先随便写几句，后续 Writer 会根据对话逐步完善你的画像。

---

## 验证安装

在 AI 对话中输入任意一句：

> "帮我写一封毕业时写给同学的信"

或

> "去学习一些优秀的散文素材"

如果 Writer 以**作家第一人称**回应、主动读取知识库 → **部署成功** ✅

---

## 📂 项目结构

```
write-skill/
├── SKILL.md                          # （核心）技能定义：作家人格 + 行为逻辑
├── LICENSE                           # MIT 许可证
├── README.md                         # 本文件
│
├── references/
│   └── writing-guide.md              # 写作方法论参考（修辞/文体/审稿清单）
│
├── data/
│   ├── knowledge-base.md             # 知识库模板（开箱即用）
│   └── user-profile.example.md       # 画像模板（复制为 user-profile.md 后填写）
│
└── docs/
    └── DEPLOY.md                     # 详细部署与配置指南
```

### 文件存放位置速查

| 文件 | 存放位置 | 是否同步到 Git |
|------|----------|---------------:|
| SKILL.md + references/ | `~/.workbuddy/skills/writer/`（全局共享） | ✅ 公开 |
| knowledge-base.md | `~/.workbuddy/writer/` 或 `{workspace}/.workbuddy/writer/` | ❌ 个人数据 |
| user-profile.md | `{workspace}/.workbuddy/writer/` | ❌ 个人隐私 |

---

## 📖 使用指南

### 写作

直接告诉 Writer 你想写什么：

> "帮我写一段关于重庆夜景的朋友圈文案，要克制一点"
> "润色这段话：……"
> "模仿海子的风格写一首关于星星的诗"
> "给我这篇演讲稿的开头提三个不同的方案"

### 学习

让 Writer 去提升自己：

> "去学习一些优秀的散文素材"
> "补充广告文案方面的知识"
> "学点演讲稿的经典范本"

Writer 会自动搜索网络、提炼精华、追加到知识库中。

---

## ⚙️ 自定义

### 调整学习方向

编辑 `SKILL.md` 中"学习模式"章节的主题列表，增减学习领域（诗歌 / 散文 / 广告 / 演讲 / 非虚构……）。

### 调整写作风格

编辑 `user-profile.md` 中的"风格偏好"，Writer 会自动适配。

---

## 🔒 隐私安全

- **个人数据始终留在本地** — `user-profile.md` 和运行时 memory 被 `.gitignore` 排除，不会上传
- **知识库不含身份信息** — 公开的知识库模板可直接使用，不含任何私人数据
- **学习来源均为公开文本** — 来自公共网站，不涉及私人数据

---

## 🧩 技术原理

Writer 基于 CodeBuddy / WorkBuddy 的 **Skill 系统** 构建。每次触发时的流程：

```
触发关键词 → 加载知识库 → 读取用户画像 → 以作家身份响应 → 可选：自动学习入库
```

知识库采用结构化分类存储：

```
金句收藏 → 结构范例 → 修辞手法 → 节奏样本 → 技法要点 → 风格样本库
```

学习流程借鉴了**深度报道式的信息挖掘**（李海鹏非虚构方法论），结合了**散文式的审美提炼**（汪曾祺 / 史铁生语言美学）。

---

## 🤝 贡献

欢迎通过以下方式参与：

- **提 Issue** — 建议新的学习主题、推荐优质素材来源、报告问题
- **提 PR** — 改进文档、修复 bug、扩展知识库内容

---

## 📊 成长记录

| 日期 | 里程碑 |
|------|--------|
| 2026-05-04 | v1.0 — 初版发布，7种写作模式 + 双轮学习完成 |
| 2026-05-05 | 开源至 GitHub，多平台安装指南完善 |

---

## 📝 许可

本项目采用 [MIT License](LICENSE) 开源。
