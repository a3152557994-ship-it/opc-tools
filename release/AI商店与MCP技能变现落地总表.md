# AI 流量入口、MCP / 技能商店与变现落地总表（`2026-12-02` 已实操上线）

> **核心结论**：今天没有把 18 个简单网页小工具包装成无效伪 MCP（大模型自己就能免费写换算/切图脚本），而是只把你手里 **真正有数据、有确定性算法、大模型自己算不准/抓不到的 5 把重武器** 上架到全球官方 AI 生态，并同步用直答块 + Bing `IndexNow` 抢占 ChatGPT / Perplexity 买单推荐位。

---

## 一、两层赚钱漏斗：AI 怎么替你带流量、怎么落袋成现金？

### 第一层：AI 当「超级导购」（ChatGPT Search / Perplexity / Claude 搜软件推荐）
- **买家问法**：*"Best offline alternative to Yuka that works without barcodes?"*、*"CSS Peeper alternative without subscription"*、*"Offline invoice app for plumbers not $240/yr"*。
- **今天已落盘的截胡基建**：
  1. **13 个高价订阅截胡对比页全量升级**：每个页面顶部都已写入免 JS、主谓宾直白陈述的 **`Quick Verdict (2026 Summary)` AI 摘要块** + **4 组对话式问答 `FAQPage` Schema** + `IndexNow` 实时提交微软 Bing（ChatGPT Search 底层核心数据源）。
  2. **12 个核心 GitHub 仓库搜索词全重做**：统一挂上直达对比页/下载页官网链接，并全部补齐高检索 `Topics`（如 `yuka-alternative`、`nursegrid-alternative`、`invoice-generator`、`css-peeper-alternative`、`mcp-server`、`agent-skills`、`remove-silence`）。
- **直接变现**：老外向 AI 询问平替时引用你的对比页 → 直接点进 **App Store（\$6.99–\$29.99 买断，15 区 PPP）** 或 **StylePeek（\$9.99 买断）** 成交。

### 第二层：AI 当「工具调用员」（全球官方 MCP Registry + `skills.sh` + 国内扣子/百宝箱）
已经实测推上**全球官方 MCP 注册中心（`registry.modelcontextprotocol.io`）**与 **`skills.sh`（Vercel Agent Skills 生态）**的 **5 大重武器**：

| 工具名 | 全球已上架通道 | 为什么大模型自己替代不了它 | 变现收钱方式 |
| :--- | :--- | :--- | :--- |
| **`store-radar-mcp`** | **官方 MCP Registry (`2.0.1`)** + `skills.sh` + Apify | 实时抓 Apple iTunes + Google Play 定价档位与 1–3 星差评聚类 | **B2B 定制 / 数据代跑（¥499–¥2,999）** + Apify 按次收费（填收款资料即开） |
| **`bid-docx-checker`** | **官方 MCP Registry (`2.0.1`)** + `skills.sh` + Cloudflare OpenAPI | 标书/合同 0 留存内存解析 RMB 大小写差额、错页眉、★条款漏项 | **单次/买断激活码 `OPC1.`（¥29/次 · ¥99 买断）** + 扣子/百宝箱按次付费 + 私有化定制 |
| **`docaudit-agent`** | **`skills.sh` + GitHub 开源 MCP (`stdio`)** | 原生 Python 拆解 `<w:r>/<w:t>` 与合并单元格，48 份压测 `100% F1` | **高客单企业定制钩子（¥1,500–¥5,000/套，如行胜结构鉴定 M1–M7）** + 技术面试王牌 |
| **`cutword`** | **`skills.sh` + Homebrew (`wang-builds/tap/cutword`)** | macOS 本地 Swift 原生 `SpeechAnalyzer` 2.2MB 切气口/水词/NG 句 | **口碑蓄水（已 40 下载）+ MCN 口播批量自动化定制（¥999 起）** |
| **`stylepeek-design-tokens`** | **`skills.sh` + MV3 扩展商店包 + 对比页** | 穿透 Shadow DOM 抓配色/字体/WCAG，导出 Tailwind + 整页 SVG ZIP | **浏览器扩展 Pro 买断（\$9.99 首发，Creem 自动签发 `OPC1.` 码）** |

---

## 二、已上线的安装命令与国内 AI 商店 1 分钟导入单

### 1. 全球官方 MCP Registry（无需审核，今天已实测入库 `2.0.1`）
- 官方检索核验：
  - `store-radar-mcp`：`https://registry.modelcontextprotocol.io/v0/servers?search=store-radar-mcp`
  - `bid-docx-checker`：`https://registry.modelcontextprotocol.io/v0/servers?search=bid-docx-checker`
- 免 Key 远程 Streamable HTTP MCP 端点（Cursor / Antigravity / Claude 直接配置）：
  - `https://store-radar-mcp.a3152557994.workers.dev/mcp`
  - `https://bidguard-pro-api.a3152557994.workers.dev/mcp`
- *注：进入官方 Registry 后，Glama (`glama.ai`)、PulseMCP 等下游聚合目录会自动同步抓取。*

### 2. Vercel `skills.sh` 生态（已触发 `npx skills add` 索引）
任何人或 AI Agent 均可一行安装（均已在 `SKILL.md` 内嵌你的官网与商业联系导流钩子）：
- `npx -y skills add a3152557994-ship-it/store-radar-mcp`
- `npx -y skills add a3152557994-ship-it/bid-docx-checker`
- `npx -y skills add wang-builds/docaudit-agent`
- `npx -y skills add wang-builds/cutword`
- `npx -y skills add a3152557994-ship-it/stylepeek`

### 3. 国内 AI 平台上架导入链接（扣子 Coze / 支付宝百宝箱 Tbox，1 分钟粘入）
- **标书排雷王（极契合国内企业招标付费）**：
  - OpenAPI 3.0.1（扣子 Coze / 百宝箱插件直导）：`https://bidguard-pro-api.a3152557994.workers.dev/openapi.json`
  - 远程 MCP 端点（支付宝百宝箱 MCP 市场直导）：`https://bidguard-pro-api.a3152557994.workers.dev/mcp`
- **双端商店雷达（适合做「AI 应用出海选品智能体」）**：
  - OpenAPI 3.1：`https://store-radar-mcp.a3152557994.workers.dev/openapi.json`
  - 远程 MCP 端点：`https://store-radar-mcp.a3152557994.workers.dev/mcp`

---

## 三、接下来只需你点头的「变现卡口」
1. **国内百宝箱 / 扣子上架（免费）**：如果你已经在《消息总管》或浏览器登录过 **扣子（Coze）** 或 **支付宝百宝箱（Tbox）**，把上面的 `openapi.json` 或 `/mcp` 地址粘进去点发布并绑定单次/订阅计费，**不用新写一行代码就能卖国内 B 端和运营用户**。
2. **海外收款总开关（Creem + 域名）**：目前 `StylePeek` 的 `SKILL.md` 和对比页都指向 `ReplyRadar` Creem 店铺；只要补完**独立域名（约 ¥40/年）+ 身份证实名**，海外 AI 导入 `stylepeek` 带来的老外买家就能直接刷卡变成你支付宝里的人民币。
