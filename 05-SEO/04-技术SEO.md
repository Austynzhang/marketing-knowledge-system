> 📂 所属模块：[05-SEO](./README.md) ｜ [返回知识体系总览](../README.md)

# 04. 技术 SEO（Technical SEO）

如果把优质内容比作超级跑车的引擎，技术 SEO 就是平坦无阻的高速公路与精密传动系统——任何抓取阻断、渲染黑洞、重复索引或性能卡顿，都会让最顶尖的内容资产与外链投入在搜索引擎与 AI 爬虫面前彻底隐形。

---

## 一、能力定位与战略价值

### 1. 核心定义
技术 SEO（Technical SEO）是通过优化网站服务器响应、爬虫抓取预算分配、前端渲染架构（SSR/SSG）、索引规范化（Canonical & Hreflang）、Core Web Vitals 页面体验指标、Schema.org 结构化数据以及程序化建站（pSEO）工程底座，确保传统搜索引擎与 AI 检索爬虫能够高效发现、无损渲染、准确理解并优先收录高价值网页的技术架构能力。

### 2. 解决的核心业务痛点
- **消灭“写了不收录、改版流量腰斩”的灾难性事故**：防止开发团队上线时误留测试环境 `noindex`、错误的 `robots.txt` 拦截、客户端纯 JS 渲染空白或改版未做 `301` 映射导致数年积累的自然流量一夜归零。
- **拯救大型站点的爬虫预算枯竭（Crawl Budget Waste）**：避免数百万无意义的分面筛选参数 URL（如 `?color=red&sort=price_asc&page=99`）耗尽 Googlebot 抓取配额，导致真正上新的核心商品或文章数周不被发现。
- **赋能机器语义直读与富媒体霸屏**：通过零差错的 JSON-LD 结构化数据，赢取星级评分、价格库存、软件参数等高点击富媒体摘要（Rich Results），并大幅降低 AI 搜索代理的实体抽取歧义。

### 3. 上下游协同位置
- **前置输入**：配合产品研发与前端架构团队，承接 [关键词研究](./01-关键词研究.md) 规划的全站目录层级与 [全球化营销活动](../15-规模化运营/04-全球化营销活动.md) 的多语言多站点战略。
- **下游输出**：为 [页面SEO](./02-页面SEO.md) 与 [营销落地页](../10-转化优化/01-营销落地页.md) 提供秒级加载体验（直接拉升转化率），并通过服务端日志与 GSC 索引健康度向 [SEO数据报告](./05-SEO数据报告.md) 输送底层稳定性指标。

### 4. 不同业态侧重点对比

| 业态类型 | 核心技术 SEO 攻坚重点 | 高频致命故障区 | 推荐前端渲染架构 |
| :--- | :--- | :--- | :--- |
| **B2B SaaS** | 主站与文档库/博客统一子目录架构（`/blog/` 优于独立 `blog.` 子域）、SoftwareApplication Schema、多语言 Hreflang | 用纯 SPA（CSR 单页应用）构建官网，导致爬虫与无法执行复杂 JS 的 AI 检索器抓到空壳 HTML | SSG（静态站点生成，如 Next.js / Astro）+ CDN 边缘缓存 |
| **DTC 消费电商** | 分面导航（Faceted Navigation）参数治理、分页与缺货下架 URL 生命周期管理、Product/Merchant Schema | 颜色/尺码/排序参数笛卡尔积爆炸生成千万重复页；售罄商品直接返回 404 丢弃历史外链权重 | SSR（服务端渲染）或 ISR（增量静态再生） |
| **移动 App 与平台产品** | 程序化 SEO（pSEO）十万级模板页防薄内容（Thin Content）门控、动态 XML Sitemap 分片、服务端爬虫日志调控 | 批量上线数万个仅有标题不同、主体数据为空的程序化空壳页，触发整站质量降权 | ISR / 动态 SSR + 严格的数据完整度渲染阈值拦截 |

---

## 二、经典理论与核心方法论框架

### 1. 搜索引擎与 AI 引擎四阶处理管线（Crawl -> Render -> Index -> Rank/Cite）
任何一个技术环节断裂，后续所有内容与外链优化都将失效：

```mermaid
flowchart LR
    A["1. 发现与抓取 (Crawling)"] --> B["2. 渲染解析 (Rendering)"]
    B --> C["3. 规范化与索引 (Indexing)"]
    C --> D["4. 排序富摘要与 AI 引用 (Ranking & GEO)"]

    A --- A1["robots.txt / 分片 XML Sitemap / 爬虫预算治理 / HTTP 200 状态码"]
    B --- B1["SSR/SSG 服务端直出 HTML / 关键 CSS 内联 / 避免异步 JS 阻塞正文与内链"]
    C --- C1["自引用 Canonical / Hreflang 双向闭环 / 重复参数收敛 / 内容唯一性门槛"]
    D --- D1["Core Web Vitals (LCP/INP/CLS) / Schema JSON-LD / llms.txt 清晰机器可读性"]
```

- **特别注意 AI 搜索爬虫的重大差异**：Googlebot 具备较强的无头 Chromium 二阶段 JS 渲染队列，但 **GPTBot、ClaudeBot、PerplexityBot 等主流 AI 检索爬虫绝大多数不执行客户端 JavaScript**！若核心正文依赖客户端异步拉取渲染，你的网站在 AI 搜索世界中将等同于“一片空白”。**核心内容与导航链接必须由服务端 HTML 直出（SSR/SSG）**。

### 2. Core Web Vitals（CWV）核心网页体验三大硬指标体系
Google 以真实 Chrome 用户体验报告（CrUX 第 75 百分位数数据）评估页面体验，不仅影响排名决胜局，页面加载每慢 1 秒更会直接损失 `7%–15%` 的商业转化率：

| 核心指标 | 衡量维度 | 优秀达标阈值 (Good) | 需改进区间 | 高频劣化根因与工程级根治方案 |
| :--- | :--- | :--- | :--- | :--- |
| **LCP** (Largest Contentful Paint) | 首屏最大内容元素渲染耗时（加载速度） | `<= 2.5 秒` | `2.5s – 4.0s` | 服务器 TTFB 慢、首屏大图未压缩或误加 `loading="lazy"` -> **首屏主图强制使用 `fetchpriority="high"` 且禁用懒加载**，转 AVIF/WebP，启用全球 CDN HTML 缓存 |
| **INP** (Interaction to Next Paint) | 用户全程点击/输入到下一帧视觉反馈的最大延迟（交互响应度，已全面取代 FID） | `<= 200 毫秒` | `200ms – 500ms` | 第三方营销监控脚本（热力图、聊天客服插件、冗余 GTM 代码）占死主线程 -> 审计清理废弃 GTM 脚本，非首屏交互脚本推迟至空闲加载或移入 Web Worker（如 Partytown） |
| **CLS** (Cumulative Layout Shift) | 页面生命周期内意外布局跳动总分（视觉稳定性） | `<= 0.1` | `0.1 – 0.25` | 图片/视频/广告位未显式声明宽高、自定义 Web 字体加载闪烁回流 -> 所有 `<img>`/`<iframe>` 显式写明 `width` 与 `height` 属性预留空间，字体配置 `font-display: swap/optional` |

### 3. 程序化 SEO（Programmatic SEO, pSEO）高质量规模化架构模型
程序化 SEO 并非“用模板批量灌水垃圾页”，而是通过 **“结构化高价值数据库 × 场景意图模板 × 质量准入门控”** 规模化满足数千个高度结构化的长尾检索需求（如 Canva 的海量细分设计模板页、Zapier 的 `App A + App B` 集成页、Tripadvisor 的城市景点聚合页）：
- **数据唯一性门控（Quality Gate）**：规定只有当某组合维度下的真实有效记录数 `>= N 条`（如至少有 5 个可用模板或 10 条真实商户评测）且动态差异化内容占比 `>= 40%` 时，才允许生成可索引页面（`index, follow`）；数据不足的组合自动输出 `noindex` 或不予生成，从根源杜绝 Thin Content 惩罚。

---

## 三、标准化实战 SOP（分步执行指南）

### Step 1：全站爬虫模拟扫描与 GSC 索引漏斗排雷
- **目标说明**：摸清所有阻碍抓取与收录的技术暗礁，消灭无效链接损耗。
- **核心执行动作**：
  1. 使用 Screaming Frog（配置模拟 Googlebot Smartphone UA）全量扫描站点，重点清零：站内指向 `4xx/5xx` 的死链、超过 1 跳的重定向链条（`A -> 301 -> B -> 301 -> C` 必须改为 `A -> 301 -> C` 直达）、混用 HTTP/HTTPS 或带斜杠/不带斜杠的不一致内链；
  2. 深度排查 GSC `页面（Pages）` 索引报表中的两类核心异常：
     - **“已发现 - 尚未编入索引”**：通常指向**爬虫预算不足或全站质量信任度偏低** -> 裁剪无效参数 URL、精简 XML Sitemap（仅保留状态码为 `200`、自引用 Canonical 且希望排名的纯净 URL）；
     - **“已抓取 - 尚未编入索引”**：通常意味着爬虫看过了页面但认为**内容单薄、与站内其他页高度雷同或缺乏入站内链** -> 合并薄内容、增强独特信息增益或补强内链。
- **标准交付物与验收标准**：《技术 SEO 审计与修复工单列表》，核心商业与内容目录有效索引率 `>= 90%`，站内死链与多跳重定向归零。

### Step 2：规范化治理（Canonical）、分面导航收敛与多语言 Hreflang 闭环
- **目标说明**：彻底消除重复内容权重稀释与跨国站点语种串位（如美国站点排到了英国或台湾搜索结果中）。
- **核心执行动作**：
  1. **Canonical 铁律**：每个可索引规范页面必须包含指向自身的绝对路径 `rel="canonical"`；营销投放带 `?utm_source=...` 或站内排序 `?sort=...` 参数的页面，Canonical 必须统一指向无参数的干净主 URL；
  2. **爬虫预算拦截边界**：对完全无搜索价值的无限组合筛选参数（如多选价格区间+多选排序），在 `robots.txt` 中禁止抓取，且站内筛选控件不生成可被爬虫追踪的 `<a href>` 链接（⚠️ 注意：若某 URL 已被收录且想通过 `noindex` 退库，**绝不可同时在 `robots.txt` 中拦截**，否则爬虫无法进页看到 `noindex` 指令！）；
  3. **多语言/多地区 Hreflang 双向互指**：国际化站点必须在 HTML `<head>` 或 XML Sitemap 中完整声明所有语言地区版本（包含自身自引用 + `x-default` 兜底页）；若英语页指向了德语页，德语页**必须反向指回**英语页，单向断链将被搜索引擎直接作废。
- **标准交付物与验收标准**：抽检 100% 规范页具备准确自引用 Canonical，Hreflang 矩阵零返回链接缺失（Zero Missing Return Tags）。

### Step 3：SSR/SSG 直出校验与 Core Web Vitals 专项攻坚
- **目标说明**：确保传统搜索引擎与零 JS 能力的 AI 搜索爬虫秒级拿到完整语义 HTML，并通过真机 CWV 考核。
- **核心执行动作**：
  1. **禁用浏览器 JS 实测法**：在 Chrome DevTools 中按下 `Ctrl+Shift+P -> Disable JavaScript` 刷新核心页，检查标题、`H1–H3`、正文段落与站内导航链接是否 **100% 原样完整呈现**；任何缺失必须改造为服务端直出；
  2. 按 PageSpeed Insights 实测 CrUX 真实用户数据逐项爆破 LCP（预加载首屏图与 CDN 边缘缓存）、INP（精简 GTM 第三方脚本）与 CLS（固定媒体容器宽高比）。
- **标准交付物与验收标准**：无 JS 模式下核心内容与内链 100% 可见；移动端与桌面端 CrUX 良好 URL 占比 `>= 85%`。

### Step 4：Schema.org JSON-LD 结构化数据与 AI 可读底座部署
- **目标说明**：为机器构建无歧义的实体知识图谱，赢取高点击率富媒体展现。
- **核心执行动作**：
  1. 按页面类型嵌入嵌套关联的 `application/ld+json` 脚本：全站首页部署 `Organization`（含 `sameAs` 官方社媒、G2、维基百科主页绑定品牌实体）；内容页部署 `Article` + `Person`（实名作者与资历链接）+ `BreadcrumbList`；SaaS 产品页部署 `SoftwareApplication`；电商详情页部署 `Product`（含真实 `Offer` 与 `AggregateRating`）；
  2. 核查 `robots.txt` 对主流 AI 搜索检索爬虫（如 `OAI-SearchBot`、`ChatGPT-User`、`PerplexityBot`、`Google-Extended`）的放行策略——若追求 AI 搜索品牌曝光与引流，务必确保**搜索检索类 Bot 未被一刀切误杀拦截**，并可在根目录维护简洁清晰的 `/llms.txt` 核心产品与文档索引导览。
- **标准交付物与验收标准**：100% 模板通过 Google Rich Results Test（富媒体搜索结果测试）与 Schema Markup Validator 零报错校验。

### Step 5：研发发版 CI/CD SEO 自动化守卫（SEO Release Guardrails）
- **目标说明**：将技术 SEO 从“出事后救火”升级为“发版前自动拦截”。
- **核心执行动作**：
  1. 将关键 SEO 断言写入前端构建或预发版自动化测试流水线：校验生产环境 `robots.txt` 未变成 `Disallow: /`、核心路由未包含 `<meta name="robots" content="noindex">`、Canonical 域名未残留 `staging.example.com` 测试域名、H1 标签非空且唯一；
  2. 任何涉及 URL 路径调整或站点迁移改版的项目，必须提前输出一对一的 `《旧 URL -> 新 URL 301 永久重定向映射表》`，严禁批量粗暴跳回网站首页（会被判定为 Soft 404，原有排名权重全毁）。
- **标准交付物与验收标准**：发版检查清单嵌入研发上线流程，改版后 14 天内 404 激增告警为零。

---

## 四、核心衡量指标体系（KPIs & Benchmarks）

| 指标名称 | 计算公式 / 口径 | 健康基准参考 (Benchmarks) | 异常信号与归因优化方向 |
| :--- | :--- | :--- | :--- |
| **Sitemap 核心页有效索引率** | `GSC 中“已提交且已编入索引”的 URL 数 / XML Sitemap 提交总 URL 数` | 精品中小站点 (`< 5,000` 页): `>= 90%`；大型电商/pSEO 站 (`10万+` 页): `>= 75%–85%` | 低于 `60%` -> Sitemap 中混入了 `301/404/noindex` 脏链接，或批量程序化页面同质化严重被判定低质拒收 |
| **移动端 Core Web Vitals 达标率** | `GSC 核心网页指标报表中状态为“良好 (Good)”的移动端 URL 占比` | 健康基准 `>= 85%`（LCP `<=2.5s`, INP `<=200ms`, CLS `<=0.1`） | 某次前端发版后“不良 URL”陡增 -> 排查新引入的第三方追踪/客服插件阻塞主线程（恶化 INP）或轮播大图未设尺寸 |
| **有效爬虫预算利用率 (Log Crawl Efficiency)** | `服务端日志中 Googlebot 访问核心可索引 200 状态页的请求数 / Googlebot 总请求数` | 健康基准 `>= 80%` | 低于 `50%` -> 大量抓取浪费在日历翻页、搜索参数页、`404` 历史残留路径或静态 JS/API 接口，需用 `robots.txt` 与参数收敛止血 |
| **页面点击深度分布 (Click Depth <= 3)** | `从首页出发最多点击 3 次即可到达的可索引页面占比` | 核心商业页与支柱内容 `100% <= 3 层`；全站页面 `>= 90% <= 4 层` | 大量老博客或商品深埋在第 6–10 层分页之后 -> 优化分类专题聚合页、面包屑导航与相关推荐内链模块扁平化层级 |
| **结构化数据有效无错率** | `GSC 增强功能（Enhancements）报表中有效无错误 Schema 项占比` | 严格保持 `100% 零严重错误（Zero Critical Errors）` | 出现缺失必填字段（如 `price`、`availability`）报错导致星级与价格富摘要消失 -> 立即修复前端模板默认值兜底逻辑 |
| **服务端 TTFB 响应耗时** | `爬虫与用户请求文档首个字节返回时间（Time to First Byte）` | 优秀 `<= 200ms`；合格上限 `<= 600ms` | TTFB 经常飙升至 `1.5s+` -> Googlebot 会主动调低抓取速率防止拖垮源站；需排查数据库慢查询并开启 CDN 边缘全页缓存 |

---

## 五、开箱即用实战模板（Playbook Canvas / Checklist）

### 1. 《网站改版上线 / 发版前技术 SEO 生死线核对清单》

> 任何官网改版、域名迁移、CMS 更换或重大前端重构上线当天，研发与 SEO 负责人必须逐项打钩签字：

- [ ] **环境防误杀检查**：生产环境 `robots.txt` 已解除 `Disallow: /` 封锁，且最底部正确声明了 `Sitemap: https://yourdomain.com/sitemap_index.xml`。
- [ ] **Meta Robots 与 HTTP 头检查**：抽检首页、核心产品页、分类页与博客详情页 HTML `<head>` 及 HTTP Response Header（`X-Robots-Tag`），**100% 不含预发布环境遗留的 `noindex` 指令**。
- [ ] **Canonical 域名一致性**：所有页面 `rel="canonical"` 指向正式生产域名（`https://...`），绝无指向 `http://`、`staging.`、`localhost` 或全部错误指向网站首页的致命 Bug。
- [ ] **无 JS 服务端直出校验**：关闭浏览器 JavaScript 后刷新页面，核心 `Title`、`H1–H3`、正文段落及 `<a href>` 内部链接完整存在于初始 HTML 源码中。
- [ ] **一对一 301 重定向闭环**：所有发生路径变更的历史高流量/高外链 URL 已完成**单跳直达 `301` 映射**至内容最匹配的新页面（严禁偷懒用 `302` 临时跳转或一刀切跳回首页），同时站内所有导航与内链已直接更新为新 URL。
- [ ] **分析与监控不断流**：GA4 / GTM 容器正常触发，GSC 新域名/新目录属性已完成验证并重新提交最新纯净 XML Sitemap。

### 2. 《B2B SaaS / 内容站点高权威 JSON-LD 结构化数据标准模板》

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "品牌官方名称",
      "url": "https://example.com/",
      "logo": "https://example.com/assets/logo.png",
      "sameAs": [
        "https://www.linkedin.com/company/example",
        "https://github.com/example",
        "https://www.g2.com/products/example/reviews"
      ]
    },
    {
      "@type": "Article",
      "headline": "文章标题（与页面 H1 保持一致）",
      "datePublished": "2026-03-15T08:00:00+08:00",
      "dateModified": "2026-11-20T10:30:00+08:00",
      "author": {
        "@type": "Person",
        "name": "实名专家作者姓名",
        "jobTitle": "首席增长架构师",
        "url": "https://example.com/authors/expert-name/",
        "sameAs": ["https://www.linkedin.com/in/expert-name/"]
      },
      "publisher": { "@id": "https://example.com/#organization" },
      "mainEntityOfPage": {
        "@type": "WebPage",
        "@id": "https://example.com/blog/target-slug/"
      }
    }
  ]
}
</script>
```

---

## 六、主流工具栈与 AI 提效工作流

### 1. 推荐工具矩阵

| 工具分类 | 全球化主流工具 | 中国本土生态工具 | 核心实战用途 |
| :--- | :--- | :--- | :--- |
| **桌面与云端全站爬虫** | Screaming Frog SEO Spider, Sitebulb, Lumar (原 DeepCrawl), ContentKing | 爱站死链/状态码批量检测, 自建 Python Scrapy 巡检脚本 | 全量模拟爬虫抓取、渲染比对（Raw vs Rendered HTML）、内链深度可视化与 7×24 变更监控 |
| **服务端日志与索引诊断** | Screaming Frog Log File Analyzer, JetOctopus, Google Search Console, Bing Webmaster | 百度搜索资源平台（抓取频次与异常诊断）, 阿里云/腾讯云 SLS 日志分析 | 交叉比对真实爬虫访问日志与收录库，精准揪出吞噬爬虫预算的无效目录与孤立高潜页 |
| **CWV 性能与渲染调试** | PageSpeed Insights (CrUX), Chrome DevTools Performance, WebPageTest, Lighthouse CI | 阿里云拨测 / 百度移动落地页体验检测 | 帧级定位 LCP 阻塞资源、INP 长任务脚本归因与自动化 CI 性能守门 |
| **Schema 与国际化校验** | Google Rich Results Test, Schema.org Validator, Merkle Hreflang Tags Testing Tool | JSON-LD 在线语法校验工具 | 检验富媒体摘要资格与跨国多语言 Hreflang 双向互指完整性 |

### 2. AI 提效实战 Prompt 模板（GSC 索引异常与服务端爬虫日志根因诊断）

```markdown
# Role
你是一位精通大型 Web 架构（Next.js / Nginx / CDN）与搜索引擎底层抓取渲染机制的首席技术 SEO 工程师。

# Diagnostic Context & Data Inputs
- 站点架构与规模：{{例如：基于 Next.js 构建的跨境 B2B 电商平台，约 85,000 个 SKU 与多语言分类页，部署于 Cloudflare CDN}}
- GSC 索引覆盖率现状：
  - 已编入索引：`{{数量，如 22,000}}`
  - 已抓取 - 尚未编入索引：`{{数量，如 38,000，列出 3 个典型示例 URL 格式}}`
  - 已发现 - 尚未编入索引：`{{数量，如 45,000，列出 3 个典型示例 URL 格式}}`
  - 备用网页（有适当的规范标记）或重复网页（Google 选择了不同的规范网页）：`{{数量与示例 URL}}`
- 近期核心网页指标 (CWV) 报警与前端改动：{{例如：移动端 INP 飙升至 380ms，上月接入了第三方智能客服与多币种动态切换脚本}}
- 当前 `robots.txt` 内容：
```text
{{粘贴现有 robots.txt 内容}}
```

# Engineering Tasks
1. **索引漏斗根因精准定性**：结合上述示例 URL 规律，逐类拆解造成大量“已抓取未索引”与“已发现未索引”的底层架构病灶，明确区分哪些应通过“直接拦截抓取”处理、哪些应通过“Canonical 归并”处理、哪些应通过“数据完整度门控 / 合并薄内容”处理（特别注意避免 `robots.txt Disallow` 与 `noindex` 冲突陷阱）。
2. **修复版 `robots.txt` 与参数治理规范**：输出可直接上线的优化版 `robots.txt`（需兼顾放行 Googlebot 及主流 AI 搜索检索 Bot `OAI-SearchBot`/`PerplexityBot`，同时封禁无效搜索与笛卡尔积筛选参数）。
3. **CWV 性能手术清单**：针对当前劣化的指标给出前端研发可直接照单执行的 5 项代码级修复方案（精确到 HTML 属性、脚本加载策略与缓存头配置）。
```

---

## 七、常见误区与专家避坑指南（Anti-Patterns & Pro Tips）

| 序号 | ❌ 高频踩坑误区 (Anti-Patterns) | ✅ 一线专家最佳实践 (Pro Tips) |
| :--- | :--- | :--- |
| **1** | **既想让已收录垃圾页退库加了 `noindex`，又在 `robots.txt` 里 `Disallow` 封锁该目录**：导致 Googlebot 被挡在门外永远读不到页面里的 `noindex`，垃圾页长期残留在搜索结果中。 | **先放开抓取让爬虫读到 `noindex` 完成退库，彻底退库后再按需封锁抓取**：记住铁律——`robots.txt` 管“抓不抓”，`meta noindex` 管“收不收”，两者绝不可在同一退库周期同时叠加。 |
| **2** | **把博客放在独立子域名 `blog.example.com` 而非主站子目录 `example.com/blog/`**：除非大型跨国集团受限于彻底隔离的遗留技术栈，否则独立子域会割裂主站苦心经营的内容外链权重。 | **统一收敛于主域名子目录（Subfolder First）**：无数实战迁移案例反复证实，将独立子域博客 `301` 迁回主站 `/blog/` 子目录后，博客与主站商业页往往在 30–60 天内迎来双向权重跃升。 |
| **3** | **对全站所有图片无脑一刀切添加 `loading="lazy"` 懒加载**：连首屏顶部的文章头图和电商商品主图也加了懒加载，导致浏览器要等 JS/布局解析完才去请求首屏大图，LCP 直接恶化 1 秒以上。 | **首屏视口内主图严禁 `lazy`，必须显式声明 `loading="eager" fetchpriority="high"`**：仅对首屏折叠线以下（Below the Fold）的第 2 张及后续图片启用原生 `loading="lazy"`。 |
| **4** | **使用无限滚动（Infinite Scroll）或纯 JS 点击“加载更多”却无独立分页 `<a href>`**：用户能往下滑，但搜索引擎爬虫不会触发滚动事件，导致第 1 页之后的数千篇文章或商品全部沦为孤岛。 | **采用“用户体验无限滚动 + 底层语义化标准分页 URL（`/page/2/`）映射”**：确保 HTML DOM 中存在真实可抓取的分页 `<a href>` 链接，且每个分页具备指向自身的自引用 Canonical（切勿把第 2 页的 Canonical 错误指回第 1 页！）。 |
| **5** | **盲目跟风在 `robots.txt` 一刀切屏蔽所有 AI 相关 User-Agent**：本来想防大模型白嫖训练语料，结果连 `OAI-SearchBot`、`PerplexityBot` 等实时搜索引用爬虫一并封死，导致品牌在 AI 搜索答案中彻底除名。 | **精细区分“模型训练爬虫”与“实时搜索引流爬虫”**：仔细核对各 AI 厂商官方文档，对承担实时联网检索并附带网页来源点击跳转的 Search Bot 保持畅通放行与 SSR 直出支持。 |
