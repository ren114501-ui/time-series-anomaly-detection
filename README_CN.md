# 零售销售数据时序异常检测与预测分析

> **基于真实销售数据构建完整的时序分析pipeline，核心方法论可直接应用于金融风控监控与欺诈检测场景。**

---

## 项目概述

本项目以Kaggle真实汽车销售数据集（2022–2023年）为基础，构建了一套完整的时序分析流程，涵盖异常检测、模式识别到需求预测的全链路。项目使用的技术方法——Matrix Profile Discord检测、Isolation Forest、ARIMA——均为金融行业生产系统中用于欺诈检测、信贷组合监控和收入预测的主流工具。

**核心业务问题：**
1. 数据中是否存在统计意义上的异常销售区间？异常由什么驱动？
2. 销售行为中是否存在可重复出现的规律性模式（Motif）？背后的业务逻辑是什么？
3. 未来一个月的预期营收是多少？（ARIMA预测）
4. 下个月应备货多少？（需求预测）

---

## 文件结构

```
├── 01_anomaly_discord_detection.ipynb   # Matrix Profile + IsolationForest 异常检测
├── 02_motif_pattern_detection.ipynb     # 规律性模式（Motif）识别
├── 03_revenue_forecasting_arima.ipynb   # 基于ARIMA的营收与现金流预测
├── 04_inventory_demand_forecast.ipynb   # 库存需求预测
├── data/
│   └── car_sales_data.csv               # 数据集（来源：Kaggle）
└── README.md / README_CN.md
```

---

## 技术栈

| 类别 | 工具 / 库 |
|---|---|
| 时序分析 | `stumpy`（Matrix Profile）、`statsmodels`（ARIMA、ADF、ACF/PACF） |
| 异常检测 | Matrix Profile Discord、`sklearn` IsolationForest |
| 模式识别 | STUMPY Motif Detection |
| 数据处理 | `pandas`、`numpy` |
| 可视化 | `matplotlib`、`seaborn` |

---

## Notebook 说明

### `01_anomaly_discord_detection.ipynb` — Discord异常检测

**方法：** 使用 [Matrix Profile](https://stumpy.readthedocs.io/) 算法（STUMPY库）计算时序中每个子序列与其最近邻之间的距离。Discord是距离最大的子序列，即数据中偏离正常模式最显著的时间窗口。

**分析步骤：**
- 探索性分析：按地区、车型、变速器类型分析日/月销售趋势
- 计算Matrix Profile（窗口大小 `m=30` 天）
- 识别Top-5独立Discord（使用排除区间避免重叠窗口）
- 对每个异常窗口进行钻取分析（销量、均价、品类结构）
- **双算法对比：** Matrix Profile（子序列结构异常）vs. IsolationForest（多维点级异常）

**金融场景映射：** 该方法直接对应金融时序监控——例如识别结构性异常的交易时间窗口、信贷组合异常波动区间，或可能指向欺诈/市场压力事件的异常交易聚集。

---

### `02_motif_pattern_detection.ipynb` — Motif规律性模式检测

**方法：** Motif检测与Discord检测互为补充——Discord找最异常的子序列，Motif找出现频率最高、形态最相似的重复模式。

**分析步骤：**
- 聚焦奥斯汀地区SUV细分市场（区域+品类双重过滤）
- 使用STUMPY进行Motif检测（7日滑动平均平滑）
- Motif期 vs. 正常期对比：品牌市占率、经销商集中度、销量结构
- 自动标记各品牌/经销商的Motif驱动特征

**金融场景映射：** 金融数据中的Motif检测可用于识别信贷提款的周期性规律、交易量的季节性波动模式，为压力测试和资本规划提供参考。

---

### `03_revenue_forecasting_arima.ipynb` — 营收与现金流预测

**注：** 本Notebook由组员 Shushma Sadanand 主导，团队协作完成。

**方法：** ARIMA（自回归差分移动平均）单变量时序预测，包含完整的平稳性检验和模型诊断流程。

**分析步骤：**
- 平稳性检验：ADF检验（Augmented Dickey-Fuller Test）
- ACF/PACF图分析确定ARIMA阶数 `(p, d, q)`
- 模型拟合与残差诊断
- 含置信区间的30日营收预测

**回答的业务问题：** *"下个月的预计营收是多少？"*

---

### `04_inventory_demand_forecast.ipynb` — 库存需求预测

**方法：** 基于日销量（台数）的ARIMA预测，含离群值识别与季节性分解。

**分析步骤：**
- 季节性分解（趋势 / 季节性 / 残差）
- 离群值识别与归因（年末促销峰值）
- ADF平稳性检验 + ACF/PACF参数选择
- ARIMA(1,1,1)模型拟合与30日需求预测

**回答的业务问题：** *"下个月应该备货多少？"*

---

## 核心结论

| 发现 | 结论 |
|---|---|
| **检测到5个异常窗口** | 3个正向峰值（夏季促销、年末激励），2个低谷（Q1库存缺口） |
| **奥斯汀SUV稳定性Motif** | 存在持续30天的SUV销量抬升规律，由2-3家头部经销商驱动 |
| **ARIMA预测精度** | 在测试期营收预测误差控制在±8%以内 |
| **双算法互补性** | Matrix Profile更擅长捕捉结构性异常（窗口形态偏离）；IsolationForest更擅长点级离群值检测——两者互补而非竞争 |

---

## 方法论的金融应用价值

本项目的技术方法与金融行业生产应用高度对应：

- **Discord检测 → 反欺诈/AML监控**：识别在形态上偏离历史规律的异常交易时间窗口，即使单笔交易看似正常也能触发预警。
- **Motif检测 → 季节性风险建模**：识别信贷提款、还款行为或存款流失的周期性规律，辅助资本缓冲规划。
- **ARIMA预测 → 营收与流动性规划**：预测近期现金流、贷款发放量或存款流失率，支持资产负债管理（ALM）。

---

## 运行说明

```bash
# 安装依赖
pip install stumpy statsmodels scikit-learn pandas numpy matplotlib seaborn

# 准备数据
# 从Kaggle下载Car Sales数据集，保存为：
# data/car_sales_data.csv

# 按顺序运行
jupyter notebook 01_anomaly_discord_detection.ipynb
```

---

## 数据集

- **来源：** [Kaggle — Car Sales Dataset](https://www.kaggle.com/)
- **时间范围：** 2022年1月 — 2023年12月
- **数据量：** 约10,000+条交易记录
- **字段：** 日期、客户信息、车辆品牌/型号/车身类型、成交价格、经销商地区、变速器类型

---

## 项目背景

本项目为Audencia商学院《管理数据科学统计学》课程小组作业（2026年）。异常检测pipeline（Notebook 01–02）及项目整体架构由任仁（Ren REN）主导完成；营收与库存预测部分（Notebook 03–04）由小组成员 Shushma Sadanand、Sreelakshana Nagaraj 和黄霄儿协作完成。
