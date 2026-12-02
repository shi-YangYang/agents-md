# agents-md

[English](README.md) · 简体中文

一套可在新旧软件项目中复用的编码 Agent 协作规范，约定如何明确需求、实施修改并按约定验收。项目可按需采用配套的前端界面与组件规范、后端系统架构与设计规范。

## 在项目中使用

将文件复制到目标项目的以下位置，路径均相对于项目根目录。若目标文件已存在，请将适用条款合并到项目原有规范中。

| 源文件 | 目标位置 | 主要内容 |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | `AGENTS.md` | 项目接入、需求规格、Agent 分工、验证与 Git 工作流 |
| [frontend-design.md](frontend-design.md) | `.ai/rules/frontend-design.md` | 界面文案与布局、UI 组件复用和交互一致性 |
| [backend-design.md](backend-design.md) | `.ai/rules/backend-design.md` | 业务建模、模块边界、接口契约、服务层职责与数据库设计 |

第一次使用时，可以这样向 Agent 提需求。

> 阅读 AGENTS.md，再看看现有的设置页。我想让用户能恢复默认设置。请先拟一份验收标准，我们确认未保存的修改该怎么处理后再动手。

[MIT 许可证](LICENSE)
