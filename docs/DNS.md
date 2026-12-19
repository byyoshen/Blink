# 为什么 IP 段要放在最后

配置 Blink 规则时，先放所有 App 的非 IP 段，再放所有 App 的 IP 段。
不要按「App A 域名 → App A IP → App B 域名」交错排列。

## 原因

域名规则可以直接按请求的主机名匹配。IP 规则需要目标 IP；客户端在尚不知道
真实 IP 时，可能先发起 DNS 查询。如果一个应走代理的域名先遇到会触发解析的
IP 规则，它就可能提前经过本地 DNS，影响 DNS 防污染和后续连接。

将非 IP 规则放在前面，可以让域名先确定路由。实际 DNS 查询发生在哪里，还取决于
客户端、Fake IP、代理协议和配置；仅仅调整规则顺序并不能替代正确的 DNS 设置。
对 CDN 服务来说，解析位置也可能影响分配到的节点与连接速度。

## 文件怎么选

每个 App 都会派生非 IP 段与（存在 IP 规则时的）IP 段视图：

| 文件 | 内容 | Surge 引用方式 |
| --- | --- | --- |
| `<App>-domainset.conf` | 该 App 的全部纯域名与域名后缀 | `DOMAIN-SET`（配 `extended-matching`） |
| `<App>-nonip.conf` | 仅当含关键词、UA 或进程名时额外产出，含完整非 IP 规则 | `RULE-SET`（配 `extended-matching`） |
| `<App>-ip.conf` | IP 段；没有 IP 规则的 App 不提供 | `RULE-SET`（配 `no-resolve`） |

纯域名 App 只提供 `-domainset.conf`；含关键词、UA 或进程名的 App 同时保留 `-domainset.conf`（供旧链接向后兼容，不产生 404）与 `-nonip.conf`（新配置只需引用 `-nonip.conf`，请勿将两者同时写入同一份配置）。上表的引用关键字针对 Surge；其他 Apple 客户端（Shadowrocket / Loon / Stash / Egern / Quantumult X）语法各不相同，请在 [Blink 门户](https://blink.wendylala.com/) 选择对应客户端后直接复制片段。引用类型写错可能没有明显报错，却无法按预期分流。

## 添加时检查这三件事

1. 将所有已选 App 的非 IP 段放在所有 IP 段之前；门户生成的片段已按这个顺序排列。
2. 保留门户给出的引用类型、格式和客户端支持的 `no-resolve` 设置，不要跨客户端照抄。
3. 导入后查看客户端日志，确认目标 App 命中了预期规则和策略，而非仅确认下载成功。

`no-resolve` 在前置 IP 规则位置用于避免待代理域名提前触发本地 DNS 解析；基线配置仅在最后一道兜底前的中国大陆 IP 规则放开本地国内加密 DNS 解析，使未收录的国内长尾网站直连而不绕道海外代理。各客户端的能力和语法不一致，不支持的字段不能通过改名硬加。

完整基线配置见 [Profiles](../Profiles/)，使用方式与来源许可见
[README](../README.md) 和 [第三方声明](../THIRD_PARTY_NOTICES.md)。
