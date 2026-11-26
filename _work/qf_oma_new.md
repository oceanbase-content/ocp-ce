|slug|assess-performance-differences-between-mysql-database-and-oceanbase-database|
|---|---|

# 评估 MySQL 数据库和 OceanBase 数据库的性能差异

本页说明把 MySQL 及其兼容数据库的真实流量回放到 OceanBase MySQL 租户，并对比源端与目标端耗时的做法。命令参数见[日志解析](500.log-analysis.md)和[回放执行](600.replay-execution.md)，统计字段见[性能统计与报告](700.performance-report.md)。

## 输入准备

按日志来源选择 `-f`，同一批输入只使用一种格式。

| 来源 | `-f` 取值 |
| --- | --- |
| 自建 MySQL、MariaDB | `MYSQL_SLOW_LOG`、`MYSQL_GENERAL_LOG`、`MYSQL_AUDIT_LOG`、`MYSQL_DATA_X` |
| 阿里云 RDS、PolarDB | `RDS_SLS`、`RDS_AUDIT`、`RDS_DAS`、`DRDS_SLS`、`POLARDB`、`POLAR_DAS`、`ADB`、`TAURUS_DB` |
| 华为云 | `HWC_RDS`、`HWC_RDS_SLOW_LOG`、`HWC_TAURUS_DB` |
| 腾讯云 | `TC_MYSQL_AUDIT` |
| AWS | `AWS_MYSQL`、`AURORA_MYSQL_AUDIT` |
| 百度云、京东云、Google Cloud | `BAIDU_CLOUD_RDS`、`JD_CLOUD_RDS`、`GCP_MYSQL` |
| TiDB | `TIDB_SLOW_LOG`、`TIDB_GENERAL_LOG`（插件） |
| 中间件 | `MYCAT`、`TDDL`、`TDDL_JSON` |
| 网络抓包 | `TCPDUMP_MYSQL`（插件） |

MariaDB 没有专用格式，按其日志形态选用 MySQL 系列取值。云数据库的审计日志需要从控制台导出，导出范围决定回放覆盖的语句集合。

## 操作步骤

除特殊说明外，本文命令均在 OMA 单机版组件根目录下执行（`bin/oma` 为该目录下的入口脚本），命令中的路径为示例路径，请按实际工作目录替换。

1. 解析日志。以自建 MySQL 的通用日志为例：

   ```bash
   export JAVA_OPTS='-Xms256m -Xmx2g'
   bash bin/oma analyze \
     -f MYSQL_GENERAL_LOG -s ./logs/mysql-general.log \
     -o ./work/mysql-canonical \
     --source-type mysql --shards 4 --max-threads 4
   ```

   其中 `export JAVA_OPTS` 用于设置解析进程的 JVM 堆内存，`--source-type` 为源库类型（默认即 `mysql`，可省略），`--shards`、`--max-threads` 控制输出分片数与解析线程数，含义见[日志解析](500.log-analysis.md)的参数表。

   TiDB General Log 由插件解析，需要追加 `--plugins-dir ./plugins`。

2. 编写回放配置。目标为 MySQL 模式租户时设置 `database.tenantMode` 为 `MYSQL`，程序用 `SELECT 1` 做连接验证；租户和集群信息按 OceanBase 常规连接写法包含在 `database.username` 中。注意每个会话实际连到哪个库由事件的 `database` 字段决定，`database.database` 只写入统计库的 `target_endpoint`；源端日志缺库名时该字段是字符串 `null`，连接串随之拼成 `/null`，见[回放执行](600.replay-execution.md)的“会话连到哪个库”。将配置文件保存为 `./work/replay-config.json`（示例路径，后续命令使用它）。

3. 用 `--dry-run` 验证链路。该模式不连接目标数据库，只做解析、过滤和时序控制：

   ```bash
   bash bin/oma replay -c ./work/replay-config.json --dry-run --output-format json
   ```

   重点看对数：输入行数、解析行数、解析失败行数和提交数。

4. 去掉 `--dry-run` 做真实回放：

   ```bash
   bash bin/oma replay -c ./work/replay-config.json
   ```

   先只保留 `SELECT`（可配合 `--read-only` 选项，仅回放 `SELECT` 并关闭事务和 DDL），跑通后再按批次放开写入语句和事务。

5. 生成报告并按 `target_p90_ms` 排序定位慢语句。回放结束后统计库文件位于 `./work/stats/` 目录，文件名中的 `<时间戳>` 请替换为实际值：

   ```bash
   bash bin/oma replay --report ./work/stats/stats-<时间戳>.db \
     --format html --top 50 --output mysql-ob-report.html
   ```

## 源端差异处理

* TiDB 日志中的 TiFlash Hint 和 `_tidb_rowid` 列可通过 `sqlTransform.removeTiFlashHints`、`sqlTransform.removeTidbRowid` 去除；批量语句合并写法由 `sqlTransform.transformBatchStatements` 处理。

* 需要改写语句形态时使用 `sqlMapping`：在独立映射文件中按 SQL 原文指纹整条替换（`pattern`/`replacement` 正则替换与内联 `mappings`、`sqlTransform.customRules` 当前版本未接入执行链路，配置后不生效），机制见[回放执行](600.replay-execution.md)。

* 源端库名与目标库不一致时使用 `filters.whitelistDatabases`、`filters.blacklistDatabases` 收敛范围，或按会话初始数据库名/Schema 映射目标凭据。

## 结果阅读

* `source_*` 列来自日志记录的源端耗时，`target_*` 列是本次回落实测。缺少源端耗时的输入只有目标端数据。

* 逐条失败语句和报错见 `sql_failure_log`，慢语句见 `slow_sql_log`，阈值由 `stats.slowSqlThresholdMs` 控制。

* 迁移前的静态兼容问题建议先用[兼容性评估概述](../../300.compatibility-assessment/90.compatibility-overview.md)排查，避免回放失败掩盖真正的性能差异。
