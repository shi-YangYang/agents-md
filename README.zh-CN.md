# agents-md

[English](README.md) · 简体中文

一套适用于新旧软件项目的编码 Agent 协作规范，由一份主文件和六份专项规范组成。

## 在项目中使用

将 [project/](project/) 中的七份文件复制到目标项目的以下位置。若已有同名文件，请合并规则，不要直接覆盖。每个 Agent 启动时都必须完整阅读 `AGENTS.md` 和六份专项规范，不按任务类型选读。

| 源文件 | 目标位置 | 主要内容 |
| --- | --- | --- |
| [project/AGENTS.md](project/AGENTS.md) | `AGENTS.md` | 启动必读、Agent 分工、通用开发约束、验证与交付 |
| [project/project-setup.md](project/project-setup.md) | `.ai/rules/project-setup.md` | 新项目初始化与已有项目接入 |
| [project/spec-workflow.md](project/spec-workflow.md) | `.ai/rules/spec-workflow.md` | 需求规格、决策、交接、验收与返工 |
| [project/git-workflow.md](project/git-workflow.md) | `.ai/rules/git-workflow.md` | Git 授权、分支、提交、推送、PR 与同步 |
| [project/readme-writing.md](project/readme-writing.md) | `.ai/rules/readme-writing.md` | README 写作与项目文档维护 |
| [project/frontend-design.md](project/frontend-design.md) | `.ai/rules/frontend-design.md` | 界面文案与布局、UI 组件复用和交互一致性 |
| [project/backend-design.md](project/backend-design.md) | `.ai/rules/backend-design.md` | 业务建模、模块边界、接口契约、服务层职责与数据库设计 |

第一次使用时，可以这样向 Agent 提需求。

> 阅读 AGENTS.md，再看看现有的设置页。我想让用户能恢复默认设置。请先拟一份验收标准，我们确认未保存的修改该怎么处理后再动手。

[MIT 许可证](LICENSE)
