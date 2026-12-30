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
- [06-通用视觉风格克隆系统](../07-视觉风格分析与克隆系统/README.md)：处理表现层风格，不得篡改数据比例尺和数值编码。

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

## 案例库｜统计图形应用研究（STAT-0001—STAT-0014）

| 编号 | 研究主题 | 统计图形 | 来源 |
|---|---|---|---|
| STAT-0001 | [全球年度CO₂排放](./案例库/STAT-0001-CO2-Emissions/README.md) | 折线图／时间序列 | [Our World in Data](https://ourworldindata.org/grapher/annual-co2-emissions-per-country) |
| STAT-0002 | [全球人口变化](./案例库/STAT-0002-World-Population/README.md) | 折线图／时间序列 | [Our World in Data](https://ourworldindata.org/grapher/population) |
| STAT-0003 | [GDP与预期寿命](./案例库/STAT-0003-GDP-Life-Expectancy/README.md) | 散点图／气泡图 | [Gapminder](https://www.gapminder.org/tools/) |
| STAT-0004 | [全球地表温度异常](./案例库/STAT-0004-Global-Temperature-Anomaly/README.md) | 折线图 | [NASA GISS](https://data.giss.nasa.gov/gistemp/) |
| STAT-0005 | [全球能源结构](./案例库/STAT-0005-World-Energy-Mix/README.md) | 堆叠面积图／堆叠柱状图 | [Our World in Data](https://ourworldindata.org/energy) |
| STAT-0006 | [全球CO₂浓度](./案例库/STAT-0006-Global-CO2-Concentration/README.md) | 时间序列折线图 | [NOAA](https://gml.noaa.gov/ccgg/trends/) |
| STAT-0007 | [美国人口金字塔](./案例库/STAT-0007-US-Census-Population-Pyramid/README.md) | 人口金字塔／背靠背条形图 | [U.S. Census Bureau](https://www.census.gov/programs-surveys/acs) |
| STAT-0008 | [全球收入分配](./案例库/STAT-0008-World-Income-Distribution/README.md) | 分布图／分组柱状图 | [World Inequality Database](https://wid.world/data/) |
| STAT-0009 | [美国COVID-19每日病例](./案例库/STAT-0009-US-COVID-Daily-Cases/README.md) | 时间序列折线图 | [CDC](https://data.cdc.gov/) |
| STAT-0010 | [USGS地震震级分布](./案例库/STAT-0010-USGS-Earthquake-Magnitude-Distribution/README.md) | 直方图／频数分布 | [USGS](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_month.csv) |
| STAT-0011 | [美国国债收益率期限结构](./案例库/STAT-0011-FRED-Treasury-Yield-Curve/README.md) | 多序列折线图／期限结构 | [FRED](https://fred.stlouisfed.org/categories/115) |
| STAT-0012 | [NOAA海洋尼诺指数](./案例库/STAT-0012-NOAA-ENSO-ONI-Index/README.md) | 时间序列热力矩阵 | [NOAA CPC](https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/ensostuff/ONI_v5.php) |
| STAT-0013 | [美国CPI分类趋势](./案例库/STAT-0013-BLS-CPI-Category-Trends/README.md) | 多序列折线图／小 multiples | [BLS](https://www.bls.gov/cpi/data.htm) |
| STAT-0014 | [美国ACS家庭收入分布](./案例库/STAT-0014-US-Census-ACS-Income-Distribution/README.md) | 直方图／分组分布图 | [U.S. Census Bureau](https://data.census.gov/) |

每件案例档案的CSV当前为字段结构模板，除非文件明确包含并记录真实数据快照，否则不得视为已完成数据采集。正式复现须补入源数据快照、访问日期、指标口径、单位、字段来源和复现说明。

## 词云的定量边界

[17-CASE-0053 · 同频异形检查](../02-信息图形类型案例/17-词云信息图-Word-Cloud/案例/3230608210-刘韧-Python之禅分组词云/03-统计图形分析.md)对照词频表和字面实测。精确比较应回到源文计数，避免根据文字跨度、字面面积或像素数还原词次。
