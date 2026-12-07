# 综述写作方法

[写作阶段](#写作阶段) · [参考资料](#参考资料)

## 写作阶段

### 1. 检索和筛选

**先做加法。尽可能找到本领域所有论文**

### 2. 阅读文献，明确 GAP

读过已收集的文献后，找出与选题最相近的综述。比较它们的范围与结论，再结合原始研究明确本文的 GAP。

<details>
<summary>已有综述对照表</summary>

**我的题目** 《光电成像系统激光干扰图像复原技术研究进展》

| 已有综述 | 主要覆盖 | Gap |
| --- | --- | --- |
| [李仰亮等（2023），光电成像系统激光防护技术研究进展（特邀）](https://www.researching.cn/ArticlePdf/m00018/2023/52/6/20230192.pdf) | 从系统防护出发。第 4 节讨论计算成像防护与解码，第 5 节区分图像端处理和光学设计结合后端处理，并指出光斑是否完全遮住目标会影响方法选择。 | 文中给出了典型恢复结果，但尚未系统比较不同成像条件下该选哪种方法、光斑内能恢复哪些细节，以及如何核验这些细节与原场景一致。 |
| [Wei 等（2026），The Laser Dazzling and Damage Effect on CCD: An Overview](https://doi.org/10.3390/photonics13060543) | 梳理 CCD 在激光照射下出现的暂时致眩和永久损伤，以及如何定量评价这些效应。 | 器件受影响的程度不能直接说明图中还保留了哪些场景信息。复原需要进一步判断哪些纹理可从光晕中提取、哪些细节需要邻帧或其他波段补充。 |
| [Kotp 与 Torki（2023），Toward Flare-Free Images: A Survey](https://arxiv.org/abs/2310.14354) | 围绕镜头耀斑，讨论形成机理、光学与算法去除方法、数据集的构造，以及 PSNR、SSIM、LPIPS 等指标。 | 迁移到激光饱和光斑时，还需区分核心处的内容缺失与外围光晕的污染。整图分数难以说明遮蔽处的文字或轮廓是否正确，需要相应位置的清晰参考或独立标注。 |

</details>

### 3. 搭提纲

### 4. 写正文

### 5. 写讨论和展望

### 6. 自审与投稿

![写作阶段包括检索和筛选、阅读文献并明确 GAP、搭提纲、写正文、写讨论和展望、自审与投稿。当前在第 2 阶段。](assets/review-progress.png)

## 参考资料

- [综述论文写作](https://www.bilibili.com/video/BV1VobR69Enw)
- [用 Codex 完成 SCI 综述实操](https://www.bilibili.com/video/BV1ZEjz6nEQh)
- [如何撰写和发表综述类学术论文](https://www.bilibili.com/video/BV1Kh4y1x7Xo)
- [研究生写第一篇文献综述的六步法](https://www.bilibili.com/video/BV1T719zhEoK)
- [研究生第一篇综述怎么写](https://www.bilibili.com/video/BV1CQx96tEzz)
- [GPT 五步提问](https://www.bilibili.com/video/BV1i21LYdEsK)
- [如何规范地写一篇综述性论文](https://www.bilibili.com/video/BV15A411h7jG)
- [理工科综述写作经验分享](https://www.bilibili.com/video/BV14c411c7CV)
