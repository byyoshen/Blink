<div align="center">

# Blink

**从一条规则，到整份配置。**

[![Blink Portal](https://img.shields.io/badge/Blink%20Portal-blink.wendylala.com-c85630?style=flat-square)](https://blink.wendylala.com/)

[打开门户](https://blink.wendylala.com/) · [DNS 与规则顺序](https://github.com/byyoshen/Blink/blob/main/docs/DNS.md) · [第三方声明](THIRD_PARTY_NOTICES.md) · [授权条款](LICENSE)

</div>

Blink 面向 Apple 生态六款代理客户端（**Surge**、**Shadowrocket**、**Loon**、**Stash**、**Egern**、**Quantumult X**），提供经审计的 App 专项分流规则与基线配置文件：一份规范（canonical）规则，确定性编译为六端原生格式。

> [!IMPORTANT]
> 仅供个人学习研究使用。使用前请阅读 [DISCLAIMER.md](DISCLAIMER.md) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
> **禁止以任何形式转载或发布至国内平台。**

---

## 快速开始

推荐直接通过 **[blink.wendylala.com](https://blink.wendylala.com/)** 使用，无需手拼语法：

1. **选择客户端与 App**：在门户选择你的客户端，挑选需要分流的 App 并按需调整策略。
2. **生成配置或规则段**：填入订阅链接（仅留存在本地浏览器内存）生成整份配置，或直接复制带正确 DNS 顺序的规则片段。
3. **导入使用**：通过门户可视化预览确认策略组结构后，一键导入或按内置六端导入指南完成配置；也可以直接从 [`Profiles/`](Profiles/) 获取基线配置。

---

## 定位与边界

| 维度 | Blink 做什么 | Blink 不做什么 |
| --- | --- | --- |
| **客户端范围** | 聚焦 Apple 六端（Surge / Shadowrocket / Loon / Stash / Egern / Quantumult X），建议使用各端当前稳定版 | 不再维护历史冻结的 `mihomo/`、`SingBox/` 及对应旧配置 |
| **规则质量** | 以 Blink 为唯一规则来源；精准优先，综合多源清单、厂商公开数据与 Surge 实测日志 | 不追求条数最大化；不吞入共享 CDN 与云主机 |
| **规则边界** | 只维护 App 专项规则与实测补充规则（完整列表见 [`manifest.json`](manifest.json)） | 不收录 Reject / Domestic / China IP / LAN 等通用基础设施（直接远程引用成熟上游） |
| **配置与隐私** | 规则集不带策略名；基线配置统一使用占位订阅地址 | 不提供网络接入服务，仓库不含任何个人订阅、Token、密码或证书 |

---

## 六端规则集与语义视图

所有规则文件均由同一份 canonical 规则编译，文件头带确定性统计（`Emitted` / `Dropped` 守恒，无动态时间戳）。客户端无法无损表达的规则会显式丢弃并计数，绝不静默转换。

| 客户端 | 目录 | 显式降级 | 常规引用位置 |
| --- | --- | --- | --- |
| **Surge** | `Surge/` | 无（全量保留 7 类规则） | `[Rule]` 段（`FINAL` 之前） |
| **Shadowrocket** | `Shadowrocket/` | 丢弃 `PROCESS-NAME` | `[Rule]` 段（`FINAL` 之前） |
| **Loon** | `Loon/` | 丢弃 `PROCESS-NAME` | `[Remote Rule]` 段 |
| **Stash** | `Stash/` | 丢弃 `USER-AGENT`（`-ip.conf` 为裸 CIDR） | `rule-providers` + `rules` |
| **Egern** | `Egern/` | 丢弃 `PROCESS-NAME` | `rules` 段 |
| **Quantumult X** | `QuantumultX/` | 丢弃 `PROCESS-NAME`（行尾用 `policy` 占位） | `[filter_remote]` 段 |

<details>
<summary>展开查看六端原始引用片段（及 jsDelivr 镜像说明）</summary>

下面每段对应单一客户端，请勿混用。将 `<App>` 替换为实际名称，`<你的策略>` 替换为目标策略组。

**Surge / Shadowrocket**（`[Rule]` 段，`FINAL` 之前）：

```ini
RULE-SET,https://raw.githubusercontent.com/byyoshen/Blink/main/Surge/<App>.list,<你的策略>
```

**Loon**（`[Remote Rule]` 段）：

```ini
https://raw.githubusercontent.com/byyoshen/Blink/main/Loon/<App>.list, policy=<你的策略>, tag=<App>, enabled=true
```

**Stash**：

```yaml
rule-providers:
  <App>:
    type: http
    behavior: classical
    format: text
    url: https://raw.githubusercontent.com/byyoshen/Blink/main/Stash/<App>.list
    interval: 86400
rules:
  - RULE-SET,<App>,<你的策略>
```

**Egern**：

```yaml
rules:
  - rule_set:
      match: https://raw.githubusercontent.com/byyoshen/Blink/main/Egern/<App>.yaml
      policy: <你的策略>
```

**Quantumult X**（`[filter_remote]` 段）：

```ini
https://raw.githubusercontent.com/byyoshen/Blink/main/QuantumultX/<App>.list, tag=<App>, force-policy=<你的策略>, update-interval=86400, opt-parser=false, enabled=true
```

> **镜像说明**：若 `raw.githubusercontent.com` 直连不稳定，可替换为 jsDelivr（缓存最长 12 小时）：
> `https://cdn.jsdelivr.net/gh/byyoshen/Blink@main/Surge/<App>.list`（其余目录同理）。

</details>

### 语义分段与 DNS 顺序

除完整规则文件外，每个 App 均派生出 **域名优先、IP 置后** 的语义视图，用于在配置中精确控制 DNS 解析时机：

| 视图文件 | 包含规则 | Surge / Shadowrocket 引用方式 | 触发本地 DNS |
| --- | --- | --- | --- |
| `<App>-domainset.conf` | 纯 `DOMAIN` / `DOMAIN-SUFFIX` | `DOMAIN-SET,<URL>,<策略>,extended-matching` | 否 |
| `<App>-nonip.conf` | 含 `KEYWORD` / `USER-AGENT` / `PROCESS-NAME` 的非 IP 规则 | `RULE-SET,<URL>,<策略>` | 否 |
| `<App>-ip.conf` | `IP-CIDR` / `IP-CIDR6` | `RULE-SET,<URL>,<策略>,no-resolve` | 是 |

引用语义视图务必遵守三条原则（原理详见 [DNS 与规则顺序](https://github.com/byyoshen/Blink/blob/main/docs/DNS.md)）：

1. **`domainset` 与 `nonip` 互斥**：非 IP 段全为域名时只产出 `-domainset.conf`，否则只产出 `-nonip.conf`；纯域名 App 不产出 `-ip.conf`。
2. **引用类型须与后缀一致**：`-domainset.conf` 配 `DOMAIN-SET`，`-nonip.conf` 与 `-ip.conf` 配 `RULE-SET`（Stash 分别对应 `domain` / `classical` / `ipcidr`）。写错时客户端可能不报错但规则静默失效。
3. **所有域名段必须在所有 IP 段之前**：顺序写反会令待代理域名被本地提前解析，破坏 DNS 防污染保护。

---

## 基线配置文件（[`Profiles/`](Profiles/)）

六个客户端各提供一份人工维护的基线配置，策略组拓扑保持一致：

| 客户端 | 配置文件 | 客户端 | 配置文件 |
| --- | --- | --- | --- |
| **Surge** | [`Profiles/Surge.conf`](Profiles/Surge.conf) | **Stash** | [`Profiles/Stash.yaml`](Profiles/Stash.yaml) |
| **Shadowrocket** | [`Profiles/Shadowrocket.conf`](Profiles/Shadowrocket.conf) | **Egern** | [`Profiles/Egern.yaml`](Profiles/Egern.yaml) |
| **Loon** | [`Profiles/Loon.conf`](Profiles/Loon.conf) | **Quantumult X** | [`Profiles/QuantumultX.conf`](Profiles/QuantumultX.conf) |

- **策略组层次**：`Sub`（单一订阅池）→ 地区组（`HK` / `TW` / `JP` / `US` / `SG`）与自动测速 `Auto` → 主出口 `Proxy`、常用 App 专组（Telegram / X / Instagram / YouTube / AI / Google / GitHub / Finance，其中 AI 组不含 `SG`）与固定分流（Netflix & TikTok → `JP`，Spotify → `HK`，国内直连）→ 兜底 `Final`。
- **使用方式**：推荐在门户「配置」页填入订阅链接直接导出；若手动下载，请先将文件中的 `https://YOUR-SUBSCRIPTION-URL` 替换为自己的订阅地址再导入。

---

## 更新节奏与完整性校验

| 机制 | 频率 | 说明 |
| --- | --- | --- |
| **月度规则更新** | 每月 1 日 | 比对全部原料清单、厂商公开数据与实测日志，纳入新规则并退休失效条目，经维护者确认后发布 |
| **每日原料巡检** | 每日约 00:01（北京时间） | 检查上游原料可用性，不自动改写规则；实时状态见 [`status.json`](https://raw.githubusercontent.com/byyoshen/Blink/status/status.json) |
| **客户端刷新** | 1 天 / 客户端策略 | Stash 与 Quantumult X 默认 24 小时刷新，其余由客户端按自身策略拉取 |

- **收录与退休**：至少两家独立清单收录（同源副本仅计一票），或具备厂商公开数据 / Surge 日志证据才纳入；不收录共享基础设施，GPL / AGPL 清单仅作佐证不直接转运；所有来源均消失、无法解析且连续两个周期无命中时退休（可恢复）。
- **产物校验**：根目录 [`manifest.json`](manifest.json) 记录所有主产物与语义视图的 SHA256、上游指纹、canonical 指纹以及显式丢弃与 exclude 命中统计，可供独立核对。

<details>
<summary>仓库目录一览</summary>

| 路径 | 说明 |
| --- | --- |
| `Surge/` `Shadowrocket/` `Loon/` `Stash/` `Egern/` `QuantumultX/` | 六端自动生成的规则集与语义视图（**禁止手工修改**） |
| `Profiles/` | 六端人工维护的基线配置文件 |
| `manifest.json` | 产物哈希、来源指纹与降级计数 |
| `docs/DNS.md` | DNS 解析时机与规则排序说明 |
| `THIRD_PARTY_NOTICES.md` | 原料清单来源与对应许可 |
| `DISCLAIMER.md` / `LICENSE` | 免责说明与分级授权条款 |

</details>

---

## 反馈、许可与免责

- **排查与反馈**：分流未命中时，请先核对「引用类型与后缀是否一致」「域名段是否全部位于 IP 段之前」「目标是否属不收录的基础设施」。确认漏网或误伤请通过 [规则反馈表单](https://github.com/byyoshen/Blink/issues/new?template=rule-feedback.yml) 提交（附客户端名称与日志域名处理最快）。
- **许可条款**：本仓库实行分级授权，完整文本见 [LICENSE](LICENSE)：

| 范围 | 适用条款 |
| --- | --- |
| 规则集中的上游原料 | 遵循各自上游许可，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) |
| Yoshen 原创规则及 `Profiles/` 原创部分 | CC BY-NC-SA 4.0（署名 Yoshen / Blink；不改变上游材料既有许可） |
| `README.md` 说明文字、门户页面文案与标识 | 保留所有权利 |
| 此前已按 MIT 发布的历史内容 | 仍按 MIT，不撤销既有授权 |

本仓库按「现状（AS IS）」提供，不附带任何明示或暗示担保；不保证规则永久准确，也不承诺响应 Issue 或 PR。详见 [DISCLAIMER.md](DISCLAIMER.md)。
