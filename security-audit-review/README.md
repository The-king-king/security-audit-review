# security-audit-review

一个用于 Codex 的安全审查 skill：把 API、控制器和服务端代码中的候选问题整理成可复核的证据链，并映射到 CWE、OWASP API Security Top 10、OWASP ASVS 和 NIST SSDF。

## 安装

将 `security-audit-review/` 目录复制到 `$CODEX_HOME/skills/`（通常是 `~/.codex/skills/`）：

```bash
cp -R security-audit-review "$CODEX_HOME/skills/"
```

然后在 Codex 中使用 `$security-audit-review`，或直接提出“审查这个项目的安全问题”。

## 输出内容

- 代码调用链和证据位置
- 攻击前提与受影响安全属性
- CWE / OWASP / ASVS 标准映射
- 补偿控制、误报边界和严重性判断
- 远程 Issue 去重与建单建议

## 目录

- `SKILL.md`：技能入口和审查流程
- `references/methodology.md`：标准映射与判定方法
- `references/checklist.md`：可执行检查清单
- `agents/openai.yaml`：Codex 界面元数据

## 许可

MIT
