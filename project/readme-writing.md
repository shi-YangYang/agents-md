# README 与项目文档规范

本规范适用于项目 README 和 `specs/README.md` 的阅读、创建与维护。其他规范直接引用本文件，不重复定义 README 规则。

## 1. README 阅读与项目理解

接入已有项目或理解项目使命时，必须先阅读现有 README，并结合业务代码、配置、产品文档及实际行为核对其中的信息。README 只能作为项目认知来源之一，不得将未经代码、配置或用户确认的信息当作事实；发现 README 与项目现状不一致时，应以可验证的项目事实为准，并判断是否需要按本规范更新。

维护已有 README 时保留有效内容、品牌资产和写作风格。按本次任务范围更新，避免无关改写。

## 2. 写作风格

面向项目使用者的 README 参考 DeepSeek Harness 的[英文版](https://github.com/deepseek-ai/deepseek-harness/blob/master/README.md)和[中文版](https://github.com/deepseek-ai/deepseek-harness/blob/master/README.zh.md)。Agent 可联网查阅原文。用简短、直接的语言说明项目能做什么、怎样开始使用，按实际需要组织章节，不照搬模板。

## 3. 首页开头

以项目名为一级标题，依次放语言切换（多语言时）、Banner、居中徽章和简介。**Banner 和徽章均为必需项**。Banner 使用仓库内的项目图片，以相对路径引用。

用一两段话说明项目是什么、能解决什么问题和最重要的特点。有独立文档时，紧接简介给出链接。

## 4. 正文

- **使用前须知**：只有预览状态、兼容性限制或安全事项会影响使用时，才在上手步骤前简要说明。
- **运行或使用**：先给出最简单的方式。写明前置条件，用代码块提供可复制的命令或最小示例，再说明成功后会看到什么。多种方式分小节介绍，例如先写直接运行，再写从源码运行。纯文档项目给出实际使用示例。
- **后续入口**：按需提供社区与支持、参与贡献、开发和引用等入口，已有指南直接链接。
- **许可证**：末尾注明实际授权情况，链接仓库中的许可证文件。未授权的项目标为 `UNLICENSED`。

## 5. 居中徽章（必需）

至少展示一个可核实的徽章，如许可证、发布版本或构建状态。将所有徽章放在同一个 `<p align="center">` 中横向排列，每个徽章用 `alt` 说明含义，并链接到对应的事实来源。

例如，采用 MIT 许可证且根目录有 `LICENSE` 文件的项目可写：

```html
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
</p>
```

## 6. 语言版本

默认提供英文 `README.md` 和简体中文 `README.zh-CN.md`。两版在标题下互设语言链接，保持功能说明、命令和示例一致。用户要求只维护一种语言时，使用 `README.md`。

## 7. 内容与配图

详细设计、API、部署和开发指南放在专门文档中，README 提供链接。截图或录屏仅在有助于理解用法时采用。架构默认用文字或列表说明，只有用户明确要求时才制作或插入架构图、流程图等示意图。

## 8. 验收

核对上手步骤和预期结果与项目实际行为是否一致，文档及语言链接是否有效，各语言版本的关键信息是否一致。检查渲染后的 Banner 和徽章是否正常加载、徽章是否整组居中，以及每个徽章的内容是否与链接指向的来源相符。

## 9. `specs/README.md`

`specs/README.md` 是 Agent 规格管理说明，不是面向项目使用者的产品 README。它应简洁说明 Spec 命名、生命周期、`spec.md` / `plan.md` / `acceptance.md` 的职责、PASS / FAIL 验收结果及返工规则。其内容应与 `spec-workflow.md` 的「Spec 目录与规范」和「返工规则」保持一致；相关流程变化时同步维护。

## 10. 其他项目文档

项目行为变化时，除按本规范判断 README 是否需要更新外，还应判断是否需同步 API 文档、配置说明、Examples、Deployment Guide、Migration Guide 及已有相关文档。

## 11. Agent 文档

`constitution/`、`specs/`、`.ai/decisions/`、`.ai/rules/`、`.ai/workflows/` 对应内容有重要变化时，同步维护。
