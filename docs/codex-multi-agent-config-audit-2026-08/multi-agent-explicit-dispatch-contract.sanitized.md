# 多代理显式调度契约（公开脱敏版）

本文件记录在轻量多代理工作流上增加的最小审计增强。它是可迁移的行为契约和示例，不是任何机器的原始配置，也不保证某个产品版本会暴露全部运行时元数据。

## 触发与裁剪

以下表达应触发多代理 Skill：

- `使用多代理策略`
- `使用多代理工作流`
- `使用多代理方式`
- `使用多子代理策略`
- `使用多子代理工作流`
- `使用多子代理方式`
- `使用多个子代理`

简单、单步、边界清晰的任务仍可直接完成，不因“文件会被修改”就机械派发。命中触发词后，Skill 规则是必须执行的工作规则，而非可有可无的建议。

## 阶段和模型范围

| 阶段 | 模型 | 推理强度 | 选择原则 |
| --- | --- | --- | --- |
| Explore | `gpt-5.6-luna` | `low` 或 `medium` | 默认 `low`；证据不足或歧义较大时用 `medium` |
| Execute | `gpt-5.6-luna` | `high`、`xhigh` 或 `max` | 清晰边界可用 `high`；复杂、跨域或高影响任务优先 `xhigh`；极难/高风险才用 `max` |

Explore 只读收集、定位、日志分析和初步核验；Execute 负责已确认范围内的修改、测试和验证；主代理负责拆分、调度、最终审查和汇总。独立 Review 代理是可选辅助，不代替主代理审查。

## 显式调度要求

每次 `spawn_agent` 都必须显式填写 `model` 和 `reasoning_effort`。不得用角色名、模板、父代理继承或全局默认值替代显式字段。

该要求递归适用：任何允许继续派发的代理在创建下一层代理时也必须填写两个字段；遗漏任一字段即为不合规。最大深度由运行配置约束；一个常见的保守设计是主代理 → 子代理 → 子子代理两层，禁止创建第三层。

### 合规请求示例

```json
{
  "agent_type": "explorer",
  "model": "gpt-5.6-luna",
  "reasoning_effort": "low",
  "fork_turns": "none",
  "task_name": "inspect_sources",
  "message": "只读定位相关文件，返回事实、风险和验证建议。"
}
```

```json
{
  "agent_type": "worker",
  "model": "gpt-5.6-luna",
  "reasoning_effort": "xhigh",
  "fork_turns": "3",
  "task_name": "implement_bounded_change",
  "message": "只修改明确归属的文件，运行指定测试并回传证据。"
}
```

子代理继续派发时，仍需重新写出 `model` 和 `reasoning_effort`，即使父代理已经显式设置过它们。

## Agent 模板的边界

通用 Agent 模板只规定职责，不固定推理强度。它应包含：

- 文件或模块所有权；
- 修改前检查和不重叠写入纪律；
- 不撤销、静默覆盖或回滚他人改动；
- 测试、验证和可复现命令；
- 变更文件、退出码、关键输出和未验证项的回传；
- 子子代理最大深度和递归显式调度要求。

模板中的 Luna 模型可以作为 fallback，但不能替代每次调用的显式模型字段；模板也不应固定 `reasoning_effort`。

## 调度审计字段

代理回传至少区分三种状态：

```text
requested:
  model: gpt-5.6-luna
  reasoning_effort: xhigh
accepted:
  spawn created: true
effective:
  model: not exposed
  reasoning_effort: not exposed
```

- `requested`：主代理提交给调度工具的参数。
- `accepted`：工具是否接受并创建任务，以及可核验的工具返回。
- `effective`：实际运行时模型和推理强度；只有产品运行时元数据明确暴露时才能填写具体值。

任务创建成功、任务昵称、任务 ID、角色名、模板默认值和 Skill 文本，都不能单独证明 `effective`。没有运行时证明时必须写 `not exposed`，不能把 requested 冒充成 effective。

## 运行参数与公开范围

`max_depth = 2`、`max_threads = 20`、模型目录版本等属于运行配置层；公开文档只说明设计约束，不上传原始 `config.toml`。公开包也不包含用户目录、令牌、Cookie、私钥、浏览器配置、完整日志、会话/线程标识或原始记忆。

## 验收清单

- [ ] 触发词命中后加载了多代理 Skill。
- [ ] 每次派发（含递归派发）显式填写 `model` 与 `reasoning_effort`。
- [ ] Explore 和 Execute 使用各自允许的 Luna 范围。
- [ ] 每个执行文件只有一个明确写入所有者。
- [ ] 主代理完成最终 diff、范围、安全和验证审查。
- [ ] 回传区分 requested、accepted、effective。
- [ ] 运行时元数据未暴露时写 `effective: not exposed`。
- [ ] 未将原始本机配置或敏感材料发布到公开仓库。
