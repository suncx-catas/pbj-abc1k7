[English](README.md) | 中文

# 多组学证据揭示 *ABC1K7* 调控椰子驯化中的防御释放与碳重分配

**作者：** 游宁焕†，凌黄生†，陈静，李文饶，黄梦醒，张宇，曹红星*，孙程旭*（`suncx@catas.cn`，ORCID：`0009-0007-9841-9000`）  
**单位：** 中国热带农业科学院椰子研究所（CRI-CATAS）、河南大学、中南大学湘雅医学院附属海口医院、海南大学  
**目标期刊：** *Plant Biotechnology Journal*（PBJ）  
**版本：** PBJ V39.1（2026-06-18）

> ⚠️ **坐标待核实——ABC1K7 位点：** 本文引用的 Chr5 约 20 Mb 坐标正在核实中，不应作为定论引用。Chr5 约 44.4 Mb 处有一候选位点（COCNU_11G011440）正在核查，尚未得出结论。

## 核心亮点

- **五维多组学全景整合**：融合 X 射线 CT 无损表型组（7,686 张 DICOM 切片，跨度约 1,200 HU）、广泛靶向与非靶向代谢组、TMT 定量蛋白组、转录组与群体基因组。
- **防御向生长的碳代谢重分配**：野生高种 CK 同时高投入物理防御（7.9 mm 厚壳）与黄酮苷类化学防御，而驯化矮种 W5 释放防御程序，将碳源系统性重定向至核苷酸与氨基酸合成（如 dIMP 34.6×、L-脯氨酸 4.1×）及胚乳加速发育。
- **发育渠道化（Canalization）的转录定量指标**：34 个核心黄酮合成酶基因在生物学重复间的表达变异系数（CV）揭示，CK 在 TP2 处于高度受控的发育渠道化状态（CV = 0.172），而 W5（CV = 0.485，上升 182%）与 W6（CV = 0.579）表现为人工选择驱动的去渠道化（Decanalization）。
- ***ABC1K7* 主效选择清除**：群体遗传学将最强选择信号收敛至 Chr5:19.75–20.35 Mb 含 *ABC1K7* Y→F 错义突变的低重组祖先单倍型块（π 比值峰值 = 28.7；CDI-core ROH 在 W5 中占比 76%，CK 中为 59%）。

## 摘要

本研究整合 CT 表型组、靶向/非靶向代谢组、TMT 蛋白组、转录组与群体基因组五层互补数据，系统解析了改良矮种椰子（W5、W6）与地方高种（CK）果实发育的结构与代谢差异。基于约 1,200 HU 动态范围的 CT 发育时钟实现了对果实四层组织的无损追踪。代谢组与转录组共同表明，CK 维持高度渠道化的黄酮防御程序（TP2 核心酶 CV = 0.172），而 W5 发生调控释放（CV = 0.485），并将碳流重定向至核苷酸和氨基酸合成。群体基因组将全基因组最强选择清除（π 比值 = 28.7）定位于携带 *ABC1K7* Y→F 突变的 Chr5 低重组祖先单倍型块。本研究将生长–防御权衡范式拓展至多年生热带木本果树，建立了可复用的多年生作物驯化多组学研究框架。

## 仓库目录

| 路径 | 说明 |
|:-----|:-----|
| `PBJ_V39.1.md` | 论文完整手稿（PBJ V39.1） |
| `figures/Fig1.png` – `figures/Fig6.png` | 主图 Fig1–Fig6（以手稿图注为准：Fig1 CT 发育时钟、Fig2 代谢组、Fig3 转录 CV、Fig4 探索性 CT–代谢物相关（n = 5）、Fig5 萌发预测、Fig6 模型）。注：无专门的选择清除图，选择扫描结果在手稿 §2.7 正文；此前 README 的 Fig4/Fig5 标注有误。 |
| `figures/FigS1.png` – `figures/FigS6.png` | 补充图 FigS1–FigS6 |

## 相关研究仓库（中国热科院椰子研究所研究平台）

- [`hr01-breeding`](https://github.com/suncx-catas/hr01-breeding) — 椰子育种经验指标简化的正向–反向多组学验证框架
- [`icp-24snp`](https://github.com/suncx-catas/icp-24snp) — 椰子品种工业原料鉴定的 24-SNP 芯片面板
- [`fc05-endosperm-atlas`](https://github.com/suncx-catas/fc05-endosperm-atlas) — 椰子液/固胚乳多组织发育代谢图谱
- [`jxb-endo-dev`](https://github.com/suncx-catas/jxb-endo-dev) — 椰子胚乳液态向固态发育转变的多组学解析
- [`bmc-endosperm`](https://github.com/suncx-catas/bmc-endosperm) — 椰子胚乳驯化中的转录精简与转录后解偶联
- [`ptm-align`](https://github.com/suncx-catas/ptm-align) — 椰子初生加厚分生组织跨物种功能对齐框架

## 许可协议

MIT License

## 更正说明（2026-12-13）

手稿中 CT–代谢物相关结论已降格：n = 5 个时间点均值下，949 对 |r| ≥ 0.8 仅为探索性、未经多重校正的描述计数（不是显著关联），摘要“CK 为零”说法与全部偏相关结果已撤回，待带重复的原始数据重做。五层统一定义为 CT 表型组、代谢组、转录组、蛋白组与群体基因组；只有群体基因组层指向位点。600 kb 区间称 CDI-core（区别于 24-SNP 面板研究中约 5.9 Mb 的 CDI-panel）。ROH 密度、图 S5 的 CV 梯度、果实样本账目（100 个中 25 个去向未明）、PRJNA1477953 数据类型归属已在手稿中更正。2026-12-13 经提交者 NCBI Submission Portal 账号核实：BioProject PRJNA1477953（"Transcriptomic profiling of coconut endosperm development across three cultivars reveals decanalization of flavonoid pathway during dwarf cultivar domestication"）为作者上传的 RNA-seq 数据——27 个样本（W5/W6/CK × TP1/TP2/TP3 × 3 个生物学重复；NovaSeq 6000 双端 150 bp，约 6 Gb/样本；BioSample SAMN60825199–SAMN60825225；SRA run SRR39650742–SRR39650768）——目前处于 embargo 状态（to be released），计划 2027-12-31 公开释放；在此之前公开检索不到属正常。
