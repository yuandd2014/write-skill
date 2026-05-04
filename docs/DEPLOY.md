# 详细部署指南

> 本文档详细说明如何将 Writer Skill 部署到你的 CodeBuddy / WorkBuddy 环境。

---

## 目录

- [一、环境准备](#一环境准备)
- [二、安装 Writer Skill](#二安装-writer-skill)
- [三、初始化数据文件](#三初始化数据文件)
- [四、验证部署](#四验证部署)
- [五、常见问题](#五常见问题)
- [六、更新与维护](#六更新与维护)

---

## 一、环境准备

### 1.1 确认平台支持

Writer 需要以下运行环境之一：

| 平台 | 支持状态 | 说明 |
|------|----------|------|
| **CodeBuddy Code** | ✅ 完整支持 | 推荐 |
| **WorkBuddy** | ✅ 完整支持 | 主要开发平台 |
| 其他兼容工具 | ⚠️ 需测试 | 依赖于 Skill 机制实现 |

### 1.2 确认联网能力

Writer 的学习模式需要网络搜索能力。请确保：
- CodeBuddy / WorkBuddy 能够访问互联网
- 支持 `WebSearch` 和 `WebFetch` 工具（默认支持）

---

## 二、安装 Writer Skill

### 方式一：手动复制（推荐）

```bash
# 1. 确保技能目录存在
mkdir -p ~/.workbuddy/skills/writer/references

# 2. 复制核心文件
# 假设你已克隆仓库到本地
cd writer-skill
cp SKILL.md ~/.workbuddy/skills/writer/
cp references/writing-guide.md ~/.workbuddy/skills/writer/references/

# 3. 确认安装成功
ls ~/.workbuddy/skills/writer/
# 应该看到: SKILL.md  references/
```

### 方式二：通过技能管理器导入

1. 打开 CodeBuddy / WorkBuddy
2. 点击左侧菜单中的 **技能** / **Skills**
3. 点击 **添加技能** → **从文件夹导入**
4. 选择本项目所在的目录
5. 系统会自动识别 `SKILL.md` 并注册技能

### 方式三：Git 克隆直接安装

```bash
# 克隆仓库
git clone https://github.com/YOUR_USERNAME/writer-skill.git ~/.workbuddy/skills/writer

# 检查文件结构
ls ~/.workbuddy/skills/writer/
# 应该看到: SKILL.md  references/  README.md  data/  docs/
```

---

## 三、初始化数据文件

Writer 需要两个数据文件来运行：知识库和用户画像。

### 3.1 创建数据目录

在**你的工作空间目录**下创建 Writer 的数据目录：

```bash
# 在项目/工作空间的根目录执行
mkdir -p .workbuddy/writer/
```

### 3.2 初始化知识库

知识库是 Writer 的"阅读记忆"，随使用自动增长：

```bash
# 从本项目的模板复制
cp data/knowledge-base.md .workbuddy/writer/

# 或者直接创建一个空的知识库
cat > .workbuddy/writer/knowledge-base.md << 'EOF'
# 作家知识库

> 这是我的私人写作素材库。每一条都是我从阅读中提炼的珍宝。
>
> 最后更新：2026-05-04

---

_知识库为空。让我去学习吧！_
EOF
```

### 3.3 初始化用户画像

用户画像是 Writer 了解你的窗口，**填写越详细，写作越精准**：

```bash
# 从模板复制
cp data/user-profile.example.md .workbuddy/writer/user-profile.md
```

然后打开 `.workbuddy/writer/user-profile.md`，填写你的信息：

```markdown
## 👤 基础信息
| 项目 | 内容 |
|------|------|
| 称呼 | _（你的名字）_ |
| 职业/身份 | _（如：学生、程序员、设计师……）_ |
| 所在城市 | _（城市名）_ |
| 常用写作场景 | _（如：工作汇报、朋友圈文案、小说创作……）_ |

## ✍️ 风格偏好
- **喜欢的风格**：简洁有力 / 细腻感性 / 幽默风趣 / 严谨理性
- **反感的写法**：堆砌辞藻、说教感强、过于口语
```

### 3.4 完成后的文件结构

```
你的工作空间/
└── .workbuddy/
    └── writer/
        ├── knowledge-base.md        # （必选）知识库
        └── user-profile.md          # （必选）用户画像
```

---

## 四、验证部署

### 4.1 快速测试

在 AI 对话中输入：

```
你是谁？介绍一下自己。
```

如果 Writer 以作家人称回复，说明技能加载成功。

### 4.2 写作测试

```
帮我写一段关于秋天的短文，200字左右。
```

会看到 Writer 运用知识库中的素材进行创作，并附带创作思路说明。

### 4.3 学习测试

```
去学习一些素材。
```

Writer 会执行第一轮学习流程：搜索网络 → 提炼精华 → 入库 → 汇报。

---

## 五、常见问题

### Q：技能没有被触发怎么办？

**A**：检查以下两点：
1. 确保 `SKILL.md` 位于 `~/.workbuddy/skills/writer/` 目录下
2. 如果是从 GitHub 克隆的，检查目录路径是否正确
3. 重启 CodeBuddy / WorkBuddy 后重试

### Q：Writer 没有读取我的知识库？

**A**：确保 `.workbuddy/writer/knowledge-base.md` 文件存在。Writer 启动时会自动读取，如果文件不存在会自动创建空模板。

### Q：学习时出现网络错误？

**A**：Writer 的学习功能依赖网络搜索。请检查：
- 网络连接是否正常
- `WebSearch` 和 `WebFetch` 工具是否可用
- 是不是某些网站被反爬拦截了（可以换个主题试试）

### Q：如何重置知识库？

**A**：直接删除或重命名 `.workbuddy/writer/knowledge-base.md` 文件，Writer 会在下次启动时自动创建新的空知识库。

### Q：如何更换用户画像？

**A**：随时编辑 `.workbuddy/writer/user-profile.md` 即可。更新完告诉 Writer "我的画像更新了"，它会重新读取。

---

## 六、更新与维护

### 6.1 更新 Skill 定义

```bash
# 从仓库拉取最新版本
cd ~/.workbuddy/skills/writer
git pull

# 或者从 GitHub 下载新版 SKILL.md 替换
cp ~/Downloads/new-SKILL.md ~/.workbuddy/skills/writer/SKILL.md
```

### 6.2 升级知识库模板

知识库会随使用自动增长。如果你想用最新的模板结构重新开始：

```bash
# 备份现有知识库
cp .workbuddy/writer/knowledge-base.md .workbuddy/writer/knowledge-base.backup.md

# 复制新的模板
cp data/knowledge-base.md .workbuddy/writer/
```

### 6.3 清理旧记忆

`memory/` 目录存储了会话记录，定期清理不会影响 Writer 功能：

```bash
# 查看记忆文件大小
ls -lh .workbuddy/memory/

# 删除超过 30 天的记忆
find .workbuddy/memory/ -name "*.md" -mtime +30 -delete
```
