## 变更内容

本 PR 为 V4.6.0 遗漏需求补漏（备份恢复组），涉及以下 Dima 需求：

- 【重庆农村商业银行】全局恢复和备租户创建缺少 S3 style 方式指定（测试中）：https://project.alipay.com/workItem?workItemId=2026072800117801534
- 【国投证券】【HG】OCP支持 BACKUP DATABASE PLUS ARCHIVELOG（测试中，父需求；子项"支持使用含归档日志的备份集恢复库表"同为测试中）：https://project.alipay.com/workItem?workItemId=2026052200116259315
- 【备份恢复】自定义备份恢复，支持数据&日志分离备份（测试中）：https://project.alipay.com/workItem?workItemId=2026090200118758843

文件改动（均为修改已有文件，无新增/改名/删除）：

- 修改 `zh-CN/1100.backup-and-restoration-functions/700.initiate-a-recovery-task.md`
  - S3 存储配置表新增「寻址方式」行（virtual / path）。
  - 库表恢复说明补充：支持以含归档日志的备份集（BACKUP DATABASE PLUS ARCHIVELOG 产物）为来源，恢复到备份集记录的最新可恢复位点，无需另配持续日志备份。
- 修改 `zh-CN/700.tenant-functions/600.manage-a-tenant/150.create-a-standby-tenant.md`：备租户创建补充 S3 寻址方式与基于 PLUS ARCHIVELOG 备份集的说明。
- 修改 `zh-CN/1100.backup-and-restoration-functions/400.backup-now/200.back-up-tenant-now.md`：补充 OB V4.0+ 下数据备份与日志备份可分别指定独立存储路径（数据 & 日志分离备份）的说明。

## 写作依据

- 各 Dima 需求正文；S3 寻址方式取值（virtual / path）与 AI 集群对象存储口径一致。
- 含归档日志备份集恢复的行为描述取自需求 2026111100120530873 描述（恢复到最新可恢复位点）。

## 需要评审重点校对

1. **界面文案未经控制台验证**：
   - 恢复任务与备租户创建中「寻址方式」字段名称及取值展示（`TODO(docpr-2026072800117801534)`）。
   - 创建备租户对 PLUS ARCHIVELOG 备份集的支持形式（选项位置/文案）需向研发确认（`TODO(docpr-2026052200116259315)`）。
2. **基线说明**：本 PR 基于 `V4.6.0` 分支。V4.6.0 为发布裁剪分支，不含此前合入 `V4.6.0-pre` 的 11 个文档 PR，两线内容合并时请注意。

### 多语言同步

- 仅修改已有文件，英文交给 ob-translator 流水线自动增量翻译，本 PR 不同步；OCP 无 ja-JP。

## 待控制台核对清单

| 页面路径（推断） | 涉及需求 | 核对要点 |
|---|---|---|
| 备份恢复 > 发起恢复任务 | 2026072800117801534 | S3 存储配置中"寻址方式"字段名与选项 |
| 租户 > 创建备租户 | 2026072800117801534 / 2026052200116259315 | 寻址方式字段、基于归档/备份集创建选项文案 |
| 备份恢复 > 立即备份 > 租户备份 | 2026090200118758843 | 数据/日志分别指定存储路径的入口形态 |
