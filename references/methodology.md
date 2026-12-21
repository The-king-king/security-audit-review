# 安全审查方法和标准映射

## 证据链

安全结论应能写成：

```text
攻击者可控输入 -> 敏感汇点 -> 缺失安全控制 -> 影响安全属性 -> 可利用前提
```

如果缺少其中一环，应降低为设计风险或待验证事项，不要用推测替代代码证据。

## 常见类别

| 类别 | 重点问题 | 常用映射 |
| --- | --- | --- |
| 命令注入 | 输入是否拼入 shell、远程命令或脚本 | CWE-78；OWASP Injection |
| 路径/文件问题 | 路径穿越、任意文件、解压和符号链接 | CWE-22、CWE-73、CWE-434 |
| SSRF | 服务端是否代用户访问可控 URL；是否限制解析地址、重定向和出站网络 | CWE-918；OWASP API7 |
| 对象级越权 | 只校验 ID 存在，未校验 Company/Project/Owner | OWASP API1；CWE-862 |
| 属性/功能越权 | 返回或修改超出角色范围的字段、动作 | OWASP API3/API5；CWE-863 |
| 凭据 | 生产路径中硬编码、复用、明文落盘或进入命令行 | CWE-798、CWE-522 |
| 敏感信息泄露 | Token、密码、私钥、Query、响应和日志暴露 | CWE-200、CWE-532 |
| 完整性/签名 | 只签部分字段、接受未验证的回调或上传参数 | CWE-345、CWE-347 |
| 资源消耗 | 请求体、批量、分页、并发、超时、重试和响应无上限 | CWE-400、CWE-770；OWASP API4 |
| 异常和崩溃 | 外部输入可触发 panic、未处理异常或进程退出 | CWE-248、CWE-754 |
| 配置暴露 | profiling、configz、metrics、调试端点缺乏认证或网络隔离 | OWASP API8；ASVS V14 |
| 未鉴权暴露服务 | 监听 `0.0.0.0`/`::` 或端口对外可达，缺少认证、默认放行或免登录白名单过宽 | CWE-306、CWE-1327；OWASP API8；ASVS V1/V2/V4 |
| 高权限运行与提权 | 暴露服务以 root/`CAP_*` 运行，匿名或低权限输入可改配置、执行命令或写系统文件 | CWE-250、CWE-269、CWE-862；OWASP API5；ASVS V4 |
| WebSocket/Origin | 带身份上下文的连接是否严格校验 Origin 和握手权限 | ASVS V3/V4；CSRF 类控制 |

## 参考标准

- CWE：描述代码根因，例如 [CWE-918](https://cwe.mitre.org/data/definitions/918.html)、[CWE-78](https://cwe.mitre.org/data/definitions/78.html)、[CWE-798](https://cwe.mitre.org/data/definitions/798.html)、[CWE-306](https://cwe.mitre.org/data/definitions/306.html)、[CWE-1327](https://cwe.mitre.org/data/definitions/1327.html)、[CWE-250](https://cwe.mitre.org/data/definitions/250.html)。
- OWASP API Security Top 10：对象授权、属性授权、资源消耗、功能授权、SSRF、配置错误等 API 风险分类。
- OWASP ASVS：认证、会话、访问控制、输入校验、错误处理、数据保护、通信和配置的可验证要求。
- NIST SSDF SP 800-218：将安全需求、代码审查、漏洞响应、验证和防止复发纳入软件研发流程。
- OWASP SSRF Prevention Cheat Sheet：优先 allowlist；无法 allowlist 时拒绝回环、私网、链路本地、元数据等目标，并重新校验 DNS 和重定向。

标准用于解释根因和应有控制，不是自动判漏洞规则。最终结论必须结合角色、部署拓扑、网络隔离和业务必要性。

## 典型判断

### SSRF

成立条件通常是：用户可控 URL，受信服务实际发起请求，目标限制不足，且服务网络权限高于用户。业务必须支持任意外部下载时，应记录为条件性风险，并检查 egress allowlist、代理和重定向校验。

### 越权

成立条件通常是：用户控制对象 ID 或字段，服务只检查对象存在或动作角色，没有校验对象的租户、项目或授权关系。若所有查询都经过统一授权层，应把它作为补偿控制记录。

### 硬编码凭据

生产代码、初始化逻辑、脚本或配置中的固定管理员凭据通常应建单；测试目录中的 fixture 只有在进入生产路径或可被部署读取时才升级为漏洞。

### DoS

需要证明单个请求或少量请求能够消耗未受限的内存、CPU、连接、磁盘或任务队列。仅有“可能很慢”不足以建安全 Issue。

### 未鉴权暴露端口

成立条件通常是：监听地址或端口映射允许非受信网络访问，入口缺少认证或存在默认放行/过宽白名单，匿名请求能触发敏感操作（命令执行、配置或 systemd 修改、容器运行时 socket 调用、服务重启等），且进程以 root 或足够高的权限运行。若仅端口暴露但没有特权操作路径，或已有网络隔离，应降级为条件性漏洞或设计风险；第三方组件默认端口（如 metrics、agent、管理端口）需核实部署配置，不能只凭端口号判定。
