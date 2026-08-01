# Codex 多代理配置审查（公开脱敏版）

本目录记录一次针对 Codex 指令链、工作区规则、记忆摘要、插件状态和多代理调度契约的审查与优化。文档只保留可复用的方法、证据类型和最终选择，不包含个人标识、私有路径、凭据、原始配置或记忆原文。

## 背景与目标

审查目标是降低每个任务固定携带的上下文，消除 Shell 语义歧义，并保留足够的安全边界和多代理能力。范围包括：

- 用户级与工作区级 `AGENTS.md`；
- 一个配置说明/归档子目录的局部规则；
- `memory_summary.md` 的压缩请求；
- 本机插件状态和旧/新来源并存问题；
- 多代理探索、执行、审查的可复用工作流。
- 每次（含递归）派发必须显式填写模型与推理强度的审计契约。

## 结论摘要

已选择：

1. 明确 Windows 原生工具、Local Coding Tools MCP 与 FastCtx POSIX Bash 的边界。
2. 在混合工作区加入“不是单一 Git 工作树”的边界规则。
3. 将配置归档子目录规则重写为少量目录专属安全规则。
4. 谨慎压缩全局和工作区 `AGENTS.md`，保留会改变执行行为的机器经验。
5. 以更新说明提交记忆摘要压缩请求，未直接覆盖生成记忆。
6. 核查插件来源后保持 no-change，避免误删仍可能被运行时引用的缓存。
7. 在轻量工作流上增加显式 `model`/`reasoning_effort` 调度契约；探索优先 Luna low，复杂执行优先 Luna xhigh。

未选择：

- 不公开原始 `config.toml`、完整个人记忆或备份材料；
- 不把所有任务强制成固定三阶段多代理流水线；
- 不把 Agent 模板或全局默认值当作显式调度参数的替代品；
- 不因看到旧插件缓存就直接删除目录或批量改写启用状态；
- 不上传任何凭据、真实用户名、工作区绝对路径、识别码或内部会话信息。

## 文档导航

- [findings.md](findings.md)：观察到的问题、证据等级和尺寸变化。
- [decisions.md](decisions.md)：最终选择、未选择事项和理由。
- [sources.md](sources.md)：官方资料与适用范围。
- [verification.md](verification.md)：扫描、结构检查和复核方法。
- [multi-agent-explicit-dispatch-contract.sanitized.md](multi-agent-explicit-dispatch-contract.sanitized.md)：递归显式调度、模型范围和 requested/accepted/effective 回传契约。
- [context-compression-manual.sanitized.md](context-compression-manual.sanitized.md)：工作区压缩手册的公开脱敏配套版本。
- [memory-compression-request.sanitized.md](memory-compression-request.sanitized.md)：公开版记忆压缩请求。
- [plugin-audit.sanitized.md](plugin-audit.sanitized.md)：公开版插件审查记录。
- [examples/](examples/)：可迁移的脱敏示例，不是本机原配置。

## 证据标记

- **Observed**：在本机文件、目录、工具输出或尺寸统计中直接观察到。
- **Inferred**：根据观察结果和产品文档推导出的风险或建议，仍需按具体运行时复核。
- **Not published**：刻意不写入公开仓库的私有内容。

示例中的 `<USER_HOME>`、`<WORKSPACE>` 和 `<PROJECT>` 只是占位符。公开包不代表某个具体用户或组织的完整安全基线，使用前应按实际产品版本和项目规则重新验证。
