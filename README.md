# Fero-Skill

跨平台 Agent Skills 仓库，遵循开放的 [Agent Skills (`SKILL.md`)](https://agentskills.io) 规范，同时兼容 **Antigravity**、**OpenAI Codex** 和 **Claude Code**。

## 目录结构

```text
Fero-Skill/
├── README.md                  # 仓库说明与三端安装方式
├── AGENTS.md                  # 在本仓库新建/修改 Skill 的协作规范
├── skills/                    # 正式 Skill 集合（每个子目录为一个独立 Skill）
│   └── <skill-name>/
│       ├── SKILL.md           # 必需：YAML frontmatter + 指令正文
│       ├── references/        # 可选：按需加载的参考文档与规范细则
│       ├── scripts/           # 可选：辅助脚本
│       └── assets/            # 可选：模板、静态素材等
├── templates/                 # Skill 脚手架模板（放在 skills/ 外以避免被误加载）
│   └── skill-template/
└── tmp/                       # 本地草稿与待整理资料（不纳入 Git）
```

## Skill 清单

| Skill | 说明 | 状态 |
| :--- | :--- | :--- |
| [agents-md](skills/agents-md/SKILL.md) | 项目级 `AGENTS.md` 新建、审阅、补强与瘦身（默认内置意图分级写操作门禁、文档受众分工去重、上下文对齐/规则可讨论与先总后分沟通护栏） | 可用 |
| [project-org](skills/project-org/SKILL.md) | 通用软件/轻量项目的初始化、已有项目改造与巡检（`docs/spec.md` + `docs/plan.md` + `AGENTS.md`） | 可用 |
| [repo-cleanup](skills/repo-cleanup/SKILL.md) | 存量仓库的死代码清理、历史中转壳拆除、架构对称性/生僻命名/脆弱硬编码治理与跨文件模块拆解重构，以及基于定型代码的文档单向去重与事实对齐（通用与科研项目皆宜） | 可用 |
| [research-org](skills/research-org/SKILL.md) | 科研与论文项目的仓库初始化、改造、巡检与匿名库/公开库全英文分层发布验证（`release/` + `internal/` + `paper/` 及 `plan/explorations/failures` 三件套） | 可用 |
| [teach](skills/teach/SKILL.md) | 苏格拉底式启发提问教学：先备课给大纲确认，再分 3–7 幕一问一答推进、三级纠偏引导，最后串联总结与随堂检验 | 可用 |

## 编写约定（三端兼容）

1. **命名规范**：文件夹名与 `SKILL.md` 中的 `name` 必须完全一致，仅使用小写字母、数字和连字符（`a-z`、`0-9`、`-`），不超过 64 个字符。
2. **必填元数据**：`SKILL.md` 顶部必须包含 YAML frontmatter，且 `name` 与 `description` 均不可省略（`description` 需写清**做什么**和**何时触发**）。
3. **渐进式披露**：`SKILL.md` 保持精炼，详细规则、长模板与参考资料放入 `references/` 或 `assets/`，在 `SKILL.md` 中通过相对路径按需引用。
4. **避免平台绑定**：正文使用自然语言描述操作，不硬编码单一平台的工具名（如 `Bash`、`Edit`）或专属参数占位符（如 `$ARGUMENTS`）。

## 安装与使用

### 方式一：把仓库链接直接发给 Agent 自动安装

在 Antigravity、OpenAI Codex 或 Claude Code 中直接发送本仓库链接即可（默认安装到全局；若只需在当前项目生效，对话中额外说明即可）：

> 请帮我安装 `https://github.com/feroooooo/Fero-Skill` 中的 Skill。

给 Agent 的安装约定：
- 仅安装根目录 `skills/<skill-name>/` 下的正式 Skill，**不要**安装 `templates/` 或 `tmp/`。
- **默认安装到全局目录**；仅当用户明确指定安装到当前项目时，才写入项目级目录。
- 按下表路径复制或软链接，或优先使用下方 CLI 工具安装。

### 方式二：通过 CLI 一键安装（推荐）

使用通用的 `skills` CLI（Node.js）或 GitHub CLI（`v2.90+`）直接从 GitHub 安装：

```bash
# 全局安装（默认推荐，交互选择 Skill 与目标工具）
npx skills add feroooooo/Fero-Skill -g

# 仅全局安装单个指定 Skill
npx skills add feroooooo/Fero-Skill --skill <skill-name> -g

# 若只需安装到当前项目，去掉 -g 即可
npx skills add feroooooo/Fero-Skill

# 或使用 GitHub CLI
gh skill install feroooooo/Fero-Skill
```

### 方式三：本地克隆后手动复制 / 软链接

将 `skills/<skill-name>` 复制或软链接到对应工具的目录中：

| 工具 | 全局目录（默认） | 项目级目录（按需） |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/<skill-name>` | `.agents/skills/<skill-name>` |
| **OpenAI Codex** | `~/.codex/skills/<skill-name>` | `.agents/skills/<skill-name>` |
| **Claude Code** | `~/.claude/skills/<skill-name>` | `.claude/skills/<skill-name>` |

#### Windows (PowerShell) 目录联接示例

使用目录联接（Junction，无需管理员权限）将单个 Skill 接入全局目录：

```powershell
# 示例：以 my-skill 为例
$skill = "my-skill"
$src = "$PWD\skills\$skill"

# Antigravity
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills" | Out-Null
New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\$skill" -Target $src

# Codex
New-Item -ItemType Directory -Force "$HOME\.codex\skills" | Out-Null
New-Item -ItemType Junction -Path "$HOME\.codex\skills\$skill" -Target $src

# Claude Code
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
New-Item -ItemType Junction -Path "$HOME\.claude\skills\$skill" -Target $src
```

#### macOS / Linux 软链接示例

```bash
SKILL="my-skill"
SRC="$PWD/skills/$SKILL"

mkdir -p ~/.gemini/config/skills ~/.codex/skills ~/.claude/skills
ln -s "$SRC" ~/.gemini/config/skills/"$SKILL"
ln -s "$SRC" ~/.codex/skills/"$SKILL"
ln -s "$SRC" ~/.claude/skills/"$SKILL"
```
