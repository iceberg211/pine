# Adaptive Trend Finder Pro 使用说明

主脚本：[adaptive_trend_finder_pro.pine](./adaptive_trend_finder_pro.pine)（Pine Script v6）

基于 Julien Eche 原版 **Adaptive Trend Finder** 优化增强，在最新一根 K 线上对候选周期做单遍中心化 OLS 回归搜索，自动挑选 Pearson's R 最高的周期拟合线性/对数回归通道，并提供内外轨区域、通道信号标记、右侧价格标签、HUD 信息面板与收盘警报。

---

## 一、核心功能

1. **自适应周期搜索**：
   - **Short-Term (20-200)**：步长 10，共 19 个候选周期。
   - **Long-Term (300-1200)**：步长 50，共 19 个候选周期。
   - **Custom**：自定义最小周期（10–1150）、最大周期（20–1200）与步长（最多 60 个候选周期）。
2. **双坐标系与稳健通道宽度**：
   - 支持**对数坐标（Log Scale）**与**线性坐标（Regular/Linear）**，需与图表右下角刻度设置保持一致，避免通道发散或交叉。
   - 支持 `Standard (OLS)` 标准差与 `Robust (MAD)`（中位数绝对偏差 × 1.4826）两种波动率算法，后者可减少极端影线/插针拉宽通道的影响。
3. **双层通道与视觉配色**：
   - 外轨（默认 `2.0σ`）与可选内轨（默认 `1.0σ`）构成分层供需填充区域。
   - 默认按趋势自动着色：当 `|R| >= Min Trend Strength (R)` 时显示多头/空头色，低于阈值自动切换为中性虚线区间样式。
   - 可选右侧边界价格标签，显示 Upper / Mid / Lower 价格及相对当前收盘价的偏离百分比。
4. **通道信号与警报**：
   - **拒绝信号（高抛低吸）**：影线刺破外轨且收盘拉回通道内，带冷却周期防止连续刷屏。
   - **突破与反转信号（破位反转）**：连续 N 根（`Breakout Confirm Bars`）收盘收在外轨之外；顺势显示 `BO ▲ / BD ▼`，逆原通道方向显示 `Rev ▲ / Rev ▼`。
   - **收盘警报**：通过 `alert(..., alert.freq_once_per_bar_close)` 触发，仅在实时 K 线收盘确认时发送；创建 TradingView 警报时请选择 **任何 `alert()` 函数调用**。
5. **HUD 信息面板**：
   - 展示当前状态（`UPTREND / DOWNTREND / RANGE`）、自动选定周期、趋势强度与有符号 Pearson's R、当前 Z-Score 与通道分位百分比、最新信号状态（含近 3 根事件回溯），以及日线/周线上的拟合年化收益率（`Trend CAGR`）。

---

## 二、快速使用

1. 打开 TradingView，进入底部 **Pine 编辑器**。
2. 复制 [adaptive_trend_finder_pro.pine](./adaptive_trend_finder_pro.pine) 的全部源码并粘贴保存。
3. 点击 **添加到图表**。
4. 确保脚本设置中的 `Use Logarithmic Scale` 与图表右下角的 **Log（对数）** 开关状态一致。

---

## 三、主要参数说明

| 参数组 | 参数 | 默认值 | 说明 |
|---|---|---|---|
| `CHANNEL SETTINGS` | `Use Logarithmic Scale` | `true` | 对数回归拟合开关，需匹配图表刻度 |
| `CHANNEL SETTINGS` | `Period Mode` | `Short-Term (20-200)` | 周期搜索范围（短期 / 长期 / 自定义） |
| `CHANNEL SETTINGS` | `Deviation Mode` | `Standard (OLS)` | 通道宽度计算方式（OLS 标准差 / MAD 稳健标准差） |
| `CHANNEL SETTINGS` | `Outer / Inner Deviation (σ)` | `2.0 / 1.0` | 外轨与内轨标准差倍数 |
| `CHANNEL SETTINGS` | `Min Trend Strength (R)` | `0.5` | 低于该阈值视为震荡/弱趋势，切换中性虚线 |
| `SIGNALS & ALERTS` | `Breakout Confirm Bars (Close)` | `1` | 突破/反转所需的连续外轨外收盘 K 线数（1–5） |
| `SIGNALS & ALERTS` | `Enable Bar-Close Alerts` | `true` | 是否在实时 K 线收盘时触发 `alert()` |
| `HUD TABLE SETTINGS` | `Table Position` | `Auto` | 长期模式默认底部居中，其余模式默认右下角 |

---

## 四、注意事项

- 所有绘图与信号评估均在 `barstate.islast` 中动态重绘，属于**当前视窗最优拟合回归通道**，不适用于历史回测信号回溯。
- `Trend CAGR` 仅在日线（加密按 365 天、其他按 252 个交易日）与周线（52 周）图表显示。
- 信号标签上限为 `max_labels_count = 150`，极端参数下超限时 TradingView 会自动移除较早的标签。

---

## 五、许可证

基于 Julien Eche 的 Adaptive Trend Finder（Copyright © 2023-present, Julien Eche）优化增强，按 **GPL-3.0** 协议分发。
