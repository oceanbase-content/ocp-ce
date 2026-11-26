## 变更内容

本 PR 为 V4.6.0 遗漏需求补漏（Binlog 开通限制 / 装机检查 OS 支持组），涉及以下 Dima 需求：

- 租户放开 binlog 开通限制（测试完成）：https://project.alipay.com/workItem?workItemId=2026092100119278781
- [OCP 4.6.0] 对 Alibaba Cloud Linux 3 Pro 版本的主机进行装机检查时会报错：alibaba:3, require >= 4（测试完成，父需求为阿里云操作系统装机检查系列）：https://project.alipay.com/workItem?workItemId=2026102300120010266

文件改动（均为修改已有文件，无新增/改名/删除）：

- 修改 `zh-CN/700.tenant-functions/600.manage-a-tenant/700.manage-binlog-service-of-a-tenant.md`：在前提条件中补充"自 OCP V4.6.0 起放宽部分租户的 Binlog 开通版本限制"的说明。
- 修改 `zh-CN/850.host-features/100.manage-a-host/700.host-standardized-inspection-scope.md`：操作系统版本要求表中 Alibaba Cloud Linux 行补充 V4.6.0 起支持 Alibaba Cloud Linux 3 Pro 装机检查、不再报 `alibaba:3, require >= 4` 的说明。

## 写作依据

- 两个 Dima 需求正文与报错信息描述；未获取到独立技术方案。

## 需要评审重点校对

1. **界面/版本信息未经确认**：
   - 放宽后的确切支持版本下限未写入正文，保留 `TODO(docpr-2026092100119278781)` 待研发确认，不得臆断版本号。
   - Alibaba Cloud Linux 3 / 3 Pro 的具体支持版本范围保留 `TODO(docpr-2026102300120010266)` 待装机检查实现确认。
2. **基线说明**：本 PR 基于 `V4.6.0` 分支。V4.6.0 为发布裁剪分支，不含此前合入 `V4.6.0-pre` 的 11 个文档 PR，两线内容合并时请注意。

### 多语言同步

- 仅修改已有文件，英文交给 ob-translator 流水线自动增量翻译，本 PR 不同步；OCP 无 ja-JP。

## 待控制台核对清单

| 页面路径（推断） | 涉及需求 | 核对要点 |
|---|---|---|
| 租户 > Binlog 服务开通 | 2026092100119278781 | 放宽后实际允许开通的租户版本范围与提示 |
| 主机 > 装机检查（OS 版本检查项） | 2026102300120010266 | Alibaba Cloud Linux 3 Pro 检查结果与文案 |
