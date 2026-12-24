# Agent Rules（中文公开源）

[English](https://github.com/UiloOrg/agent-rules) | 简体中文

面向 AI 编码代理的开放工程规则，按主题拆分为 9 个子仓。本仓是中文公开源与唯一规则编辑源，同时面向国内用户与项目接入；英文公开版本由同步流程生成并维护在 [UiloOrg/agent-rules](https://github.com/UiloOrg/agent-rules)。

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

规则构建器按 frontmatter `description` 判断读取哪些文档并生成项目入口规则；项目差异放 `docs/agents.custom/`（与公开规则同文件名、同文档 ID），仓库独立规则放 `docs/agents.project/`，不要直接改公开规则文件。

## 规则格式

- frontmatter 只使用 `name`（kebab-case）与 `description`（做什么 + 何时使用）。
- 规则文件保持单一主题、单文件 25 KB 以内。
- 公开规则不包含凭据、内部基础设施、私有配额或未发布产品参数。

## 许可证

规则文档与 README 使用 CC BY 4.0；脚本与代码使用 MIT。详见本仓 `LICENSE`、`LICENSE-CODE` 与 `CONTRIBUTING.md`。
