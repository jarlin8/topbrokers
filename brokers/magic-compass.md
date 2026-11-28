---
id: 29558
name: "Magic Compass"
slug: "magic-compass"
status: "publish"
type: "external"
external_url: "https://s.ssgg.net/vs"
button_text: "平台对比"

# === SEO 字段 (Rank Math) ===
seo:
  focus_keyword: "Magic Compass"
  title: "Magic Compass (摩石) 2026最新评测：CySEC 299/16、香港SFC AXT242现况与Raw账户6美元佣金实测"
  description: "2026深度评测 Magic Compass (摩石集团，magiccompass.com)：核查塞浦路斯 CySEC 299/16 牌照与 ICF 赔付、同集团香港摩石证券 (SFC AXT242 持1/2/4/9号牌但3号牌已于2025年底结束)、Silver(100美元禁EA)/Gold(2,500美元)/Raw(5,000美元+6美元佣金)、1:20–1:30杠杆、50%强平及每月15欧元闲置费。"

# === REHub 核心比价 16 大属性（驱动 /compare 比价工具，务必填满） ===
attributes:
  注册地: "塞浦路斯（利马索尔 HE341562，同集团另设香港持牌证券主体）"
  监管机构: ["塞浦路斯 CySEC (299/16)", "同集团香港 SFC (AXT242 1/2/4/9号牌)", "加拿大 FINTRAC (M22044625)"]
  成立时间: "2016"
  经营模式: "MM / STP（受欧盟 MiFID II 最佳执行规范约束）"
  最低入金: "100 美元（Silver 账户，Gold 为 2,500 美元，Raw 为 5,000 美元）"
  入金方式: ["银行电汇", "借记卡 / 信用卡", "电子钱包（支持 USD / EUR / GBP 结算）"]
  出金优惠: "0 入金费，支持原路银行卡、电子钱包与电汇出金"
  主要点差: "Raw 账户 0.1 点起（外汇/金属双边 6 美元/手）"
  点差类型: "浮动点差"
  交易品种: ["外汇", "贵金属", "能源商品", "现货指数（共 90+ CFD）"]
  交易软件: ["MT4", "Magic Compass App", "MC Wealth 资管"]
  最大杠杆: "1:20 默认（按 EU/ESMA 规则主要货币对最高 1:30，大宗商品/指数更低）"
  最小头寸: "0.01手（按品种规格）"
  爆仓比例: "50%（追保比例 80%，含零售负余额保护）"
  可锁仓？: "允许（保证金水平需 >100%）"
  剥头皮？: "部分允许（仅 Gold 与 Raw 账户开放 EA 自动化交易）"

# === REHub 评测卡片与口碑评分（Review Meta） ===
review:
  overall_score: 7.3
  heading: "CySEC 299/16与港SFC AXT242双核集团：50%强平负余额保护、Raw双边6美元佣金与账户门槛实测"
  summary_text: "CySEC与港SFC背景"
  pros:
    - "塞浦路斯经纪主体 Magic Compass Ltd.（HE341562）自 2016 年起持 CySEC 全牌照（299/16），获欧盟跨境通行资质，零售客户享 ICF 投资者赔偿基金（最高 2 万欧元）与强制负余额保护（NBP）"
    - "背靠香港摩石集团（Magic Compass Holdings），旗下摩石证券有限公司（SFC 中央编号 AXT242）持有香港 1/2/4/9 号牌照并于 2025 年 5 月升级接入虚拟资产综合账户交易，同时具备香港 TCSP 信托及加拿大 FINTRAC 注册"
    - "Raw Spread 账户点差低至 0.1 点起，2025 年 7 月官方费率文件明确外汇/贵金属双边佣金仅 6 美元/手（股指 1 美元/手），且入金 0 手续费"
  cons:
    - "账户分级对小资金与量化新手不友好：100 美元起的 Silver 入门账户明确禁用 EA 自动化交易；必须入金达 2,500 美元（Gold）或 5,000 美元（Raw Spread）才允许运行 EA 与享最低点差"
    - "严格执行欧盟低杠杆政策：官网标配杠杆为 1:5 至 1:20（合资格申请主要货币对最高也仅 1:30），且不提供免隔夜息（Swap-Free）账户"
    - "纯 MT4 架构（无 MT5、cTrader，Mac 用户须装 PlayOnMac），账户闲置将按月扣除 15 欧元管理费；此外香港主体 AXT242 的第 3 类杠杆外汇牌照已于 2025 年 12 月 12 日终止，目前仅保留 1/2/4/9 号证券期货与资管牌照"
  criteria:
    - name: "监管资质与安全"
      score: 8.2
    - name: "点差与交易成本"
      score: 7.2
    - name: "出入金通道与时效"
      score: 7.0
    - name: "交易软件与执行"
      score: 6.8
---

**Magic Compass（中文集团名：摩石）** 是 2016 年起以塞浦路斯利马索尔为欧洲监管大本营、同时在香港布局证券与资管业务的跨区域金融集团。其国际 CFD 经纪主体 **`Magic Compass Ltd.`（官网 `magiccompass.com`）** 持有 **塞浦路斯证监会 CySEC 牌照（`299/16`）**；而香港关联主体 **`Magic Compass Securities Limited`（摩石證券有限公司，SFC 中央编号 `AXT242`）** 则长期持有香港证监会 1、2、4、9 号牌照。

对照 `magiccompass.com` 官网规格与 **2025 年 7 月最新版《Costs and Charges》及《Leverage Policy》法律文件**，早期旧资料标出的“50 美元入金、1:100 杠杆、100% 爆仓”已全部过时：平台实际 **100 美元起存**、采用 **1:20（最高 1:30）欧盟严格低杠杆**、**50% 强平线** 与 **负余额保护**，但 **`Silver` 入门户禁用 EA**、**闲置月扣 15 欧元**，且香港主体已停止第 3 类杠杆外汇业务。

![Magic Compass (摩石集团) 品牌标识与 CySEC 299/16 及香港 SFC AXT242 监管框架](https://cdn.jsdelivr.net/gh/jarlin8/fendou.la@a974f88/attachments/magic-compass-magic-compass-brand.png)

---

## Silver、Gold 与 Raw 账户实测：100 美元禁用 EA 与 6 美元双边佣金

依据 `magiccompass.com/account/overview` 及 2025 年 7 月费用文件，Magic Compass 现设 **Silver、Gold、Raw Spread** 三档账户（支持 USD、EUR、GBP 三种基础货币），强平统一为 **50%**（追保 **80%**），周三收取三倍隔夜利息，且 **不提供免息账户（Swap-Free: No）**：

* **Silver 白银账户（100 美元起 · 禁用 EA）**：门槛最低，**0 佣金**、浮动点差，但官方规格表明确标注 **不支持 EA 自动化交易（`Expert Advisor: No`）**，仅适合手动短中线体验；
* **Gold 黄金账户（2,500 美元起 · 开放 EA）**：**0 佣金**、点差低于 Silver，开放 **EA 智能交易**，配套更高阶分析与 MC Wealth 资管对接；
* **Raw Spread 原始点差账户（5,000 美元起 · 双边 6 美元）**：点差低至 **0.1 点起**，开放 **EA 交易**；依据《Costs and Charges Policy 2025》，**外汇与贵金属双边固定佣金为 6 美元/标准手**，股指双边佣金为 **1 美元/手**；
* **锁仓规则提示**：允许开立对冲锁仓单（无需额外保证金），但前提是当前保证金水平必须 **大于 100%**。

| 核心账户对比 | Silver 白银账户 | Gold 黄金账户 | Raw Spread 账户 |
| :--- | :--- | :--- | :--- |
| **最低入金门槛** | **100 美元** | **2,500 美元** | **5,000 美元** |
| **交易点差与佣金** | 常规浮动点差 · **0 佣金** | 优惠浮动点差 · **0 佣金** | **0.1 点起 · 外汇/金属双边 6 美元/手** |
| **EA 自动化交易** | **不支持 (`No`)** | **支持 (`Yes`)** | **支持 (`Yes`)** |
| **最高零售杠杆** | **1:5 / 1:10 / 1:20**（EU 合资格最高 1:30） | **1:5 / 1:10 / 1:20**（EU 合资格最高 1:30） | **1:5 / 1:10 / 1:20**（EU 合资格最高 1:30） |
| **追保 / 强平比例** | **80% / 50%**（含负余额保护） | **80% / 50%**（含负余额保护） | **80% / 50%**（含负余额保护） |
| **免隔夜息 (Swap-Free)** | 不支持 | 不支持 | 不支持 |

---

## 交易平台与产品：纯 MT4 架构、90+ CFD 与 MC Wealth 资管

在产品与工具配置上，Magic Compass 走的是传统精简路线：

* **MetaTrader 4（MT4）与移动端 App**：提供 Windows 桌面版以及 iOS/Android 移动版（**尚未上线 MT5 或 cTrader**），Mac 电脑须借助免费模拟器 `PlayOnMac` 运行；可交易约 **90+ 种 CFD 资产**（覆盖外汇、贵金属、能源与现货股指，无单只股票 CFD）；
* **MC Wealth 资产管理方案**：向资金量较大的客户开放组合管理与每日账户报告服务，搭配自研财经日历与流动性聚合报价。

![Magic Compass 官方桌面端 MT4、移动端与财经日历生态（magiccompass.com 实拍）](https://cdn.jsdelivr.net/gh/jarlin8/fendou.la@d54d0a4/attachments/magic-compass-magic-compass-platform.png)

---

## 监管边界核查：CySEC `299/16` 与香港 SFC `AXT242` 最新动态

核查欧盟 CySEC 与香港证监会（SFC）公开注册系统（更新至 2026 年 11 月底），摩石集团在欧亚两地的牌照分工与最新变动如下：

* **塞浦路斯 CySEC（`299/16`）**：即 **`Magic Compass Ltd.`**（注册号 `HE341562`，地址位于利马索尔 Sarlo 9），受欧盟 MiFID II 与 CySEC 监管，并在德国 BaFin、意大利 CONSOB、法国、荷兰、西班牙等二十余个欧洲经济区成员国完成跨境报备；零售账户享受 **CySEC 投资者赔偿基金（ICF，上限 2 万欧元）** 与 **强制负余额保护**（官网披露该主体零售 CFD 账户历史亏损率为 **67%**）；
* **香港 SFC（`AXT242`）重要更新**：港股、期货与资管业务由同集团 **`Magic Compass Securities Limited`（摩石證券有限公司，`magiccompasssec.com` / `mcholdings.hk`）** 运营，目前持续活跃持有 **第 1 类（证券交易，2025 年 5 月升级支持通过 HashKey 等持牌交易所综合账户开展虚拟资产交易）、第 2 类（期货合约）、第 4 类（就证券提供意见）与第 9 类（提供资产管理）** 牌照，同时集团还取得香港 **TCSP 信托牌照** 与加拿大 **FINTRAC (`M22044625`)** 注册；
* **⚠️ 香港第 3 类杠杆外汇牌照已结束**：SFC 公开纪录显示，`AXT242` 曾于 **`2021 年 12 月 20 日 – 2025 年 12 月 12 日`** 期间持有香港第 3 类（杠杆式外汇交易）牌照，**现已不再活跃**——即摩石香港主体目前主攻港美股、期货、资管与合规虚拟资产，零售外汇 CFD 请认准塞浦路斯 **`magiccompass.com`（CySEC `299/16`）**。

<!-- wp:buttons {"layout":{"type":"flex","justifyContent":"center"}} -->
<div class="wp-block-buttons">
<!-- wp:button {"backgroundColor":"primary","textColor":"white","style":{"border":{"radius":"4px"}},"fontSize":"medium"} -->
<div class="wp-block-button has-custom-font-size has-medium-font-size"><a class="wp-block-button__link wp-element-button has-white-color has-primary-background-color has-text-color has-background" href="https://s.ssgg.net/vs" target="_blank" rel="nofollow noopener">访问开户通对比全球一线持牌券商</a></div>
<!-- /wp:button -->
</div>
<!-- /wp:buttons -->

---

## 出入金与闲置费条款：0 入金费与每月 15 欧元休眠扣费

依据 `magiccompass.com/more/faq` 与 2025 年 7 月《Costs and Charges Policy》：

* **支持通道与币种**：接受 **银行电汇、借记卡/信用卡及主流电子钱包** 入金（页面标注 `We Accept: Bank Wire`，**无银联人民币或零售 USDT 充提**），账户基础货币可选 **USD、EUR 或 GBP**，**官方不收取入金手续费**；
* **15 欧元/月闲置账户费（Inactivity Fee）**：若交易账户持续一段时期无任何入金、出金或交易动作，平台将按月扣除 **15 欧元** 闲置管理费，直至账户恢复活跃或余额清零。

---

## 与同赛道欧盟 CySEC / 港资背景券商横向微对比

将兼顾塞浦路斯 CySEC 与香港金融牌照背景的 Magic Compass，与同样受 CySEC 或香港监管的 Tickmill、FxPro 及乐天证券香港对比如下：

| 对比维度 | Magic Compass (摩石) | Tickmill | FxPro | 乐天证券香港 (Rakuten) |
| :--- | :--- | :--- | :--- | :--- |
| **核心监管架构** | **CySEC `299/16` + 港 SFC `AXT242` (1/2/4/9)** | FCA / CySEC / FSA / DFSA | FCA / CySEC / FSCA / SCB | **香港 SFC 第 3 类 (`ATB839`)** |
| **最低入金与杠杆** | **100 美元（Raw 5,000）· 1:20–1:30** | 100 美元 · 1:500（FSA）/ 1:30（EU） | 100 美元 · 1:500（SCB）/ 1:30（EU） | 约 1,000 港元起 · 香港法定 1:20 |
| **Raw 账户双边佣金** | **6 美元/手** | **4 美元/手**（Raw） | cTrader 双边 7 美元/手 | 无（纯点差） |
| **交易软件生态** | **仅 MT4** | MT4 / MT5 / TradingView | MT4 / MT5 / cTrader | MT4 / 乐天自研 Web & App |
| **闲置账户扣费** | **每月 15 欧元** | 12 个月后 10 单位 | 6 个月起月扣 10 美元 | 无长期月度账户费 |

---

## 开户通提醒：实盘客观痛点与开户前核验要点

虽然 Magic Compass 在欧盟 CySEC 与香港持牌证券领域具备扎实资质，但在零售外汇实战层面有以下四点需要注意：

1. **Silver 入门户禁用 EA，量化门槛高达 2,500–5,000 美元**：
   * 若你依赖 EA、网格或跟单脚本运行策略，100 美元的 Silver 账户根本无法加载 EA；至少须准备 **2,500 美元（Gold）** 或 **5,000 美元（Raw Spread）** 才能解锁全部自动化交易权限；
2. **零售杠杆默认仅 1:20（最高 1:30）**：
   * 相比提供塞舌尔或毛里求斯 1:500 离岸账户的平台，Magic Compass 的欧盟监管属性决定了它无法满足高杠杆需求，适合低杠杆稳健配置人群；
3. **15 欧元/月闲置扣费与不设免息账户**：
   * 每月 **15 欧元** 的休眠费在同业中偏高，若准备长期空仓观望，务必先出金避免净值被逐步扣减；同时其不支持伊斯兰免隔夜息账户；
4. **区分香港证券 (`AXT242`) 与塞浦路斯 CFD (`299/16`) 业务**：
   * 摩石证券香港（`AXT242`）的第 3 类杠杆外汇牌照已于 **2025 年 12 月** 终止，现主要聚焦港美股、期货、资管及合规虚拟资产业务；开设外汇与贵金属 CFD 请直接认准塞浦路斯 **`magiccompass.com`** 官网。

<!-- wp:buttons {"layout":{"type":"flex","justifyContent":"center"}} -->
<div class="wp-block-buttons">
<!-- wp:button {"backgroundColor":"primary","textColor":"white","style":{"border":{"radius":"4px"}},"fontSize":"medium"} -->
<div class="wp-block-button has-custom-font-size has-medium-font-size"><a class="wp-block-button__link wp-element-button has-white-color has-primary-background-color has-text-color has-background" href="https://s.ssgg.net/vs" target="_blank" rel="nofollow noopener">访问开户通对比全球一线持牌券商</a></div>
<!-- /wp:button -->
</div>
<!-- /wp:buttons -->

---

## 常见问题实务答疑

<!-- wp:rank-math/faq-block {"questions":[{"id":"faq-question-1","title":"Magic Compass (摩石) 受哪些正规机构监管？资金安全吗？","content":"<p>Magic Compass 国际差价合约主体 Magic Compass Ltd.（magiccompass.com）受塞浦路斯证监会（CySEC）监管，牌照号 299/16，零售客户享有欧盟投资者赔偿基金（ICF 最高 2 万欧元）及负余额保护。同集团香港摩石证券有限公司（SFC 中央编号 AXT242）则持有香港第 1、2、4、9 类证券期货与资管牌照。</p>","visible":true},{"id":"faq-question-2","title":"香港摩石证券 (AXT242) 现在还能做香港持牌杠杆外汇吗？","content":"<p>不能。经核查香港证监会（SFC）公开持牌记录，Magic Compass Securities Limited（AXT242）在第 1、2、4、9 类牌照上均正常活跃（且于 2025 年 5 月升级支持虚拟资产交易），但其第 3 类杠杆式外汇交易牌照有效期已止于 2025 年 12 月 12 日。外汇 CFD 交易需通过塞浦路斯持牌主体进行。</p>","visible":true},{"id":"faq-question-3","title":"Magic Compass 的最低入金、点差和佣金是多少？","content":"<p>Silver 账户最低入金 100 美元（0 佣金但禁用 EA）；Gold 账户最低入金 2,500 美元（0 佣金，支持 EA）；Raw Spread 账户最低入金 5,000 美元，点差 0.1 点起，依据 2025 年费用政策对外汇与贵金属收取双边 6 美元/手佣金（股指 1 美元/手）。</p>","visible":true},{"id":"faq-question-4","title":"Magic Compass 的最高杠杆和强平（爆仓）比例是多少？","content":"<p>平台严格遵循欧盟监管规范，官网账号规格显示默认杠杆为 1:5、1:10 与 1:20（合资格客户主要货币对最高 1:30），追保比例 80%，强平（爆仓）比例 50%，并标配零售负余额保护。</p>","visible":true},{"id":"faq-question-5","title":"Magic Compass 支持 MT5、Mac 或银联出入金吗？","content":"<p>目前仅支持 MetaTrader 4（MT4）桌面及移动端，不支持 MT5（Mac 用户须通过 PlayOnMac 运行）；出入金支持银行电汇、借记卡/信用卡及电子钱包，支持 USD、EUR、GBP 结算，不提供银联人民币或零售 USDT 充提。</p>","visible":true},{"id":"faq-question-6","title":"Magic Compass 会收取账户闲置费吗？","content":"<p>会的。根据 2025 年 7 月《Costs and Charges Policy》，若账户持续无任何存取或交易活动，平台保留按月收取 15 欧元闲置费的权利，直至账户恢复交易。</p>","visible":true}]} -->
<div id="rank-math-faq" class="rank-math-block">
<div class="rank-math-list ">
<div id="faq-question-1" class="rank-math-list-item">
<h3 class="rank-math-question ">Magic Compass (摩石) 受哪些正规机构监管？资金安全吗？</h3>
<div class="rank-math-answer "><p>Magic Compass 国际差价合约主体 Magic Compass Ltd.（magiccompass.com）受塞浦路斯证监会（CySEC）监管，牌照号 299/16，零售客户享有欧盟投资者赔偿基金（ICF 最高 2 万欧元）及负余额保护。同集团香港摩石证券有限公司（SFC 中央编号 AXT242）则持有香港第 1、2、4、9 类证券期货与资管牌照。</p></div>
</div>
<div id="faq-question-2" class="rank-math-list-item">
<h3 class="rank-math-question ">香港摩石证券 (AXT242) 现在还能做香港持牌杠杆外汇吗？</h3>
<div class="rank-math-answer "><p>不能。经核查香港证监会（SFC）公开持牌记录，Magic Compass Securities Limited（AXT242）在第 1、2、4、9 类牌照上均正常活跃（且于 2025 年 5 月升级支持虚拟资产交易），但其第 3 类杠杆式外汇交易牌照有效期已止于 2025 年 12 月 12 日。外汇 CFD 交易需通过塞浦路斯持牌主体进行。</p></div>
</div>
<div id="faq-question-3" class="rank-math-list-item">
<h3 class="rank-math-question ">Magic Compass 的最低入金、点差和佣金是多少？</h3>
<div class="rank-math-answer "><p>Silver 账户最低入金 100 美元（0 佣金但禁用 EA）；Gold 账户最低入金 2,500 美元（0 佣金，支持 EA）；Raw Spread 账户最低入金 5,000 美元，点差 0.1 点起，依据 2025 年费用政策对外汇与贵金属收取双边 6 美元/手佣金（股指 1 美元/手）。</p></div>
</div>
<div id="faq-question-4" class="rank-math-list-item">
<h3 class="rank-math-question ">Magic Compass 的最高杠杆和强平（爆仓）比例是多少？</h3>
<div class="rank-math-answer "><p>平台严格遵循欧盟监管规范，官网账号规格显示默认杠杆为 1:5、1:10 与 1:20（合资格客户主要货币对最高 1:30），追保比例 80%，强平（爆仓）比例 50%，并标配零售负余额保护。</p></div>
</div>
<div id="faq-question-5" class="rank-math-list-item">
<h3 class="rank-math-question ">Magic Compass 支持 MT5、Mac 或银联出入金吗？</h3>
<div class="rank-math-answer "><p>目前仅支持 MetaTrader 4（MT4）桌面及移动端，不支持 MT5（Mac 用户须通过 PlayOnMac 运行）；出入金支持银行电汇、借记卡/信用卡及电子钱包，支持 USD、EUR、GBP 结算，不提供银联人民币或零售 USDT 充提。</p></div>
</div>
<div id="faq-question-6" class="rank-math-list-item">
<h3 class="rank-math-question ">Magic Compass 会收取账户闲置费吗？</h3>
<div class="rank-math-answer "><p>会的。根据 2025 年 7 月《Costs and Charges Policy》，若账户持续无任何存取或交易活动，平台保留按月收取 15 欧元闲置费的权利，直至账户恢复交易。</p></div>
</div>
</div>
</div>
<!-- /wp:rank-math/faq-block -->
