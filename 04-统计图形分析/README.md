# 04-统计图形分析

本目录研究**信息图形或独立统计可视化中借用的统计图形**。分析从源数据结构出发，明确字段类型、数据映射、聚合计算、视觉编码、比例尺与适用边界。统计图形是数据到视觉标记的映射方法，不是01中的基础信息组织逻辑，也不是02中的市场表现标签。

## 模块导航

- [00｜统计图形分析说明](./00-统计图形分析说明.md)：模块定位、跨系统关系及其在信息图形设计链路中的调用位置。
- [01｜统计图形数据模型与编码机制](./01-统计图形数据模型与编码机制.md)：五步制图流水线、基础数据类型、字段映射、聚合算子、色彩比例尺和几何校准。
- [02｜31种统计图形全目录与选型映射表](./02-31种统计图形全目录与选型映射表.md)：按功能组梳理图表模型、必填字段、可选字段、聚合口径、适用任务与误用边界。
- [03｜统计图形实战应用与变体汇编](./03-统计图形实战应用与变体汇编.md)：收录经过真实案例分析与人工确认的变体经验；不得凭空补造案例。

## 与其他系统的关系

- [01-信息图形数据逻辑](../01-信息图形数据逻辑/README.md)：五种基础信息组织逻辑，是唯一的基础类型学。
- [02-信息图形类型案例](../02-信息图形类型案例/README.md)：案例原图与完整案例档案的归属位置；本目录不复制案例。
- [03-ISOTYPE信息图](../03-ISOTYPE信息图/README.md)：标准化图符与象形统计专项。
- [05-Gestalt视觉组织原则](../05-Gestalt视觉组织原则/README.md)：用于检验分组、图底与知觉可读性。
- [06-通用视觉风格克隆系统](../06-通用视觉风格克隆系统/README.md)：处理表现层风格，不得篡改数据比例尺和数值编码。

## 案例分析调用规则

对02目录中的每件案例，在其 `03-统计图形分析.md` 中至少记录：

1. 是否存在可追溯的定量字段（number/date）及其来源；
2. 统计图形名称与判断依据；如没有定量映射，明确写“无定量统计图形”；
3. 输入数据的最小记录单元、字段类型和单位；
4. 使用逐行直取（get）还是分组聚合（rollup/rollups）；
5. 聚合算子、分母、统计期间和计算口径；
6. 视觉标记及其位置、长度、面积、角度、颜色等编码映射；
7. 比例尺校准、适用边界和潜在误读。

**兼容声明：** 本次仅建立04的基础方法文档并更新本目录README，不修改02及其他目录中的任何既有案例、编号、分析文件或数据资产。后续案例分析应由用户明确指定或按项目流程新增，不自动批量改写。

## 新增统计图形应用研究案例（5件）

| 编号 | 案例 | 统计图形 | 官方来源 | 分析重点 |
|---|---|---|---|---|
| STAT-R01 | Global CO₂ emissions | 折线图／时间序列 | [Our World in Data](https://ourworldindata.org/grapher/annual-co2-emissions-per-country) | 国家、年份、排放量；累计与年度口径不可混用 |
| STAT-R02 | World population | 折线图／时间序列 | [Our World in Data](https://ourworldindata.org/grapher/population) | 长期趋势、国家筛选、人口单位 |
| STAT-R03 | GDP per capita vs life expectancy | 散点／气泡图 | [Gapminder Tools](https://www.gapminder.org/tools/) | x/y变量、气泡面积、颜色分类与时间动画 |
| STAT-R04 | Global temperature anomaly | 折线图／区间表达 | [NASA GISS](https://data.giss.nasa.gov/gistemp/) | 基准期、异常值定义、时间序列不确定性 |
| STAT-R05 | World energy mix | 堆叠面积图／堆叠柱状图 | [Our World in Data](https://ourworldindata.org/energy) | 构成比例、总量与份额的差异 |

> 状态说明：本批为可复现数据源与图形任务的研究登记。尚未下载并锁定数据快照、计算字段与图形截图，因此不标记为已完成案例。正式分析需按本目录数据模型逐项记录字段类型、聚合算子、分母、单位、比例尺与版本日期。


## 案例库｜新增五件统计图形应用研究

| 编号 | 研究主题 | 统计图形 | 来源 |
|---|---|---|---|
| STAT-0001 | [全球年度CO₂排放](./案例库/STAT-0001-CO2-Emissions/README.md) | 折线图／时间序列 | [Our World in Data](https://ourworldindata.org/grapher/annual-co2-emissions-per-country) |
| STAT-0002 | [全球人口变化](./案例库/STAT-0002-World-Population/README.md) | 折线图／时间序列 | [Our World in Data](https://ourworldindata.org/grapher/population) |
| STAT-0003 | [GDP与预期寿命](./案例库/STAT-0003-GDP-Life-Expectancy/README.md) | 散点图／气泡图 | [Gapminder](https://www.gapminder.org/tools/) |
| STAT-0004 | [全球地表温度异常](./案例库/STAT-0004-Global-Temperature-Anomaly/README.md) | 折线图 | [NASA GISS](https://data.giss.nasa.gov/gistemp/) |
| STAT-0005 | [全球能源结构](./案例库/STAT-0005-World-Energy-Mix/README.md) | 堆叠面积图／堆叠柱状图 | [Our World in Data](https://ourworldindata.org/energy) |

每件档案含README、分析、来源记录、数据字典和CSV结构文件。当前CSV均为待采集结构表，不包含未核实数值。正式案例验收前必须补入源数据快照、访问日期、指标口径、单位、字段来源和复现说明。
