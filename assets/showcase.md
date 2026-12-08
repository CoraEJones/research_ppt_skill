# 脱敏公开展示素材说明

本目录中的所有静态样页与动画均基于**公开经典论文、教科书公式或通用科研流程**重新生成，经 PowerPoint 实机渲染导出（16:9，中文字体 Microsoft YaHei，西文字体 Calibri，无阴影平涂风格，全原生线条连接符与原生 OMML 公式），不包含任何未发表项目数据、实验图或机构标识。

| 文件 | 展示类型 | 公开来源与制作说明 |
|---|---|---|
| [demo-literature-comparison.png](demo-literature-comparison.png) | 三栏架构 / 文献对比页 | 公开经典序列建模架构对比（LSTM、ConvS2S、Transformer），展示三栏并列结构简图、复杂度胶囊与统一格式文献引用。 |
| [demo-flowchart-workflow.png](demo-flowchart-workflow.png) | 双层泳道 + 闭环流程图 | 通用科研“提出假设—规划—仿真—实测闭环”协同流程，示范 [流程图与流程讲解框架](../references/flowchart-guide.md) 的顶栏卡片、虚线连接与底部误差回流轨。 |
| [demo-formula-derivation.png](demo-formula-derivation.png) | 公式推导与尺度对照页 | 缩放点积注意力方差稳定推导，展示 PowerPoint 原生 OMML 公式对象与右侧具体维度（d_k = 64）的尺度对比卡。 |
| [demo-ablation-results.png](demo-ablation-results.png) | 定量对比与消融实验页 | 使用 Vaswani 等（NeurIPS 2017）Table 3(A) 公开消融数据，展示原生对比表高亮基准行与原生折线图数据标注。 |
| [demo-mechanism-scan.gif](demo-mechanism-scan.gif) | 原理机制动态对比 GIF | 二次凸损失曲面 L(θ) = θ² 上三种学习率（η = 0.08 / 0.35 / 1.03）的梯度下降轨迹同步动画，演示如何用动图直观呈现机理差异。 |
| [demo-qkv-step-build.gif](demo-qkv-step-build.gif) | 分步点击讲解节奏 GIF | Self-Attention 中 Q、K、V 三路投影的 4 步展开状态合成，演示与口播同步的分步展示节奏。 |

公开参考文献：
- Hochreiter & Schmidhuber, *Neural Computation*, 9(8), 1735–1780 (1997).
- Gehring et al., *ICML*, 1243–1252 (2017).
- Vaswani et al., *NeurIPS*, 30, 5998–6008 (2017). https://arxiv.org/abs/1706.03762
