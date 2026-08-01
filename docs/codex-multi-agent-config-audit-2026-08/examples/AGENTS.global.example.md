# Example: global AGENTS.md

这是可迁移的最小示例，不是任何机器的原始文件。请按产品版本、组织政策和实际 Shell 工具复核。

## Shell and safety

- Windows-native tools use the configured PowerShell 7 executable; set UTF-8 explicitly for text files.
- Do not mix PowerShell syntax with POSIX Bash syntax.
- Keep credential-bearing directories restricted; do not grant broad access for convenience.
- Treat sandbox and interactive-user environment differences as a verification gate.

## Local file tools

- Prefer the local file-inspection tool for absolute-path reads, searches and mechanical replacements.
- Follow the tool's declared shell semantics; FastCtx `run` and `run_background` are POSIX Bash.
- Use a patch tool for semantic rewrites and preserve unrelated user changes.

## Multi-agent policy

- Use a multi-agent workflow when the user asks for it or when the task has independent directions, meaningful risk or uncertainty; handle simple single-step tasks directly.
- The primary agent owns decomposition, dispatch, final review and synthesis; assign exclusive write ownership to avoid overlapping edits.
