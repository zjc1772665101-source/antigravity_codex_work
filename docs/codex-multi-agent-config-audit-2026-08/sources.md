# Sources

下列资料用于理解产品加载顺序、记忆更新边界、技能/插件概念和公开发布安全要求。链接指向官方文档；具体行为仍应以当前产品版本和本地工具声明为准。

| 来源 | 用途 | 证据等级 |
| --- | --- | --- |
| [AGENTS.md 自定义指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md) | 解释用户级和项目级规则的发现、合并与作用域 | Official reference |
| [Memories](https://learn.chatgpt.com/docs/customization/memories.md) | 说明生成记忆、更新入口和长期偏好的边界 | Official reference |
| [Skills](https://developers.openai.com/plugins/concepts/skills.md) | 说明技能作为可复用行为说明的概念 | Official reference |
| [Plugins](https://learn.chatgpt.com/docs/plugins.md) | 说明插件安装、能力来源和管理思路 | Official reference |
| [GitHub secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning) | 解释公开仓库提交前的敏感信息检测 | Official reference |
| [GitHub push protection](https://docs.github.com/en/code-security/secret-scanning/working-with-secret-scanning-and-push-protection/push-protection-for-repositories-and-organizations) | 解释推送时阻断已识别凭据的保护机制 | Official reference |

## 证据边界

- **Observed**：本次审查对本地文件、目录、尺寸和工具输出的记录。
- **Inferred**：结合官方文档得出的风险判断或推荐流程。
- **Not published**：原始配置、备份内容、个人记忆、真实路径、凭据及会话级信息。

公开包不宣称官方文档覆盖本机所有实现细节；产品更新后应重新验证加载顺序、插件来源和运行时限制。
