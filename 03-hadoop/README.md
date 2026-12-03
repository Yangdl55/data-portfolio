# Hadoop 离线数仓实训

## 1. 做了什么

在 Linux 上独立完成 Hadoop 3.x 伪分布式集群搭建与离线数据处理，覆盖「采集 → 存储 → 计算 → 查询」全链路。

## 2. 内容

| 环节 | 具体工作 |
|---|---|
| 集群部署 | 配置 SSH 免密登录、`core-site` / `hdfs-site` / `yarn-site`，通过 Web UI 监控节点状态，独立排查配置报错 |
| 数据迁移 | Sqoop 完成 MySQL ↔ HDFS 双向导入导出，处理分隔符与字段类型映射 |
| 数仓 | Hive 建库建表（内外部表、分区表），编写 HQL 完成分组聚合、多表关联、Top-N 统计 |
| 计算 | Spark RDD 编程实现词频统计，对比内存计算与 MapReduce 的耗时差异 |
| 辅助 | Shell 脚本批量清洗文本数据，Python 做结果校验 |

## 3. 材料

- `screenshots/`：20 张环境搭建与运行过程截图（集群启动、HDFS 上传、Sqoop 任务、Hive 查询结果、Spark 运行日志）
- HQL 与 Shell 脚本：待整理上传
