# OMAD-6 · 海水养殖设施遥感数据集

[下载数据集 / Download](https://pan.baidu.com/s/19y__E0jwKNvmbLJoe6NA8Q?pwd=t6q7) · 百度网盘 / Baidu Netdisk · 提取码 / Code **`t6q7`**

[论文 / Paper](https://doi.org/10.3390/rs16234522) · [BibTeX](citation.bib) · [中国沿海三期分布图 / Coastal maps](https://github.com/Ainult/Chnia_Mariculture)

OMAD-6 面向六类养殖设施的目标检测与实例分割，包含 **16,270 张影像切片**和 **132,144 个标注实例**。影像采集于 **2021–2023 年**，覆盖中国、智利、挪威沿海及埃及尼罗河流域。每张切片为 512 × 512 像素，原始影像空间分辨率为 0.6 米。

OMAD-6 is a detection and instance segmentation benchmark for six types of aquaculture facilities. The **2021–2023** imagery covers coastal sites in China, Chile and Norway, and the Nile Basin in Egypt. The dataset includes 16,270 patches (512 × 512 pixels at 0.6 m resolution) and 132,144 annotated instances.

## 标注示例 / Annotations

![六列分别展示传统网箱、深水网箱、浮筏、延绳式、筏架和立柱式养殖的实例标注](figures/annotations.png)

下表按图中从左到右的顺序列出六类设施。训练时请从 COCO 标注文件的 `categories` 字段读取类别编号。

The letters identify figure columns. For numeric class IDs, use the `categories` field in the COCO annotations.

| 图列 | 类别 | 养殖方式 | Category |
| --- | --- | --- | --- |
| a | TCC | 传统网箱 | Traditional cage culture |
| b | DWCC | 深水网箱 | Deep-water cage culture |
| c | FRC | 浮筏 | Floating raft culture |
| d | LC | 延绳式 | Longline culture |
| e | RC | 筏架 | Raft culture |
| f | BC | 立柱式 | Bouchot culture |

## 数据划分与评测 / Splits and evaluation

基于 Google Earth 光学影像，使用 SAM 辅助分割并在 Labelme 中人工校正，按 COCO 格式记录水平边界框和实例多边形。下表列出论文第 3.3 节及表 2 的数据划分。

The benchmark uses COCO annotations with horizontal bounding boxes and instance polygons. The split names follow the COCO 2017 convention. The year in those names refers to the convention, while the source imagery dates to 2021–2023.

| 数据划分 / Split | 图像数 / Images | 实例数 / Instances |
| --- | ---: | ---: |
| 训练 / Training | 9,761 | 79,941 |
| 验证 / Validation | 1,624 | 12,883 |
| 测试 / Test | 4,885 | 39,320 |
| **合计 / Total** | **16,270** | **132,144** |

论文表 3 比较了 8 种实例分割方法。测试集上，QueryInst、PointRend 和 CondInst 的 Mask mAP 分别为 **80.9%、80.5% 和 80.2%**。

Table 3 of the [paper](https://www.mdpi.com/2072-4292/16/23/4522) reports mask AP for eight methods on the test split. Compare results using the same split and IoU thresholds (0.50 to 0.95).

<details>
<summary>查看六类原始影像样例 / View image samples</summary>

![六类养殖设施的高分辨率遥感影像，列序与标注图相同](figures/examples.png)

</details>

## 引用 / Citation

Mo, Z., Liang, Y., Chen, Y., Shen, Y., Xu, M., Wang, Z., & Zhang, Q. (2024). [OMAD-6: Advancing Offshore Mariculture Monitoring with a Comprehensive Six-Type Dataset and Performance Benchmark](https://doi.org/10.3390/rs16234522). *Remote Sensing*, 16(23), 4522.

[BibTeX](citation.bib) · The annotation and image examples reproduce Figures 2 and 1 from Mo et al. (2024). The figure panels were extracted from the published article under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Underlying imagery is credited to Google Earth and its providers. Consult the applicable data and imagery terms before redistribution.
