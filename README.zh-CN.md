# 深冷空分系统液氧联产数据

[English](README.md) · [下载全部数据](https://github.com/wanhanlong1130/asu-lox-operating-limits/archive/refs/heads/main.zip)

本仓库收录论文 *Argon retention and the operating limits of liquid oxygen coproduction in cryogenic air separation* 所用的公开来源记录、仿真原始输出和图表数据。文件采用 UTF-8 编码，空白字段表示未报告或不适用。

| 目录 | 内容 |
|---|---|
| [原始记录](raw/) | 工业上塔的 10 股物流、37 组气液平衡记录、10 组氦换热器试验、两家钢厂的氧产品记录、82 组纯氧饱和蒸气压记录 |
| [仿真结果](simulation/) | 612 个设计工况及 4 组精细扫描，每组 131 个采出量，部分点与主网格重合 |
| [图片数据](figures/) | 图 2–9 的绘图数值，文件名对应图号和分图。图 1 为流程示意图。 |
| [表格数据](tables/) | 表 1–8 的展示值，按论文保留小数位。差值在舍入前计算。 |

## 数据口径

[来源及单位](README.md#source-records)列出了原始文献和对应的数据文件。工业上塔的四个出口来自同一运行点，氩摩尔分数由氮、氧摩尔分数之和与 1 的差值求得。图 2–4 中的 L37 和 V37 分别表示第 37 位进料按液相和气相处理。pp 表示百分点。

[主工况表](simulation/coupled.csv)对应无氩回收的双塔仿真流程。n 为低压塔级数，ph 和 pl 为两塔绝压（bar），draw 为液氧净采出量（kmol/h）。BO、BA、OHN 分别表示塔底氧、塔底氩和塔顶氮的摩尔分数。DTcr 为冷凝蒸发器温差（K），aux 为辅助制冷量（kW）。endK 为两端温差的较小值，minK 和 tapK 分别为冷端供冷与调整供冷位置后的全程最小温差（K）。ref 和 tap 中的 ok 表示通过相应的基准筛选。

图 8 的温差裕量为全程最小温差减去 4.80 K，换算为 mK。将液氧和气氧折算到相同的气体体积基准后，两者的比值乘以 575 kmol/h 得到模型采出量。中南钢铁（SG）的气氧量为中压和低压气氧量之和，中钢公司（CSC）的两个端点对应同一个公开区间。这一换算仅用于对比产品比例，仿真边界仍需工业验证。

图 9 以 152 kPa 为压力归一化基准，温度误差按计算值减去文献值计算。
