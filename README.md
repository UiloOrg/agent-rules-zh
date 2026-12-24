# Agent Rules（中文公开主仓）

[English](https://github.com/UiloOrg/agent-rules) | 简体中文

面向 AI 编码代理的开放工程规则，按主题拆分为 9 个子仓。本仓是中文公开主仓与中文协作入口，接受中文 Issue/PR；任何公开规则变更都必须同步提交其他语言仓的配对 PR（当前为英文仓）并配对评审，英文公开版本维护在 [UiloOrg/agent-rules](https://github.com/UiloOrg/agent-rules)。

- AGENTS.md Builder 文档站：[中文](https://uiloorg.github.io/cli/zh-CN/guide/agents-md/) · [English](https://uiloorg.github.io/cli/guide/agents-md/)
- 工具参考：[`uilo-agents-md`](https://uiloorg.github.io/cli/zh-CN/cli/cli-agents-md)

## 主题

| 主题 | 中文仓库 | 范围 |
| --- | --- | --- |
| core | `agent-rules-core-zh` | 架构与仓库边界、代码与函数规范、版本与兼容、配置、规则体系与维护 |
| testing | `agent-rules-testing-zh` | 测试框架、测试环境与纪律、覆盖率、发布前必测 |
| frontend | `agent-rules-frontend-zh` | 样式、组件、文档与示例、国际化、页面、浮层、移动端、状态与骨架屏 |
| security | `agent-rules-security-zh` | 安全基线、签名、凭据与密钥、数据与隐私 |
| identity | `agent-rules-identity-zh` | 身份权限、应用与账号生命周期 |
| release | `agent-rules-release-zh` | 发布与更新、运维与发布 |
| desktop | `agent-rules-desktop-zh` | 桌面壳单实例、深链、窗口、通知、自启与多显示器 |
| api | `agent-rules-api-zh` | API 契约客户端、OpenAPI 生成与兼容 |
| workspace | `agent-rules-workspace-zh` | 批处理与子代理并发协作 |

## 安装

挂载父仓与全部主题：

```bash
git submodule add git@github.com:UiloOrg/agent-rules-zh.git docs/agents
git submodule update --init --recursive
```

只挂载某个主题：

```bash
git submodule add git@github.com:UiloOrg/agent-rules-core-zh.git docs/agents/core
```

## 接入 AGENTS.md Builder

`uilo-agents-md`（**AGENTS.md Builder**）是 `AGENTS.md` / `CLAUDE.md` 构建器：读取分层规则源，按 inline、必读门禁与下沉按需索引规则化输出入口文档，并提供只读校验。

安装 AGENTS.md Builder CLI：

```bash
pnpm add -D @uilo/cli-agents-md @uilo/config
```

在仓库根创建 `uilo.config.ts`（省略 `sources` 时使用默认源，其中已包含 `docs/agents/**/*.md`）：

```ts
import { defineUiloConfig } from '@uilo/config/docs';

export default defineUiloConfig({
  rules: {
    always: [],
  },
});
```

生成入口规则并校验：

```bash
pnpm exec uilo-agents-md build
pnpm exec uilo-agents-md check
```

`build` 默认生成 `AGENTS.md`，可在 `rules.outputs` 同时配置 `CLAUDE.md`；生成物按约定加入 `.gitignore`，不要手改。完整配置、默认源与 CI 用法见[规则文档站](https://uiloorg.github.io/cli/zh-CN/guide/agents-md/)。

AGENTS.md Builder 按 frontmatter `description` 判断读取哪些文档并生成项目入口规则；项目差异放 `docs/agents.custom/`（与公开规则同文件名、同文档 ID），仓库独立规则放 `docs/agents.project/`，不要直接改公开规则文件。

## 规则格式

- frontmatter 只使用 `name`（kebab-case）与 `description`（做什么 + 何时使用）。
- 规则文件保持单一主题、单文件 25 KB 以内。
- 公开规则不包含凭据、内部基础设施、私有配额或未发布产品参数。

## 许可证

规则文档与 README 使用 CC BY 4.0；脚本与代码使用 MIT。详见本仓 `LICENSE`、`LICENSE-CODE` 与 `CONTRIBUTING.md`。
