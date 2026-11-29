# The Invincible v1.23 (MT5) — Architecture Review, `.MQ5` Source Notes & `XAUUSD` Set Presets

> **Documentation & Downloads:** [Full .MQ5 Source Architecture & Specs (EN)](https://unex45.com/en/mql5/180-the-invincible-mt5-source-code/) · [中文完整 .MQ5 源码解析与文档](https://unex45.com/mql5/180-the-invincible-mt5-source-code/) · [Free .EX5 Strategy Tester Build (EN)](https://unex45.com/en/resource/92/) · [免费编译版回测下载 (中文)](https://unex45.com/resource/92/)

![The Invincible MT5 Cover](https://unex45.com/wp-content/uploads/2026/11/unex45-hd-cover-199923.jpg)

## 1. Executive Summary

**The Invincible** (`v1.23`) is a **MT5 Expert Advisor (EA)** engineered for `XAUUSD` on the `M15 / H1` timeframe. This repository provides:
- Technical breakdown of the entry, filter, and risk-management architecture
- Open-source MQL5 execution/drawdown guard header ([`include/TheInvincibleMT5EARiskGuard.mqh`](include/TheInvincibleMT5EARiskGuard.mqh)) for ECN & Prop Firm environments
- Baseline Strategy Tester optimization preset ([`presets/The-Invincible-MT5-EA_RawSpread_M15.set`](presets/The-Invincible-MT5-EA_RawSpread_M15.set))

| Specification | Details |
| :--- | :--- |
| **Strategy / Tool Name** | The Invincible (The Invincible) |
| **Category** | MT5 Expert Advisor (EA) / 自动交易策略 (EA) |
| **Version** | `v1.23` |
| **Recommended Symbols** | `XAUUSD` |
| **Primary Timeframe** | `M15 / H1` |
| **Original Author** | Vitalii Kosov (Rating ★ 5) |
| **Compilable `.MQ5` Reference** | [https://unex45.com/en/mql5/180-the-invincible-mt5-source-code/](https://unex45.com/en/mql5/180-the-invincible-mt5-source-code/) |
| **Free `.EX5` Backtest Package** | [https://unex45.com/en/resource/92/](https://unex45.com/en/resource/92/) |

## 2. Strategy Architecture & Execution Logic (English)

### 核心策略与算法拆解

The Invincible 是一款专为黄金（XAUUSD）打造的AI驱动型MT5智能交易系统，其核心逻辑并非依赖传统的马丁格尔或网格加仓，而是通过神经网络模型与自适应过滤器分析黄金的价格行为、趋势结构及波动率，仅在模型判定为高胜率机会时入场。该系统每笔交易独立开仓，并预设止损止盈，风险回报结构可能呈现“以较大止损博取较小止盈”的非对称特征，但这基于概率模型的统计优势，而非人为摊平亏损。策略中完全摒弃了网格、对冲、套利及高频剥头皮等高风险技巧，确保逻辑透明且可控。

### 实盘运行条件与参数建议

该EA官方推荐运行于XAUUSD的M30图表（本站实测M15/H1亦可兼容），最低入金建议500美元以平衡风险与最小手数限制。对于保守型交易者，建议入金2000美元以上以降低相对风险；而300美元以下账户则属于高风险范畴，可能因经纪商最小手数限制导致仓位比例失控。经纪商方面，推荐使用RAW/ECN账户以获取更低点差，虽然该系统对点差敏感度低于剥头皮策略，但更优的执行环境有助于长期绩效。参数设置上，用户可调整风险百分比及最大同时持仓数，以适应不同风险偏好。

### 风控机制与Prop Firm适配评估

The Invincible 采用硬止损与止盈保护每笔交易，无任何隐藏的恢复系统或亏损加仓行为，因此其风险敞口始终可量化。这一特性使其非常适合自营交易公司（Prop Firm）的严格回撤规则，交易者可通过降低风险参数和限制同时持仓数量来满足FTMO等机构的挑战要求。需注意，系统仍可能经历连续亏损和资金回撤期，这是真实交易策略的正常组成部分。建议评估周期至少3-4个月，以观察其在不同市场环境下的表现。此外，由于不依赖高频或微小价差，该EA对经纪商报价差异的容忍度较高，但不同经纪商的点差、滑点及执行速度仍可能导致结果略有不同。

### 版本交付优势与安装指引

在UNEX45商城购买的版本为1:1完整可读可编译的.mq5源码，无任何账号或经纪商限制，用户可自由审阅、修改及二次开发。相较于MQL5市场仅提供的编译版（官方价399.95美元），本站源码授权价仅完整可编译源码版，并附带AEGIS授权保障，性价比极高。安装时，只需将.mq5文件放入MT5的Experts目录，编译后拖拽至XAUUSD图表，启用算法交易，并根据资金规模设置风险参数即可。系统全自动运行，无需人工干预。

### 与My AI Gold的协同

The Invincible 的入场逻辑与同作者的My AI Gold不同，两者可组合运行以分散黄金交易风险，增加交易机会并降低对单一模型的依赖。但请注意，同账户运行多个EA会增加总体市场风险敞口，需相应调低各系统的风险参数。

## 3. Strategy Tester Charts & Live Execution Snapshots

![The Invincible Backtest & Signal Chart #1](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-199923-1-b5cf6829.png)

![The Invincible Backtest & Signal Chart #2](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-199923-2-ca2908d8.png)

![The Invincible Backtest & Signal Chart #3](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-199923-3-a5b061ab.png)

![The Invincible Backtest & Signal Chart #4](https://unex45.com/wp-content/uploads/2026/11/mql5-shot-199923-4-83c2e3e0.png)

## 4. Technical FAQ (English)

**Q: What is the difference between MQL5 Market ($399.95) and UNEX45 The Invincible full source code (UNEX45 source edition)?**  
MQL5 Market sells a locked compiled .ex5 binary limited to fixed activations. UNEX45 delivers the complete, readable, compilable 1:1 .mq5 source code with zero account locks and full freedom to customize or compile in MetaEditor.

**Q: Can I run The Invincible on unlimited live accounts and Prop Firm challenges?**  
Yes. Because you own the unrestricted .mq5 source code, there are no account number limits, DLL dependencies, or expiration locks—suitable for personal live accounts and Prop Firm evaluations.

**Q: What symbols, timeframe, and account type are recommended for The Invincible?**  
Recommended trading symbol is XAUUSD on M15 / H1 with a low-spread Raw/ECN broker and continuous VPS uptime.

**Q: How do I receive future version updates after buying?**  
Every purchase is permanently bound to your UNEX45 account. Whenever we upload an updated version of The Invincible, download the latest source package free inside Account → My Orders.

---

## 5. 中文策略架构深度解析（The Invincible v1.23）

### 核心策略与算法拆解

The Invincible 是一款专为黄金（XAUUSD）打造的AI驱动型MT5智能交易系统，其核心逻辑并非依赖传统的马丁格尔或网格加仓，而是通过神经网络模型与自适应过滤器分析黄金的价格行为、趋势结构及波动率，仅在模型判定为高胜率机会时入场。该系统每笔交易独立开仓，并预设止损止盈，风险回报结构可能呈现“以较大止损博取较小止盈”的非对称特征，但这基于概率模型的统计优势，而非人为摊平亏损。策略中完全摒弃了网格、对冲、套利及高频剥头皮等高风险技巧，确保逻辑透明且可控。

### 实盘运行条件与参数建议

该EA官方推荐运行于XAUUSD的M30图表（本站实测M15/H1亦可兼容），最低入金建议500美元以平衡风险与最小手数限制。对于保守型交易者，建议入金2000美元以上以降低相对风险；而300美元以下账户则属于高风险范畴，可能因经纪商最小手数限制导致仓位比例失控。经纪商方面，推荐使用RAW/ECN账户以获取更低点差，虽然该系统对点差敏感度低于剥头皮策略，但更优的执行环境有助于长期绩效。参数设置上，用户可调整风险百分比及最大同时持仓数，以适应不同风险偏好。

### 风控机制与Prop Firm适配评估

The Invincible 采用硬止损与止盈保护每笔交易，无任何隐藏的恢复系统或亏损加仓行为，因此其风险敞口始终可量化。这一特性使其非常适合自营交易公司（Prop Firm）的严格回撤规则，交易者可通过降低风险参数和限制同时持仓数量来满足FTMO等机构的挑战要求。需注意，系统仍可能经历连续亏损和资金回撤期，这是真实交易策略的正常组成部分。建议评估周期至少3-4个月，以观察其在不同市场环境下的表现。此外，由于不依赖高频或微小价差，该EA对经纪商报价差异的容忍度较高，但不同经纪商的点差、滑点及执行速度仍可能导致结果略有不同。

### 版本交付优势与安装指引

在UNEX45商城购买的版本为1:1完整可读可编译的.mq5源码，无任何账号或经纪商限制，用户可自由审阅、修改及二次开发。相较于MQL5市场仅提供的编译版（官方价399.95美元），本站源码授权价仅完整可编译源码版，并附带AEGIS授权保障，性价比极高。安装时，只需将.mq5文件放入MT5的Experts目录，编译后拖拽至XAUUSD图表，启用算法交易，并根据资金规模设置风险参数即可。系统全自动运行，无需人工干预。

### 与My AI Gold的协同

The Invincible 的入场逻辑与同作者的My AI Gold不同，两者可组合运行以分散黄金交易风险，增加交易机会并降低对单一模型的依赖。但请注意，同账户运行多个EA会增加总体市场风险敞口，需相应调低各系统的风险参数。

### 常见问题解答（FAQ）

**问：The Invincible 是否使用马丁格尔或网格策略？**  
答：不，该EA完全摒弃马丁格尔、网格、对冲等危险策略，每笔交易独立开仓并设置硬止损止盈，风险透明可控。

**问：这款EA适合Prop Firm（自营交易公司）吗？**  
答：适合。因其严格的风险控制和有限持仓数量，可配置保守参数满足FTMO等机构的回撤要求，但需注意连续亏损期。

**问：最低入金要求是多少？**  
答：官方建议至少500美元。300美元以下属高风险，2000美元以上可追求更保守的风险管理，具体需结合经纪商最小手数。

**问：The Invincible 对经纪商点差敏感吗？**  
答：敏感度较低。系统非剥头皮策略，中等点差差异影响不大，但低点差RAW/ECN账户仍有助于提升长期绩效。

**问：源码版和MQL5编译版有什么区别？**  
答：MQL5市场仅提供编译版（.ex5），无法查看或修改逻辑；本站提供完整.mq5源码，可自由编译、修改，无账号限制。

**问：该EA可以运行在哪些时间周期？**  
答：官方推荐M30，但M15/H1亦可兼容。不同周期可能影响交易频率，建议根据回测结果选择。

## 6. Repository Files & Quick Start

1. **Risk & Spread Guard (`include/TheInvincibleMT5EARiskGuard.mqh`)**: Drop into `MQL5/Include/` when customizing `.MQ5` source code to enforce hard ECN spread caps and FTMO/Prop Firm daily equity drawdown limits.
2. **Baseline Preset (`presets/The-Invincible-MT5-EA_RawSpread_M15.set`)**: Load in MetaTrader 5 Strategy Tester (`Every tick based on real ticks` recommended over 2022–2026 historical data).
3. **Full 1:1 Compilable `.MQ5` Source Code & Updates**: [https://unex45.com/en/mql5/180-the-invincible-mt5-source-code/](https://unex45.com/en/mql5/180-the-invincible-mt5-source-code/) · [中文通道](https://unex45.com/mql5/180-the-invincible-mt5-source-code/)
4. **Free `.EX5` Community Release**: [https://unex45.com/en/resource/92/](https://unex45.com/en/resource/92/) · [中文免费下载](https://unex45.com/resource/92/)

## 7. Related MetaTrader 5 Quant Repositories

- [The Gold Reaper MT5 (MT5 v5.6)](https://github.com/Xiaoniao1337/The-Gold-Reaper-MT5-EA)
- [CryonX EA MT5 (MT5 v1.3)](https://github.com/Xiaoniao1337/CryonX-EA-MT5)
- [Allylla Pullback Bot (MT5 v3.10)](https://github.com/Xiaoniao1337/Allylla-Pullback-Bot-MT5)
- [Complete MetaTrader 4/5 EA & Source Library — UNEX45](https://unex45.com/en/)
