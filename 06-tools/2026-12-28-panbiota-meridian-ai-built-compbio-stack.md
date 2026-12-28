# PANBIOTA：AI 智能体两周重写的计算生物学工具链，能试但先别用于正式结果（动脉图灵 + 仓库文档核对）

- **收藏日期**：2026-12-28
- **来源**：微信公众号「动脉图灵」，2026-12-28
- **原标题**：生信圈地震！Claude Science之父指挥AI智能体重写22种算法，要把全球生物学数据重新分析一遍！
- **URL**：https://mp.weixin.qq.com/s/3hCOxYeYBWKYp1fFqAp5ag
- **仓库**：https://github.com/openevidence/panbiota （MIT，20 Star，PyPI 0.3.0，2026-12-16 建）；[MERIDIAN](https://github.com/openevidence/meridian)（0.27.1）
- **标签**：#scRNA-seq #降维 #聚类 #差异丰度 #AI智能体 #benchmark
- **相关**：[Scanpy](scanpy.md) · [Seurat](seurat.md) · [差异表达分析](../01-rnaseq/differential-expression.md)

> 一句话：Alec Tarashansky（SAM、SAMap 作者，现在 OpenEvidence）用多个大模型做出一整套单细胞和基因组工具，速度很快，文档也坦诚列出缺陷。**目前几乎全是开发者自测，没有同行评议，版本几天一变。**

> 利益说明：开发中用 Claude 审查代码，而整理本笔记的助手也是 Claude。

## 核心工具对应关系

| 步骤 | 新工具 | 调用 | 对应的常用工具 |
|---|---|---|---|
| 环境 RNA、双细胞、去噪、批次 | Meniscus | `pb.pp` | SoupX / CellBender、scDblFinder、Harmony |
| 降维可视化 | MERIDIAN | `pb.embed` | UMAP、t-SNE、PaCMAP |
| 聚类 | FISSURE | `pb.cluster` | Leiden、Louvain |
| 轨迹 | Rheon | `pb.traj` | Monocle3、scVelo |
| 差异丰度 | Fulcrum | `pb.da` | Milo |
| 差异表达 | Isocline | `pb.de` | pseudobulk + DESeq2 / edgeR |
| 调控网络 | Nomos | `pb.grn` | SCENIC |
| 空间组学 | SOLSTICE | `pb.spatial` | BayesSpace、CellChat 等 |
| scATAC | INTAGLIO | `pb.atac` | ArchR、Signac |

「对应的常用工具」是我按功能归类的。另有比对、组装、变异检测、同源搜索和系统发育工具。数据基于 AnnData，能和 Scanpy 流程衔接。

## 评测数字怎么读

**降维质量（20 个未见过的数据集，开发者自测）**
- 9 项指标中 5 项第一，其余第二
- 近邻保留率约 **0.364，其他方法最高 0.324**。有进步，但三分之二的近邻关系仍会丢失。**二维图依然不能用来判断群间距离或下结论**

**速度**
- 130 万细胞 H100 上约 5.5 秒。原文拿来对比的 UMAP 18.3 分钟是 **CPU 版**，硬件不同
- 同样用 H100，AnchorMap 是 8.7 秒。中小数据集上，MERIDIAN 平均 1.52 秒，**比 cuML 的 GPU 版 UMAP（1.15 秒）还慢**
- 优势主要在大数据和省内存

**「零调参」**：指用户不用调。项目自己写明，MERIDIAN 内部仍有 9 个未经推导的固定常数。

## ❗已知缺陷（项目文档自述）

- **差异丰度受测序深度影响**：Fulcrum 0.9.0 在一组细胞深度降到三分之一、群体组成没变时，误判 27.4% 的细胞丰度变化。最新的 0.19.0 在类似测试的 50 次中误报 0–3 次，**自称大幅改善，尚无独立验证**
- **聚类**：文档记录过大数据集可能过度拆分、0.5% 以下稀有群可能漏掉；新版称已改进
- **调控网络**：结果随随机种子和细胞顺序变化
- **轨迹**：方向是启发式推断，不同种子结果不同
- **空间**：输入 0/1 矩阵会产生大量假的空间变异基因，须用原始计数
- **scATAC**：要用 fragment 计数，不要用 Tn5 插入计数

**版本风险**：两周内 Fulcrum 从 0.9 到 0.19，主包对新版子工具的适配还有未关闭的问题。今天的结果，下周可能重现不了。

## 我的建议

**可以试**
- 用 MERIDIAN 给大图谱快速出图，或把新细胞投影到已有图上而不移动旧点
- 用作交叉验证：与现有流程结论一致，更放心；不一致，去查原因

**暂时不要**
- 作为论文主要结果的唯一依据
- 用于临床或收费服务的正式交付
- 用 `pb.da`、`pb.de` 直接替代 pseudobulk 差异分析

**上手前必做三项检查**
1. **打乱标签**：随机分配供体的条件后重跑，应几乎没有显著结果
2. **看深度**：比较各组 UMI 中位数，差异大时先降采样到一致再比
3. **换种子**：至少跑 3 个随机种子，看结论是否稳定

## 安装

```bash
python -m venv pb && source pb/bin/activate   # Python 3.10+
pip install meridian-embed                    # 只试降维，CPU 即可
pip install "panbiota[scrna]"                 # 完整 scRNA-seq 流程
pip freeze > panbiota-versions.txt            # 必须锁定版本
```

```python
from meridian import MERIDIAN
# 输入 PCA 或 Harmony 后的低维矩阵
adata.obsm["X_meridian"] = MERIDIAN().fit(adata.obsm["X_pca"]).embedding_
```

在集群上用独立环境，提交到计算节点运行。上面 AnnData 的写法是我按 MERIDIAN 接口补的，没有运行过。

## 更大的意义和风险

- 作者想从原始数据开始，统一重算全球公开单细胞数据，称已清洗约 14.8 亿细胞。**统一流程便于比较，但一个算法偏差也会传遍所有数据集**
- 社区讨论提出两点很有价值：工具应能回答「**无法判断**」，而不是总给一个看似正常的结果；流程应自带阴性对照
- 写代码变便宜后，**独立评测和生物学验证**会成为更稀缺的工作

## 核对结果

- ✅ 仓库、作者、工具功能、评测数字、已知缺陷：与仓库文档一致
- ⚠️ 14.8 亿细胞、1.2 亿细胞图谱：来自作者在 X 上的说法，没有核对
- ⚠️ 原文「首个达到同类最优」是作者自己的判断
- 我没有安装或运行

**资料**：[PANBIOTA 文档](https://github.com/openevidence/panbiota#readme) · [MERIDIAN 评测与局限](https://github.com/openevidence/meridian#honest-trade-offs-and-limitations) · [Fulcrum](https://github.com/openevidence/fulcrum) · [社区讨论](https://github.com/openevidence/panbiota/issues/1)
