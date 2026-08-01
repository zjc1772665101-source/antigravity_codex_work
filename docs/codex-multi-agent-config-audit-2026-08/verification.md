# Verification

## 公开包交付前检查

在本目录完成以下检查：

1. `git status --short --branch`：确认只新增或修改本公开文档目录，未触碰仓库既有文件。
2. 暂存后由主代理运行 `git diff --cached --check`：检查空白和补丁格式问题。
3. `rg -n -I '<PERSON_NAME>|<WINDOWS_USER>|<REPOSITORY_OWNER>|[A-Z]:[\\\\/]' docs/codex-multi-agent-config-audit-2026-08`：直接扫描尚未暂存的目录；实际发布前应把占位符替换成组织自己的保密词表。
4. `rg -n -I '<PRIVATE_MARKER>|<SESSION_MARKER>|<CREDENTIAL_MARKER>' docs/codex-multi-agent-config-audit-2026-08`：人工复核候选词；目录内 `.gitignore` 的屏蔽模式仅用于防止误提交。
5. 逐个读取 Markdown，确认标题层级、相对链接和表格闭合。
6. 统计每个文件行数，写入交付报告；不把任何真实备份摘要或原始记忆复制到仓库。
7. 检查公开示例中的每个代理派发是否同时包含 `model` 和 `reasoning_effort`，并检查递归要求、`requested/accepted/effective` 说明。

## 结果记录

- 基线文件数：12 个内容文件、339 行；本轮新增两个公开脱敏说明文件并更新导航、决策、发现、验证和示例。
- 身份、固定盘符和 secret-shaped 候选扫描：无命中。
- Markdown 相对链接：目标存在；官方来源链接：全部使用 HTTPS。
- 工作树边界：只有 `docs/codex-multi-agent-config-audit-2026-08/` 目录新增或修改内容。
- 记忆：只公开更新说明，不包含原始摘要；插件：只公开 no-change 决策，不包含缓存路径或版本快照详情。

## 复核限制

发布后的分支、commit 和 PR 由 GitHub 元数据记录；本文只验证文档的脱敏范围和结构完整性。仓库平台的 secret scanning/push protection 仍应作为发布流程中的服务端复核。`effective` 模型信息若未由运行时返回，则不能由本地文档验证。
