# clash-rules

动态分流规则 + 零 DNS 泄露底座配置（Subconverter / edg 面板远程配置）。

## 远程配置地址（Raw）

1. **动态住宅 IP + 国外 AI + 强化国内直连 + 防 DNS 泄露（主力版）**

```text
https://raw.githubusercontent.com/zf158338-eng/clash-rules/main/ai-residential.ini
```

2. **edg 面板预设「默认版 分组比较全 ACL4SSR_Online」+ 防 DNS 泄露（独立原味版）**

```text
https://raw.githubusercontent.com/zf158338-eng/clash-rules/main/acl4ssr-online-nodnsleak.ini
```

> 在原版 `ACL4SSR_Online.ini` 基础上叠加防 DNS 泄露底座、补入 `rules/DirectCN.list` 国内视频/PCDN 直连规则，并将 `🎯 全球直连` 锁定为仅 `DIRECT` 防误切（保留 `🛑 全球拦截` / `🍃 应用净化` 默认 `REJECT` 去广告及 `DIRECT` 应急放行开关）。

## 适用面板设置（edg / Subconverter）

- **订阅转换后端**：`https://SUBAPI.cmliussss.net`
- **订阅转换配置文件**：自定义 -> 填入上方任一 Raw 地址
- 建议勾选：`Emoji`、`TLS 1.3`、`基础节点排序`、`展开规则全文`

## 防 DNS 泄露设计原理

- **Fake-IP + `respect-rules: true` + 代理 DoH 隔离**：
  - 基础模板（[`base/clash-nodnsleak.yaml`](base/clash-nodnsleak.yaml) / [`base/clash-nodnsleak-ai.yaml`](base/clash-nodnsleak-ai.yaml)）启用 `enhanced-mode: fake-ip` 与 `respect-rules: true`，移除了会竞速泄露的 `fallback` 段。
  - `nameserver` 仅保留强制走 `#🚀 节点选择` 的海外 DoH（`8.8.8.8` / `1.1.1.1`），彻底避免向本地运营商发送海外域名 DNS 请求。
  - 模板顶层自带 `dns:` 并保留 `nameserver-policy:` 与纯 IP `default-nameserver`，自动跳过 edgetunnel 默认注入的会泄露明文/国内 DoH 的兜底 DNS 块，同时兼容面板 ECH 解析注入。
- **国内外解析严格隔离**：
  - `proxy-server-nameserver`（纯 IP 阿里 DoH `#DIRECT`，支持 ECH HTTPS 记录）、`direct-nameserver` 与 `nameserver-policy` 中的 `geosite:private,cn` 均走国内 DoH 直连解析；
  - AI 住宅版额外将 OpenAI / ChatGPT / Claude / Gemini / Antigravity / Grok / Perplexity / Cursor 等核心域名在 `nameserver-policy` 中绑定走 `#🤖 国外AI`，保证 DNS 出口与住宅节点地域一致。
- **规则层防旁路与防隐式解析泄露**：
  - 引入 [`rules/DNSLeakGuard.list`](rules/DNSLeakGuard.list)：收口 DoT/DoQ `853` 端口走代理防旁路裸奔，并强制 `dnsleaktest.com` / `ipleak.net` / `browserleaks.com` 等检测站走代理防误直连。
  - 末尾使用 `GEOSITE,cn` + `GEOIP,CN,no-resolve`，消除未加 `no-resolve` 导致的跨网探测泄露。

## 客户端配合建议

1. **开启 TUN（虚拟网卡）模式**：接管系统底层与非代理感知应用的 UDP/TCP 53 端口查询。
2. **关闭浏览器「使用安全 DNS（DoH）」**：避免浏览器绕过 Mihomo 内置 DNS 直连外部 DoH 造成旁路泄露。
3. **手机端关闭系统「指定私人 DNS（Private DNS）」**：改为关闭或自动，由 Clash / Mihomo 统一接管（`DNSLeakGuard.list` 已对 `853` 端口做代理兜底防断网）。

## `ai-residential.ini` 核心分组说明

- `🏠 住宅IP`（`select`）+ `⚡ 住宅自动测速`（`url-test`，300s / timeout=8000 / tolerance=100）：默认走 `⚡ 住宅自动测速` 自动优选低延迟住宅节点，同时支持在 `🏠 住宅IP` 内手动点选任意住宅节点；通过通用正则自动收录 `住宅 / 家宽 / 家宅 / 双ISP / 原生 / 静态 / ISP / Residential / Home` 节点，同时严格剔除香港（HK）、澳门（MO）、中国大陆（CN）、伊朗（IR）、俄罗斯（RU）、白俄罗斯（BY）、朝鲜（KP）、叙利亚（SY）、古巴（CU）及提示信息节点。
- `🤖 国外AI`（`select`）：默认优先使用 `🏠 住宅IP`，并把 AI 规则置于微软、谷歌、媒体规则之前，禁止香港及受限地区节点进入。
- **强化国内直连与防误切**：
  - `🎯 全球直连` 锁定为仅 `DIRECT`，防止客户端缓存或误触将直连流量发往海外代理。
  - 接入 `rules/DirectCN.list` + `blackmatrix7/ChinaMedia.list` + `blackmatrix7/China.list` 并置于 `ProxyGFWlist` / `ProxyMedia` 之前，确保 `.cn` 全域名、国内 IP 测速站（`ip138.com` / `ipip.net` / `cip.cc` / `itdog.cn` / `speedtest.cn`）与国内主流视频 CDN（B站、抖音、快手、小红书、爱奇艺、优酷、腾讯视频、芒果TV）全速直连；同时保留 `ip.sb` / `ipinfo.io` / `ping0.cc` 走代理方便检测代理纯净度。
- **终端隐私与遥测拦截（双模板通用）**：
  - 新增 [`rules/VivoTelemetryReject.list`](rules/VivoTelemetryReject.list) 并接入 `ai-residential.ini` 与 `acl4ssr-online-nodnsleak.ini` 的 `🍃 应用净化` 分组（默认 `REJECT`，保留 `DIRECT` 开关），置于 `DirectCN.list` / `GEOIP,CN` 之前；拦截 vivo 埋点/标识/HTTPDNS 与三大运营商 DM 自注册域名，不影响推送、应用商店、系统更新、蓝心小V 及 PC/其他设备日常使用。
