# 其他课程实验

数据挖掘综合实践的其余四个模块，按「方法 → 结论」索引。原始报告与截图在对应文件。

| 模块 | 文件 | 方法 | 关键结论 |
|---|---|---|---|
| 数据预处理 | `01-preprocessing.pdf` | 缺失值（删除 / 均值 / 中位数）、异常值（3σ、IQR）、标准化（Min-Max / Z-score） | 5 万条二手车数据；对比各方法优缺点，确定建模前处理链路 |
| 机器学习 | `02-machine-learning.pdf` | 决策树分类、K-Means 聚类、多元线性回归 | 房价分类准确率 >85%；轮廓系数定 K=3 做市场分层；回归 R²≈0.5，残差在高价位段离散，归因于地段特征缺失 |
| 关联规则 | `03-association-rules.pdf` | Apriori（apyori / mlxtend），支持度 / 置信度 / 提升度筛选 | 挖掘中医病症—证型关联，networkx 绘制关联网络，Lift>1 的规则用于辨证组合 |
| 离群点检测 | `04-outlier-detection.pdf` | Isolation Forest、LOF、Z-Score / IQR | 信用卡欺诈（正例率 0.173%）场景下 IF 的 AUC 达 0.918，优于 LOF；不平衡数据不能用准确率评估 |

`screenshots/`：各实验运行截图与可视化图表。
