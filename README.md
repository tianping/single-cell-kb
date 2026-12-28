# 单细胞分析知识库

> 收集整理单细胞多组学分析方法、工具与研究报告，覆盖 scRNA-seq、scATAC-seq、Multiome、CRISPR screens、VDJ 等主流技术。

---

## 知识地图

### 一、scRNA-seq 分析 (`01-rnaseq/`)
- [**预处理**](01-rnaseq/preprocessing.md)：质控指标、双细胞去除、归一化、批次校正
- [**降维与聚类**](01-rnaseq/clustering.md)：PCA/Harmony/ScVI、Leiden/Graph-based、分辨率选择、细胞注释
- [**拟时序与 RNA Velocity**](01-rnaseq/trajectory.md)：Monocle3/Slingshot/Palantir、scVelo/CellRank
- [**多数据集整合**](01-rnaseq/integration.md)：Harmony/Seurat v5/LIGER/ScVI
- [**差异表达分析**](01-rnaseq/differential-expression.md)：FindMarkers、Pseudobulk+DESeq2、MAST、Wilcoxon 等 10 种检验方法

### 二、scATAC-seq 分析 (`02-atac/`)
- [**Peak Calling**](02-atac/peak-calling.md)：MACS2/Genrich、细胞级 peak 矩阵构建
- [**Motif 分析**](02-atac/motif-analysis.md)：chromVAR/TFBS 预测、调控网络推断
- [**与 RNA 整合**](02-atac/integration-with-rna.md)：Signac/ArchR/MAESTRO、基因活性评分

### 三、Multiome (RNA + ATAC) 联合分析 (`03-multiome/`)
- [**分析流程**](03-multiome/workflows.md)：WNN/Weighted Nearest Neighbors、多模态降维
- [**常用工具**](03-multiome/tools.md)：Signac、ArchR、MAESTRO、SnapATAC2、Cobolt

### 四、CRISPR Perturbation Screens (`04-crispr/`)
- [体内 CAR-T 双基因敲除筛选绘制协同抗肿瘤基因对（Nature 2026）](04-crispr/2026-11-04-in-vivo-car-t-double-knockout-screen.md) — 耶鲁陈斯迪团队：近5万组合、约4万 DKO 的体内 CRISPR 筛选，NR4A1+SOCS3 双敲诱导单敲不明显的代谢增强，跨 CAR 结构与实体瘤/血液瘤模型验证
- [**Pool-seq 设计**](04-crispr/pool-seq.md)：sgRNA 设计原则、文库复杂度、对照设置
- [**MAGeCK 分析**](04-crispr/mageck-analysis.md)：MAGeCK-VISPR、MAGeCK-Flute、必需基因鉴定
- [**Perturb-seq**](04-crispr/perturbseq.md)：CROP-seq/ENCODE、单细胞表型读出、因果推断

### 五、VDJ (TCR/BCR) 受体库分析 (`05-vdj/`)
- [**VDJ Tools**](05-vdj/vdj-tools.md)：VDJtools/ImmuneDB/Change-O、克隆型定义
- [**Clonotype 分析**](05-vdj/clonotype-analysis.md)：克隆扩增、V/J 基因使用、SHM 分析、抗原特异性推断

### 六、通用工具横评 (`06-tools/`)
- [PANBIOTA：AI 智能体两周重写的计算生物学工具链，能试但先别用于正式结果（动脉图灵 + 仓库文档核对）](06-tools/2026-12-28-panbiota-meridian-ai-built-compbio-stack.md) — MERIDIAN 降维近邻保留 0.364（其他最高 0.324），130 万细胞 5.5 秒；原文拿 CPU 版 UMAP 比速度；差异丰度旧版受测序深度影响误判 27.4%，新版自称改善；无同行评议、版本几天一变；附工具对照表、三项必做检查和安装命令 (2026-12-28)
- [**Seurat (R)**](06-tools/seurat.md)：v5 新特性、WNN、空间转录组支持
- [**Scanpy (Python)**](06-tools/scanpy.md)：AnnData 生态、scVI 集成、大规模数据
- [**Loupe Browser**](06-tools/loupe.md)：可视化交互、无代码探索
- [**云平台**](06-tools/cloud-platforms.md)：Terra、DNAnexus、Seven Bridges、Partek Flow

### 七、重要论文与综述 (`07-papers/`)
- **综述合集**：技术综述、方法比较、最佳实践
- **新方法论文**：新算法、新工具、benchmark 研究
- [220 多篇论文报告了「不可能存在的蛋白质」：细胞系缺基因却有 Western blot 条带（Nature 新闻 / BioArt）](07-papers/2026-11-23-phantom-proteins-cell-lines-western-blot.md) — Sholto David 在 20 种常用细胞系上查到 221 篇论文 230 处「幽灵蛋白」：MCF-7 的 caspase-3（49 篇）、Jurkat 的 BAX（47 篇）、PC-3 的 STAT3（35 篇）；原因可能是细胞系错认或污染、抗体不特异、论文工厂、细胞系遗传漂变；已至少 5 篇撤稿、3 篇更正、4 篇关注声明；启示：条带不等于蛋白，用 DepMap/Cellosaurus 和测序数据核对细胞系身份 (2026-11-23)

### 八、资源与教程 (`08-resources/`)
- **公开数据集**：PBMC、Tabula Sapiens、Human Cell Atlas、10x 官方数据
- **教程合集**：官方教程、社区教程、工作坊材料
- **课程与工作坊**：Satija Lab、Theis Lab、Linnarsson Lab 等
- [华大系创业版图：诺禾、贝瑞、吉因加、碳云、微基因、零一生命（郴新 IVD原料观察）](08-resources/2026-12-08-bgi-alumni-genomics-startups.md) — 测序行业背景：华大 1999 创立，2014–15 年核心人才出走潮（「华小/华创」）；诺禾（李瑞强，科研测序，2021 科创板）、贝瑞（高扬，NIPT，2017 借壳）、吉因加（易鑫，肿瘤 NGS/MRD）、碳云（王俊/李英睿，生命大数据+AI）、微基因（陈钢，消费级）、零一生命（王晓凯，微生态）；规律：不换行业、在熟悉环节做细分 (2026-12-08)

---

## 已收录笔记索引

| 分类 | 笔记 | 日期 | 标签 |
|------|------|------|------|
| 06-tools | [PANBIOTA：AI 智能体两周重写的计算生物学工具链，能试但先别用于正式结果（动脉图灵 + 仓库文档核对）](06-tools/2026-12-28-panbiota-meridian-ai-built-compbio-stack.md) | 2026-12-28 | scrna, umap, clustering, differential-abundance, ai-agent, benchmark |
| 07-papers | [220 多篇论文报告了「不可能存在的蛋白质」：细胞系缺基因却有 Western blot 条带（Nature 新闻 / BioArt）](07-papers/2026-11-23-phantom-proteins-cell-lines-western-blot.md) | 2026-11-23 | research-integrity, cell-lines, western-blot, antibody, mcf-7, contamination |
| 01-rnaseq | [差异表达分析](01-rnaseq/differential-expression.md) | 2026-08-19 | rnaseq, differential-expression, seurat, pseudobulk, deseq2, mast |
| 01-rnaseq | [质控与预处理](01-rnaseq/preprocessing.md) | 2026-08-19 | rnaseq, preprocessing, qc, seurat, harmony |
| 01-rnaseq | [降维、聚类与细胞注释](01-rnaseq/clustering.md) | 2026-08-19 | rnaseq, clustering, annotation, monocle3, celltypist |
| 01-rnaseq | [拟时序与 RNA Velocity](01-rnaseq/trajectory.md) | 2026-08-19 | rnaseq, trajectory, pseudotime, rna-velocity, scvelo, cellrank |
| 01-rnaseq | [多数据集整合](01-rnaseq/integration.md) | 2026-08-19 | rnaseq, integration, batch-correction, harmony, scvi |
| 02-atac | [Peak Calling](02-atac/peak-calling.md) | 2026-08-19 | atac, peak-calling, macs2, genrich |
| 02-atac | [Motif 分析](02-atac/motif-analysis.md) | 2026-08-19 | atac, motif, chromvar, transcription-factor |
| 02-atac | [与 RNA 整合](02-atac/integration-with-rna.md) | 2026-08-19 | atac, rna, integration, signac, archr |
| 03-multiome | [分析流程](03-multiome/workflows.md) | 2026-08-19 | multiome, rna, atac, wnn, signac |
| 03-multiome | [常用工具](03-multiome/tools.md) | 2026-08-19 | multiome, tools, signac, archr, maestro |
| 04-crispr | [Pool-seq 设计](04-crispr/pool-seq.md) | 2026-08-19 | crispr, pool-seq, library-design |
| 04-crispr | [MAGeCK 分析](04-crispr/mageck-analysis.md) | 2026-08-19 | crispr, mageck, screen-analysis |
| 04-crispr | [Perturb-seq](04-crispr/perturbseq.md) | 2026-08-19 | crispr, perturbseq, single-cell |
| 05-vdj | [VDJ Tools](05-vdj/vdj-tools.md) | 2026-08-19 | vdj, tools, immunoseq |
| 05-vdj | [Clonotype 分析](05-vdj/clonotype-analysis.md) | 2026-08-19 | vdj, clonotype, immune-repertoire |
| 06-tools | [Seurat](06-tools/seurat.md) | 2026-08-19 | tools, r, seurat, single-cell |
| 06-tools | [Scanpy](06-tools/scanpy.md) | 2026-08-19 | tools, python, scanpy, single-cell |
| 06-tools | [Loupe Browser](06-tools/loupe.md) | 2026-08-19 | tools, visualization, loupe, 10x |
| 06-tools | [云平台](06-tools/cloud-platforms.md) | 2026-08-19 | tools, cloud, terra, dnanexus, sevenbridges |
| 07-papers | [Virtual Biotech：Science 多智能体药物研发框架 8G 显卡复现 + GHIST 病理组学番外](07-papers/2026-09-29-virtual-biotech-multagent-science-drug-discovery-repro.md) | 2026-09-29 | multiagent, drug-discovery, science, virtual-biotech, ghist, spatial-transcriptomics, tau |
| 08-resources | [华大系创业版图：诺禾、贝瑞、吉因加、碳云、微基因、零一生命（郴新 IVD原料观察）](08-resources/2026-12-08-bgi-alumni-genomics-startups.md) | 2026-12-08 | industry, bgi, novogene, berry-genomics, geneplus, icarbonx, nipt, sequencing-service |

> 新增笔记时，请同步更新此表。

---

## 文件命名约定

- 笔记文件：小写英文连字符（如 `preprocessing.md`、`scvi-integration.md`）
- 剪藏/待整理文件：放 `inbox/`，命名 `YYYY-MM-DD-关键词.md`
- 每篇笔记顶部建议保留：
  ```
  # 标题
  tags: [rnaseq, preprocessing, seurat]
  > 来源：[文章/论文/文档名](链接) · 日期
  ```

---

## 收录流程（参考 ai-news-kb）

新内容收录时，**一次性完成**：

1. **创建笔记文件** → 对应分类目录
2. **更新 `_sidebar.md`** → 对应分类下添加链接
3. **更新 `README.md`** → 同步知识地图简介 + 索引表
4. **验证** → 读取确认无误
5. **Git push** → `cd ~/.openclaw/workspace/single-cell-kb && git add -A && git commit -m "add: 笔记标题" && git push`

---

## 使用方式

- **日常收集**：发链接/文件/想法给我，我抓取整理归档
- **主题深挖**：说"帮我整理一下 RNA velocity 的最新方法"，我搜索收集
- **工具对比**：说"对比一下 Seurat v5 和 Scanpy 在大数据集上的表现"，我生成对比笔记
- **文献跟踪**：重要期刊新刊、bioRxiv 预印本、会议墙报