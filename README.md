# Agent Rules（中文公开主仓）

面向 AI 编码代理的开放工程规则，当前目录包含 10 个主题规则；各主题公开注册状态以 `.gitmodules` 与维护文档为准。本仓是中文公开主仓与中文协作入口，接受中文 Issue / PR；英文公开版本需完成全文翻译、配对评审与脱敏后再开放。

- AGENTS.md Builder 文档站：[中文](https://uiloorg.github.io/cli/zh-CN/guide/agents-md/)
- 工具参考：[`uilo-agents-md`](https://uiloorg.github.io/cli/zh-CN/cli/cli-agents-md)
- 贡献流程：[CONTRIBUTING.md](CONTRIBUTING.md) · 安全披露：[SECURITY.md](SECURITY.md) · 行为准则：[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

## 主题

| 主题 | 中文仓库 | 范围 |
| --- | --- | --- |
| core | https://github.com/UiloOrg/agent-rules-core-zh | 文档体系、文档维护、任务执行、知识沉淀与最小引导保护 |
| engineering | https://github.com/UiloOrg/agent-rules-engineering-zh | 代码规范、函数拆分、架构与仓库、版本与兼容、配置体系、代码注释、命令行与脚本执行、审查与依据、版本控制、用户文案与日志 |
| testing | https://github.com/UiloOrg/agent-rules-testing-zh | 测试框架、测试环境与纪律、自动化与浏览器操作、覆盖率、发布前必测 |
| frontend | https://github.com/UiloOrg/agent-rules-frontend-zh | 样式、组件、文档与示例、国际化、页面、浮层、移动端、状态与骨架屏 |
| release | https://github.com/UiloOrg/agent-rules-release-zh | 发布与更新、运维与发布 |
| workspace | https://github.com/UiloOrg/agent-rules-workspace-zh | 批处理与子代理并发协作 |
| security | https://github.com/UiloOrg/agent-rules-security-zh | 安全基线、安全与签名、凭据与密钥、数据与隐私 |

## 安装

挂载父仓与全部公开主题：

```bash
git submodule add https://github.com/UiloOrg/agent-rules-zh.git docs/agents
git submodule update --init --recursive
```

只挂载某个主题：

```bash
git submodule add https://github.com/UiloOrg/agent-rules-core-zh.git docs/agents/core
```

同一 workspace 只挂载一种语言版本；不要同时挂载中文仓与未来的英文仓，避免同 ID 重复索引。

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

- frontmatter 只使用 Agent Skills 字段（`name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools`），`metadata` 仅字符串键值；非规则文档通过 `metadata.relatedRules` 关联规则。
- 规则文件保持单一主题、单文件 25 KB 以内；inline 规则默认从按需索引排除，`always` 规则自动排除。
- 公开规则不包含凭据、内部基础设施、私有配额或未发布产品参数。
- 外部提交使用 `git commit -s`（DCO 1.1）；所有公开规则变更须同步提交全部已支持语言公开仓的配对 PR。

## 许可证

- 规则文档与 README：CC BY 4.0，见 [LICENSE](LICENSE)。
- 脚本与配置：MIT，见 [LICENSE-CODE](LICENSE-CODE)。
- TASL 归属：UiloOrg contributors，https://github.com/UiloOrg/agent-rules-zh
