## 变更内容

本 PR 为 V4.6.0 遗漏需求补漏（AI 集群 / LogService 组），涉及以下 Dima 需求：

- OB AI 对象存储配置支持设置 addressing_model 和 checksum_type（测试中）：https://project.alipay.com/workItem?workItemId=2026102000119930759
- 【AI集群】适配新版参数模板，支持 ai、history_oltp、olap、kv 四类场景（测试中）：https://project.alipay.com/workItem?workItemId=2026100900119634415
- [OCP] OB AI 集群创建适配共享存储默认参数模板（测试中）：https://project.alipay.com/workItem?workItemId=2026100900119637431
- 【AI 集群】支持升级 ob ai 集群和 logservice 集群（测试中，父需求）：https://project.alipay.com/workItem?workItemId=2026090900118925423
- 【易用性】建议仅支持删除已停止、不可用、已废弃、已迁出的 Logservice 集群（测试中）：https://project.alipay.com/workItem?workItemId=2026101600119831807

文件改动（均为修改已有文件，无新增/改名/删除）：

- 修改 `zh-CN/600.cluster-functions/200.create-a-cluster/300.create-an-ai-cluster.md`
  - 「数据存储」小节：对象存储为 `s3://` 协议时补充 `addressing_model`（寻址方式）与 `checksum_type`（校验方式）两个配置项说明，并入原有说明块。
  - 「配置集群参数」小节：补充 AI 集群按业务场景划分的参数模板说明（`ai` / `history_oltp` / `olap` / `kv` 四类场景）。
- 修改 `zh-CN/600.cluster-functions/700.upgrade-cluster-version.md`：补充 AI 集群与 Logservice 集群的版本升级支持说明。
- 修改 `zh-CN/855.logservice-instance-functions/300.manage-a-logservice-cluster/100.logservice-cluster-list.md`：补充 Logservice 集群删除限制（仅已停止/不可用/已废弃等状态可删除）。

## 写作依据

- 各 Dima 需求正文及其描述的字段与状态枚举；未获取到独立技术方案文档。
- 与备份恢复的 S3 寻址方式说明保持口径一致（virtual / path）。

## 需要评审重点校对

1. **界面文案未经控制台验证**：
   - `addressing_model` / `checksum_type` 两项的界面中文名按内核参数名推导（`TODO(docpr-2026102000119930759)`）。
   - 四类 Scenario 的场景描述文案取自需求正文且部分被截断，需以前端 i18n / 控制台为准（`TODO(docpr-2026100900119634415)`）。
   - Logservice 可删除状态集合中"已迁出"在 Logservice 状态枚举里不存在，实际集合需控制台核对（`TODO(docpr-2026101600119831807)`）。
   - AI / Logservice 升级的版本兼容矩阵与社区版升级路径依据需求描述推导（`TODO(docpr-2026090900118925423)`）。
2. **有意未改动的文档**：
   - 2026112400120930527 【社区版】适配 OB AI 和 LogService 集群升级 —— 开发完成，未过交付闸门；社区版升级路径仅以 TODO 标注，不展开正文。
3. **基线说明**：本 PR 基于 `V4.6.0` 分支。V4.6.0 为发布裁剪分支，不含此前合入 `V4.6.0-pre` 的 11 个文档 PR，两线内容合并时请注意。

### 多语言同步

- 仅修改已有文件，未增删改名目录/文件，英文交给 ob-translator 流水线自动增量翻译，本 PR 不同步；OCP 无 ja-JP。

## 待控制台核对清单

| 页面路径（推断） | 涉及需求 | 核对要点 |
|---|---|---|
| 集群 > 创建集群 > AI 集群 > 数据存储 | 2026102000119930759 | "寻址方式（addressing_model）""校验方式（checksum_type）"字段名与取值展示 |
| 集群 > 创建集群 > AI 集群 > 配置集群参数 | 2026100900119634415 | 参数模板 Scenario 选项名称与场景描述文案 |
| 升级集群版本 | 2026090900118925423 | AI / Logservice 集群升级入口与提示文案 |
| Logservice 实例 > 集群列表 | 2026101600119831807 | 删除按钮在不同状态下的可用性提示文案 |
