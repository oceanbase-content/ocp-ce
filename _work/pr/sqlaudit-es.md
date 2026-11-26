## 变更内容

本 PR 为 V4.6.0 遗漏需求补漏（SQL Audit / ES 对接组），涉及以下 Dima 需求：

- 【vivo互联网/百丽/网易游戏】SQL Audit 对接 SLS/ES 数据量太大，希望过滤内部 sql（测试完成）：https://project.alipay.com/workItem?workItemId=2025122600113042427
- ES 索引支持日期（测试完成）：https://project.alipay.com/workItem?workItemId=2026090800118897804
- 【百丽】社区版 ocp 440 SQL AUDIT 对接 ES，索引名使用通配符不符合格式（已发布）：https://project.alipay.com/workItem?workItemId=2026011600113498936
- 【vivo互联网】社区版 ocp 442 SQL AUDIT 对接 ES，多实例地址不支持（测试完成）：https://project.alipay.com/workItem?workItemId=2026072200117638300

文件改动（均为修改已有文件，无新增/改名/删除）：

- 修改 `zh-CN/600.cluster-functions/1250.manage-sql-audit.md`
  - 配置外部存储接收对象步骤按 SLS（日志库）/ ElasticSearch（索引名）拆分；索引名支持日期变量按时间滚动创建与通配符，需符合 ES 索引命名规范。
  - 新增可选步骤：开启「过滤内部 SQL」，使 SQL Audit 不采集业务租户产生的内部 SQL，降低对接 SLS/ES 的数据量。
  - 后续步骤顺延重编号（保存/确定）。

## 写作依据

- 上述 4 个 Dima 需求正文；ES 索引命名限制取自需求 2026011600113498936 / 2026090800118897804 描述。
- 多实例地址支持（2026072200117638300）：外部集成《SQL Audit 对接 ElasticSearch》（`1600.system-management-features/450.manage-external-integration/300.manage-sql-audit/300.manage-es.md`）的「访问地址」描述已覆盖多节点逗号分隔写法，未额外改动。

## 需要评审重点校对

1. **界面文案未经控制台验证**：
   - 「索引名」字段名称、日期变量与通配符的具体格式依据需求推导（`TODO(docpr-2026090800118897804,2026011600113498936)`）。
   - 「过滤内部 SQL」开关的界面名称与默认值需控制台核对（`TODO(docpr-2025122600113042427)`）。
2. **基线说明**：本 PR 基于 `V4.6.0` 分支。V4.6.0 为发布裁剪分支，不含此前合入 `V4.6.0-pre` 的 11 个文档 PR，两线内容合并时请注意。

### 多语言同步

- 仅修改已有文件，英文交给 ob-translator 流水线自动增量翻译，本 PR 不同步；OCP 无 ja-JP。

## 待控制台核对清单

| 页面路径（推断） | 涉及需求 | 核对要点 |
|---|---|---|
| 集群 > 集群 > SQL Audit（外部存储配置） | 2026090800118897804 / 2026011600113498936 | ES 索引名字段名、日期/通配符格式校验提示 |
| 同上 | 2025122600113042427 | 「过滤内部 SQL」开关名称、默认值与生效范围 |
