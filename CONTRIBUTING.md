# 贡献指南

欢迎提交中文 Issue / PR 修正规则错漏、补充通用规则与完善文档。UiloOrg 维护者负责分诊、评审与发版，不设 CLA。

## 提交前

- 运行 `pnpm exec uilo-agents-md check --only rules`，确认 frontmatter、ID、文件名、正文长度与规则预算通过。
- 规则文件使用英文 kebab-case 文件名；frontmatter 仅使用 Agent Skills 字段（`name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools`），`metadata` 仅字符串键值；`name` 必填且唯一（推荐英文 kebab-case，可按语言本地化），`description` 写做什么 + 何时使用；单文件不超过 25 KB。
- 只提交通用工程规则：不接受凭据、内部域名/端口/路径/部署拓扑、私有配额、真实用户信息、未发布产品参数或私有定制规则。
- 外部提交必须签署 DCO 1.1：

  ```bash
  git commit -s -m "docs: 说明本次变更"
  ```

## 公开规则与配对 PR

- 当前中文公开仓是中文协作入口；英文仓完成翻译与配对评审并公开后，所有公开规则变更都必须在全部已支持语言公开仓提交同主题、同相对路径、同文档 ID 的配对 PR（`name` 可按语言本地化），并互相链接。
- 语义改动、阈值/步骤调整与拼写、术语、链接、格式修订均需配对 PR；不允许只合并单一语言。
- 每个 PR 至少 1 名维护者评审；安全相关规则页需安全评审；合并前 CI 必须通过并与目标分支保持最新。

## CI 检查

- 每个公开规则仓（父仓与主题仓）包含 `.github/workflows/rules-ci.yml`、`.github/scripts/rules-ci.mjs` 与 `.github/rules-ci.json`。
- CI 执行：规则文件 frontmatter/英文规范文件名/重复名称/大小/敏感信息检查；PR 提交的 DCO `Signed-off-by` 检查；多语言配对检查。
- 多语言配对检查按 `rules-ci.json` 的 locale 清单启用其他语言后生效：校验同 `Change-Id` 的配对 PR 存在（open/draft/merged 均可，closed 未合并拒绝），并比较规范化后的变更规则文件集合；**不读取对侧 CI、评审或合并状态**，避免双向等待导致无法通过；某侧已合并时对侧仍可通过。
- 新增语言仓必须复制同一组 CI 文件并配置本仓 locale 与对侧仓库；启用配对必需检查后应把 `rules-check` / `l10n-paired` 配置为 `main` 分支保护的必需检查。

## 评审与发版

- 维护者在 3 个工作日内完成分诊；长期未处理或配对缺失的 PR 进入 `l10n-drift` 跟踪。
- 规则变更合并后由维护者按主题同步父仓 submodule 指针并按需打 tag / 发布。
- 发布前检查全部公开仓无敏感信息、许可证与治理文件齐全、`.gitmodules` 仅使用 HTTPS。

## 安全问题

漏洞、密钥、真实凭据或内部信息不要公开讨论，请按 [SECURITY.md](SECURITY.md) 私密上报。
