# 算法学习快照字段

算法状态保存在 `project/algorithm-learning/学习快照.json`，读写方式遵守 [RDS-JBryon 运行契约](../../references/rds-jbryon-runtime.md)。数据只是 JSON 内容，不是 RDS 事件 DTO。

为严格兼容 RDS-JBryon 并发合并规则（集合按 `itemId` 字典组织，不支持按数组下标并发合并），`records` 和 `dailyPlans` 均使用对象字典 `{}`：

```json
{
  "schemaVersion": "algorithm-learning-snapshot/1",
  "records": {
    "record-id-stable-key": {
      "recordId": "record-id-stable-key",
      "topic": "双指针",
      "problem": {"title": "三数之和", "source": "Hot100"},
      "evidence": "用户请求讲解三数之和。",
      "outcome": "consulted",
      "tags": ["排序", "双指针", "去重"],
      "studiedAt": "ISO-8601"
    }
  },
  "dailyPlans": {}
}
```

## 写入操作约定

- 初始化快照（`snapshot.create`）：`records: {}`、`dailyPlans: {}`。
- 追加学习记录（`snapshot.patch`）：使用 `{"op": "item_set", "field": "records", "itemId": "<recordId>", "value": {...}}`（删除测试/错误记录时用 `item_remove`）。不同 `recordId` 并发可自动合并；同 `recordId` 同内容为 `applied_noop`；同 `recordId` 不同内容触发 `conflict` 并保留双方。
- 追加每日题单（`snapshot.patch`）：使用 `{"op": "item_set", "field": "dailyPlans", "itemId": "<YYYY-MM-DD>", "value": {...}}`（时区 `Asia/Shanghai`）。

只记录明确观察到的错误、未掌握、完成或用户主动打卡事实；没有掌握度证据时使用中性的 `consulted`。不得臆测弱点、评分或完成状态。每日题单追加保存，不覆盖用户原答案或旧题单。
