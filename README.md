# Pine Script 指标与策略集合

个人整理的 TradingView Pine Script 指标、策略及配套美股研究笔记，覆盖价格行为、市场宽度、趋势跟踪、支撑阻力与成交量分析等模块。

## 目录结构

```text
pine/
├── pine/
│   ├── adaptive-trend-finder/                 # 自适应回归趋势通道
│   │   ├── adaptive_trend_finder_pro.pine     # Adaptive Trend Finder Pro（主图指标，v6）
│   │   └── README.md                          # 使用说明与参数文档
│   ├── price-action/                          # 价格行为分析
│   │   ├── price_action.pine                  # Price Action Core v2.2（主图指标，v6）
│   │   └── README.md                          # 详细说明与验收清单
│   ├── Support/                               # 支撑阻力与成交量
│   │   ├── Dynamic Volume.pine                # 动态成交量集群与重测信号（主图指标，v6）
│   │   ├── Dynamic Volume README.md           # 技术说明文档
│   │   ├── Resistance Levels.pine             # 支撑阻力位自动识别（主图指标，v6）
│   │   └── Resistance Levels.md               # 使用说明文档
│   ├── 超级趋势/                               # 趋势与 QQE 系列
│   │   ├── A-V2.0.pine                        # Trend Indicator A v2.3（主图指标，v5）
│   │   ├── qqemod.pine                        # 原始 QQE MOD（副图指标，v4）
│   │   ├── QQE副图指标.pine                    # QQE MOD 双线副图（副图指标，v5）
│   │   ├── 集成指标.pine                       # 超级趋势 + QQE 集成（主图指标，v5）
│   │   └── 使用说明.md                         # 集成指标与副图使用说明
│   ├── 市场宽度v5.pine                         # 市场宽度指标（副图指标，v5）
│   └── 神经网络.pine                           # 多指标融合策略（主图策略，v4）
├── 美股策略/                                   # 策略与市场研究笔记
│   ├── 1.定投策略.md                           # 长期投资策略对比（LS / DCA / BTD）
│   ├── 3.市场宽度.md                           # 市场宽度概念简记
│   └── 杠杆轮换策略.md                         # LRS 杠杆轮换策略笔记
└── README.md
```

## 指标与策略一览

| 模块 | 文件 | 名称 | 类型 | Pine 版本 | 简介 |
|---|---|---|---|---|---|
| 趋势通道 | [`pine/adaptive-trend-finder/adaptive_trend_finder_pro.pine`](pine/adaptive-trend-finder/adaptive_trend_finder_pro.pine) | Adaptive Trend Finder Pro | 主图指标 | v6 | 自适应周期 OLS/MAD 回归通道，含高低吸拒绝、破位反转信号、HUD 面板与收盘警报（原作者 Julien Eche） |
| 价格行为 | [`pine/price-action/price_action.pine`](pine/price-action/price_action.pine) | PA Core v2.2 | 主图指标 | v6 | 多周期背景、双层结构与 Brooks 线索，支持极简 / 结构 / 学习三种模式 |
| 市场宽度 | [`pine/市场宽度v5.pine`](pine/市场宽度v5.pine) | 市场宽度 | 副图指标 | v5 | 统计成分股位于 5/20/50/100/150/200 日均线上方的比例，支持随主图自动切换 |
| 支撑阻力 | [`pine/Support/Dynamic Volume.pine`](pine/Support/Dynamic%20Volume.pine) | Dynamic Volume Clusters | 主图指标 | v6 | 自适应上下区域成交量集群与重测信号（原作者 Zeiierman） |
| 支撑阻力 | [`pine/Support/Resistance Levels.pine`](pine/Support/Resistance%20Levels.pine) | Support/Resistance Levels | 主图指标 | v6 | 基于历史枢轴聚集度自动识别关键支撑阻力位与区域 |
| 超级趋势 | [`pine/超级趋势/集成指标.pine`](pine/超级趋势/集成指标.pine) | 超级趋势 + QQE 集成指标 | 主图指标 | v5 | 融合 Trend Indicator A 与双 QQE MOD 信号，含状态表格与警报 |
| 超级趋势 | [`pine/超级趋势/QQE副图指标.pine`](pine/超级趋势/QQE副图指标.pine) | QQE MOD 副图指标 | 副图指标 | v5 | 独立双 QQE + 布林带副图面板，含警报 |
| 超级趋势 | [`pine/超级趋势/A-V2.0.pine`](pine/超级趋势/A-V2.0.pine) | Trend Indicator A (v2.3) | 主图指标 | v5 | 支持 EMA/ALMA/HMA/ZLEMA 等 8 种均线的趋势指标（原作者 DZIV） |
| 超级趋势 | [`pine/超级趋势/qqemod.pine`](pine/超级趋势/qqemod.pine) | QQE MOD | 副图指标 | v4 | 原始 QQE MOD 指标（原作者 Glaz） |
| 策略脚本 | [`pine/神经网络.pine`](pine/神经网络.pine) | NEURAL NETWORK | 主图策略 | v4 | 多 EMA 与多指标融合策略脚本 |

## 快速使用

1. 复制对应 `.pine` 文件的全部源码。
2. 打开 TradingView，进入底部 **Pine 编辑器**，粘贴源码并保存。
3. 点击 **添加到图表**，按需调整参数或创建警报。

> 提示：不同脚本使用 Pine Script v4 / v5 / v6，TradingView 均支持直接运行。

## 配套说明与笔记

### 指标文档
- [Adaptive Trend Finder Pro 使用说明](pine/adaptive-trend-finder/README.md)
- [Price Action Core v2.2 指标说明](pine/price-action/README.md)
- [Dynamic Volume Clusters 技术文档](pine/Support/Dynamic%20Volume%20README.md)
- [Support/Resistance Levels 使用说明](pine/Support/Resistance%20Levels.md)
- [超级趋势 + QQE 集成指标使用说明](pine/超级趋势/使用说明.md)

### 美股策略笔记
- [定投策略笔记（Lump Sum / DCA / BTD）](美股策略/1.定投策略.md)
- [市场宽度概念简记](美股策略/3.市场宽度.md)
- [杠杆轮换策略（LRS）笔记](美股策略/杠杆轮换策略.md)

### 市场宽度使用备注
- 仓库仅保留最终版本 [`pine/市场宽度v5.pine`](pine/市场宽度v5.pine)（已移除旧版 v4）。
- 开启自动切换后支持 `SPX`、`NDX`/`NDQ`、`IXIC`、`DJI`、`RUI`、`RUT`、`RUA`、`VTI`/`CRSPTM1` 等美股指数符号。
- 注意：手动下拉选项中的 `Sse` 和 `HSI` 当前尚未在 `mkt` / `getMarketSymbol` 中配置对应代码映射，选择后会返回无效符号 `'0'`。

## 免责声明

本仓库中的脚本与笔记仅用于学习、研究和复盘，不构成任何投资建议。交易存在风险，请在实盘前充分理解指标逻辑并进行回测与模拟验证。

## 许可证

仓库中部分改编或收录脚本沿用原作者协议（如 CC BY-NC-SA 4.0、GPL-3.0 等）；使用和分发时请保留原作者署名并遵守各脚本对应的许可证要求。
