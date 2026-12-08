# security-audit-review

一个用于 Codex 的安全审查 skill：把 API、控制器和服务端代码中的候选问题整理成可复核的证据链，并映射到 CWE、OWASP API Security Top 10、OWASP ASVS 和 NIST SSDF。

## 安装

仓库根目录就是完整 Skill。将仓库直接克隆到 `$CODEX_HOME/skills/security-audit-review`（`$CODEX_HOME` 通常是 `~/.codex`）：

```bash
mkdir -p "$CODEX_HOME/skills"
git clone https://github.com/The-king-king/security-audit-review.git "$CODEX_HOME/skills/security-audit-review"
```

然后在 Codex 中使用 `$security-audit-review`，或直接提出“审查这个项目的安全问题”。

## 输出内容

- 代码调用链和证据位置
- 攻击前提与受影响安全属性
- CWE / OWASP / ASVS 标准映射
- 补偿控制、误报边界和严重性判断
- 远程 Issue 去重与建单建议
- 按用户当次命令确定批次范围，不默认全仓扫描，不自动继承上一批范围
- 默认交付 `security-audit-report-YYYY-MM-DD-batch-NN.html` 自包含报告，并保留同名 Markdown 源文件
- HTML 以红色警示块标明非全局扫描范围、范围命令、排除项和未扫描范围
- 响应式目录、打印样式、覆盖限制和误报边界；无外部资源依赖

## 目录

- `SKILL.md`：技能入口和审查流程
- `references/methodology.md`：标准映射与判定方法
- `references/checklist.md`：可执行检查清单
- `references/reporting.md`：HTML/Markdown 交付、脱敏和验证规范
- `assets/report-template.html`：通用自包含 HTML 报告模板
- `agents/openai.yaml`：Codex 界面元数据

## 许可

MIT
