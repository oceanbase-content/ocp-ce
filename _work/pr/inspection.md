## 变更内容

本 PR 为 V4.6.0 遗漏需求补漏（巡检组），涉及以下 Dima 需求：

- 【交付需求/巡检服务】新增巡检项 & 支持 markdown 版本巡检报告（测试中）：https://project.alipay.com/workItem?workItemId=2024091100104440154
- 云上共享存储巡检和一些常用巡检落地到私有云（测试中）：https://project.alipay.com/workItem?workItemId=2026101500119801734

文件改动（均为修改已有文件，无新增/改名/删除）：

- 修改 `zh-CN/1050.operation-and-maintenance-functions/300.use-the-inspection-feature/150.configure-inspection-items.md`：补充 OCP 持续扩充内置巡检项的说明，包括面向共享存储/AI 集群的巡检项与从云上落地到私有云的常用巡检项。
- 修改 `zh-CN/1050.operation-and-maintenance-functions/300.use-the-inspection-feature/600.manage-inspection-report/200.download-inspection-report.md`：下载报告格式由 html 扩展为 html 或 markdown。

## 写作依据

- 两个 Dima 需求正文；巡检项清单与 markdown 报告入口形态未在需求中给出完整信息。

## 需要评审重点校对

1. **待补充信息**：
   - 新增巡检项的具体名称/适用版本清单需参照巡检服务设计文档补充（`TODO(docpr-2024091100104440154,2026101500119801734)`）。
   - markdown 报告的选择方式（默认格式/切换入口）需控制台核对（`TODO(docpr-2024091100104440154)`）。
2. **基线说明**：本 PR 基于 `V4.6.0` 分支。V4.6.0 为发布裁剪分支，不含此前合入 `V4.6.0-pre` 的 11 个文档 PR，两线内容合并时请注意。

### 多语言同步

- 仅修改已有文件，英文交给 ob-translator 流水线自动增量翻译，本 PR 不同步；OCP 无 ja-JP。

## 待控制台核对清单

| 页面路径（推断） | 涉及需求 | 核对要点 |
|---|---|---|
| 巡检 > 巡检项 | 2024091100104440154 / 2026101500119801734 | 新增巡检项名称与分类 |
| 巡检 > 巡检历史 > 更多 > 下载报告 | 2024091100104440154 | markdown 格式的选择方式（默认/切换入口） |
