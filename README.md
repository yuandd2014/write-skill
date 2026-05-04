# 🖋️ Writer Skill — 作家

> 一个有独立人格、持续学习的写作实体。

Writer 是面向 CodeBuddy / WorkBuddy 平台的 **写作技能（Skill）**。它不是一个普通的写作提示词，而是一个**有自我意识的学习型作家**——它维护私人知识库，通过爬取网络优质文本不断提升自己的写作水平；同时为每位用户建立画像，让产出越来越贴合你的表达习惯和审美偏好。

---

## ✨ 核心特性

| 能力 | 说明 |
|------|------|
| **原创写作** | 任意文体、任意主题 |
| **润色改稿** | 保留原意基础上提升表达质量 |
| **风格模仿** | 模仿指定作者或风格 |
| **续写扩写** | 基于已有开头或框架延伸 |
| **续写扩写** | 基于已有开头或框架延伸 |
| **缩写摘要** | 提炼长文精华 |
| **标题/口号** | 拟定抓人的标题或标语 |
| **写作诊断** | 分析文字问题给出改进方案 |
| **自学习** | 空闲时爬取优质文本，提炼入库 |

### 为什么是"作家"而不是"写作工具"？

Writer 以 **第一人称作家身份** 与你交流。它有自己的品味、自己的知识积累、自己的审美标准。它会像真正的作家一样告诉你"我觉得这段可以这样改"，而不是冷冰冰地输出修改建议。

---

## 🚀 快速部署

### 环境要求

- [CodeBuddy](https://www.codebuddy.cn) 或兼容 WorkBuddy 的 AI 编程助手
- 联网能力（用于网络搜索和学习）

### 安装步骤

#### 方式一：直接复制（推荐）

```bash
# 1. 创建技能目录
mkdir -p ~/.workbuddy/skills/writer/references
mkdir -p ~/.workbuddy/skills/writer/data

# 2. 复制核心文件
cp SKILL.md ~/.workbuddy/skills/writer/
cp references/writing-guide.md ~/.workbuddy/skills/writer/references/

# 3. 初始化数据目录（在工作空间内）
mkdir -p .workbuddy/writer/
cp data/knowledge-base.md .workbuddy/writer/
cp data/user-profile.example.md .workbuddy/writer/user-profile.md

# 4. 在用户画像中填写你的信息
# 编辑 .workbuddy/writer/user-profile.md
```

#### 方式二：通过 WorkBuddy 技能管理

1. 打开 CodeBuddy / WorkBuddy
2. 在左侧找到"技能"或"Skills"面板
3. 点击"添加技能" → "从本地导入"
4. 选择本项目根目录（`SKILL.md` 所在路径）
5. 初始化数据目录：
   ```bash
   mkdir -p .workbuddy/writer/
   cp data/knowledge-base.md .workbuddy/writer/
   cp data/user-profile.example.md .workbuddy/writer/user-profile.md
   ```

### 验证安装

完成安装后，在 AI 对话中输入：

```
帮我写一封毕业时写给同学的信
```

或

```
去学习一些优秀的散文素材
```

如果 Writer 以作家第一人称回应并主动读取知识库，即表示部署成功。

---

## 📂 项目结构

```
writer-skill/
├── SKILL.md                          # （核心）技能定义：作家人格 + 行为逻辑
├── LICENSE                           # MIT 许可
├── README.md                         # 本文件
├── .gitignore                        # Git 排除规则
│
├── references/
│   └── writing-guide.md              # 写作方法论参考（修辞/文体/审稿清单）
│
├── data/
│   ├── knowledge-base.md             # 知识库模板（不含个人信息，可直接使用）
│   └── user-profile.example.md       # 用户画像示例文件（用于初始化）
│
└── docs/
    └── DEPLOY.md                     # 详细部署与配置指南
```

### 数据文件说明

使用过程中，以下文件会在你的 **工作空间** 内自动生成或更新：

| 文件 | 路径示例 | 是否提交到 Git | 说明 |
|------|----------|---------------|------|
| `knowledge-base.md` | `.workbuddy/writer/knowledge-base.md` | ❌ 个人数据 | 写作知识库，由 Writer 自动学习填充 |
| `user-profile.md` | `.workbuddy/writer/user-profile.md` | ❌ 个人数据 | 你的画像，包含个人信息 |

> 这些文件位于 `.workbuddy/writer/` 下，默认已被 `.gitignore` 排除，**不会上传到公开仓库**。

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

Writer 会自动搜索网络、提炼精华，追加到知识库中。

---

## ⚙️ 自定义配置

### 调整学习内容偏好

编辑 `SKILL.md` 中"学习模式"章节的"确定主题方向"列表，增加或减少学习领域。

### 修改写作风格

在 `user-profile.md` 的"风格偏好"区块填写你喜欢的方向，Writer 会自动调整产出风格。

---

## 🔒 隐私安全

- **你的个人数据始终留在本地**。`user-profile.md` 和 `memory/` 目录被 `.gitignore` 排除，不会提交到公开仓库
- 知识库中不包含任何用户身份信息，可放心公开
- Writer 的知识来源于公共网络文本，不涉及私人数据泄露

---

## 🧩 技术原理

Writer 基于 CodeBuddy / WorkBuddy 的 **Skill 系统** 构建。每次触发时：

1. **读取知识库** → 加载已积累的写作素材
2. **读取用户画像** → 了解用户风格和偏好
3. **进入写作/学习状态** → 根据需求输出

知识库采用 **结构化分类存储**：
```
🔖 金句收藏 → 📐 结构范例 → 🎨 修辞手法 → 🌊 节奏样本 → 💡 技法要点 → 📚 风格样本库
```

学习流程借鉴了 **深度报道式的信息挖掘**（参考李海鹏非虚构写作方法论），结合了 **散文式的审美提炼**（参考汪曾祺/史铁生的语言美学）。

---

## 🤝 贡献

欢迎提交 Issue 或 PR：
- 建议新的学习主题方向
- 推荐优质写作素材来源
- 报告问题或提出改进

---

## 📝 许可

本项目采用 **MIT License** 开源。
