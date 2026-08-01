# Findings

## 1. 固定上下文与规则重复

**Observed**：用户级规则曾约 6,495 字节，工作区根规则约 2,956 字节，配置说明子目录规则约 3,205 字节。子目录文件重复了全局 Shell、编码、权限和 Git 说明，因此进入该目录时会再次携带相同内容。

**Inferred**：最有价值的压缩不是删除所有历史经验，而是保留会改变执行行为的约束，删除长背景、重复示例和已由工具说明覆盖的内容。

**Not published**：完整记忆摘要、个人画像、历史日志和原始规则正文不在公开包中。

## 2. Shell 语义歧义

**Observed**：工作区说明曾笼统地把“Codex shell tools”描述为 Windows Shell；工具说明又规定 FastCtx `run` 和 `run_background` 使用 POSIX Bash。

**Decision**：将范围拆成两组：

- Windows 原生 Shell 工具和 Local Coding Tools MCP：PowerShell 语法；
- FastCtx `run` 与 `run_background`：遵循工具声明的 POSIX Bash 语义。

**Inferred**：显式写出工具边界可以减少代理把 PowerShell 命令传给 Bash，或把 Bash heredoc 传给 PowerShell 的概率。

## 3. 混合工作区边界

**Observed**：工作区根不是单一 Git 工作树，下面同时存在独立项目、构建输出、备份和临时目录。

**Decision**：要求 Git、构建、测试或清理前先定位确切的嵌套项目，读取最近的项目级 `AGENTS.md`，并保留无关项目与产物。

**Inferred**：该边界比把根目录当作统一仓库更安全，尤其能降低跨项目清理和错误 Git 操作的风险。

## 4. 记忆摘要

**Observed**：`memory_summary.md` 约 31,333 字节、271 行，是较大的固定上下文来源。

**Decision**：只提交一份压缩更新说明，让后续记忆整合机制重建摘要；本次未直接改写 `memory_summary.md`、`MEMORY.md` 或历史记录。

**Inferred**：压缩时应保留用户长期偏好、路由关键词和不可丢失的验证门槛，把易变状态标成“需实时复核”，并删除与 `AGENTS.md` 重复的安全规则。

## 5. 插件来源并存

**Observed**：本机发现旧的本地 marketplace 缓存与较新的 remote marketplace 缓存并存，版本和来源不完全一致；当前会话仍能看到来自新来源的能力。

**Decision**：插件分支采取 no-change，不直接删除缓存、不批量改写启用状态，也不上传缓存内容。

**Inferred**：应先在插件管理界面核对 Installed/Enabled/Source，明确禁用低频插件，再用新任务观察工具元数据变化；确认失效后才可隔离旧缓存。

## 6. 多代理规则

**Observed**：原建议担心模型路由、固定三阶段和独立审查会造成重复约束；优化后的策略只保留“任务确有独立方向或用户要求时再委派”和“主代理负责最终审查、明确写入所有权”两项原则。

**Decision**：公开示例使用通用的 Luna low/medium 探索、high/xhigh/max 执行等级，并声明这是示例路由，不是某台机器的硬编码配置。

**Not published**：不发布具体运行时令牌、内部线程标识、原始配置值或私有元数据设置。

## 7. 显式调度与运行时可见性

**Observed**：角色名、任务创建成功和模板默认值只能说明代理被创建，不能单独证明实际运行模型或推理强度。调度请求如果省略 `model` 或 `reasoning_effort`，也无法审计主代理到底请求了什么。

**Decision**：将显式字段要求写入 Skill、证据契约和 Agent 模板的职责边界，并递归适用于子代理创建子子代理。公开回传中区分 `requested`、`accepted`、`effective`；当前未暴露运行时证明时，`effective` 写 `not exposed`。

**Inferred**：该契约提高了请求和工具接受层面的可审计性，但不是工具层硬权限拦截器；模型路由的最终有效值仍需产品提供运行时 attestation 才能证明。

## 尺寸对比

| 表面 | 修改前 | 修改后 | 处理 |
| --- | ---: | ---: | --- |
| 用户级 `AGENTS.md` | 6,495 B | 3,696 B | 谨慎压缩，保留行为性安全边界 |
| 工作区根 `AGENTS.md` | 2,956 B | 2,204 B | 压缩并增加混合工作区边界 |
| 配置说明子目录 `AGENTS.md` | 3,205 B | 358 B | 重写为目录专属规则 |
| `memory_summary.md` | 31,333 B | 未直接改写 | 只提交压缩更新说明 |
| 插件状态 | 旧 local 与新 remote 并存 | no-change | 先核实真实安装状态 |
| 多代理调度 | 角色/模板可推断性不足 | 显式模型与推理字段 | effective 仍需运行时元数据 |
