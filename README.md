# 小红书起号顾问（redbook-account-launch）v1.0

配套《小红书从零起号》册子的专用 Agent Skill。通过渐进式轻量访谈，完成「个人真实筹码 × 小红书供需缺口」匹配，帮你敲定细分赛道、搭好 3 个固定内容栏目，并直接陪产首批 3 篇可发布笔记草稿（彻底拒绝填 40 行大表与 AI 假大空代写）。

- **GitHub 仓库**：https://github.com/Newdvn2025/redbook-account-launch
- **直接下载标准 ZIP 技能包**：https://github.com/Newdvn2025/redbook-account-launch/releases/latest/download/redbook-account-launch.zip
- **配套方法论阅读**：https://knowledge.aigchong.cn/topics/rednote/

## 目录结构

```text
redbook-account-launch/
├── SKILL.md                   # Skill 主入口（触发描述、状态恢复、四阶段与 G1-G3 关口）
├── README.md                  # 安装与启动说明
├── references/
│   ├── methodology.md         # 小红书搜推双引擎、供需交叉切法、三栏目与变现匹配矩阵
│   ├── agent-rules.md         # 教练访谈准则、五类事实标签、高频卡点纠偏与关口细则
│   └── review.md              # 交付前审核清单（去 AI 塑料腔黑名单、首图标题与违规词检查）
└── assets/
    └── templates.md           # 状态台账与三大核心交付物模板（STATE / POSITIONING / FIRST-3-NOTES）
```

## 安装方式

请保留完整的 `redbook-account-launch` 文件夹（不要只单独复制一个文件，以便 Agent 按需读取 `references/` 和 `assets/`）：

- **一键命令行安装（支持 Agent Skills CLI 的环境）**：
  ```bash
  npx skills add Newdvn2025/redbook-account-launch
  ```
- **WorkBuddy / 支持 ZIP 导入的客户端**：从 GitHub Releases 下载 [redbook-account-launch.zip](https://github.com/Newdvn2025/redbook-account-launch/releases/latest/download/redbook-account-launch.zip)，在客户端技能管理中直接导入 ZIP，或解压后放入技能目录。
- **Codex / Antigravity / 通用 `.agents` 规范客户端**：
  ```bash
  git clone https://github.com/Newdvn2025/redbook-account-launch.git .agents/skills/redbook-account-launch
  ```
- **Claude Code**：
  ```bash
  git clone https://github.com/Newdvn2025/redbook-account-launch.git .claude/skills/redbook-account-launch
  ```
- **TRAE 等支持项目技能的 IDE**：下载仓库或 ZIP，将整个 `redbook-account-launch` 文件夹放入客户端技能目录。
- **网页版对话工具（无本地技能目录时）**：将 `SKILL.md` 发送给 AI 开启对话；需要深度拆解或交付模板时，按需把 `references/methodology.md` 与 `assets/templates.md` 一并附给它。

## 启动示例

安装后打开你的工作区，直接发送下面这段话即可启动：

> 请使用 `redbook-account-launch` 帮我从零规划一个小红书账号。我目前的工作/背景是【简单说一句你的职业或正在做的事】，想做这个号主要是为了【副业变现 / 个人 IP / 给业务引流】。你先按第一阶段向我提问，每次问我一两个关键问题就行，我们一步步把赛道和前 3 篇笔记定下来。
