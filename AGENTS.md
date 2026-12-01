# AGENTS.md

本仓库用于维护同时兼容 **Antigravity**、**OpenAI Codex** 和 **Claude Code** 的通用 Agent Skills。

## 新增或修改 Skill 的基本约束

1. **目录位置**：所有正式 Skill 放在 `skills/<skill-name>/` 下；模板保存在 `templates/`，不要把未完成模板放入 `skills/`。
2. **YAML Frontmatter**：
   - 每个 `SKILL.md` 必须以 YAML frontmatter 开头。
   - `name` 必填，仅限小写字母、数字和连字符（`a-z`、`0-9`、`-`），且与所在目录名完全一致。
   - `description` 必填，简明描述**功能**和**触发场景**，供模型在渐进式披露阶段判断是否激活。
   - 保持 frontmatter 仅使用跨平台通用字段（如 `name`、`description`），非必要不引入仅单平台生效的扩展字段。
3. **正文与资源拆分**：
   - `SKILL.md` 聚焦触发边界、核心流程与检查点；大段规范细节、示例和模板拆分到 `references/` 或 `assets/`，通过相对路径引用。
   - 指令尽量与具体工具实现解耦，不硬编码单一平台的工具名或专属占位符语法。
4. **同步索引**：新增、重命名或删除 Skill 后，同步更新根目录 `README.md` 中的 Skill 清单。
