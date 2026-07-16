# Flowable 表单设计

Flowable 用户任务和开始事件通过 `flowable:formKey` 关联表单。表单模型通常以 JSON 形式定义，与 BPMN XML 一起作为应用资源发布。所有示例 ID 遵循 [canonical-style.md](canonical-style.md) 的随机 ID 规范。

## 表单与 BPMN 的关联

```xml
<startEvent id="Activity_x9Y8z7W6" flowable:formKey="start-form" />

<userTask id="Activity_m3N4o5P6" name="Review request" flowable:formKey="review-form" />
```

`formKey` 的值必须与表单模型的 `key` 一致。

## 表单 JSON 结构
一个典型的 Flowable 表单模型：

```json
{
  "key": "review-form",
  "name": "Review Request Form",
  "version": 1,
  "fields": [
    {
      "id": "approved",
      "name": "Approved",
      "type": "boolean",
      "required": true
    },
    {
      "id": "comment",
      "name": "Comment",
      "type": "multi-line-text",
      "required": false,
      "placeholder": "Enter review comments..."
    },
    {
      "id": "priority",
      "name": "Priority",
      "type": "dropdown",
      "required": true,
      "options": [
        { "id": "low", "name": "Low" },
        { "id": "medium", "name": "Medium" },
        { "id": "high", "name": "High" }
      ]
    }
  ]
}
```

## 常用字段类型
| 类型 | 说明 |
|------|------|
| text | 单行文本 |
| multi-line-text | 多行文本 |
| integer | 整数 |
| decimal | 小数 |
| date | 日期 |
| boolean | 是/否 |
| dropdown | 下拉选择 |
| radio-buttons | 单选按钮 |
| people | 选择用户 |
| group-of-people | 选择用户组 |
| upload | 附件上传 |
| expression | 只读表达式结果 |

## 字段属性
通用属性包括：
- `id`：字段标识，提交后作为流程变量名。
- `name`：显示名称。
- `type`：字段类型。
- `required`：是否必填。
- `placeholder`：占位提示。
- `value`：默认值，可使用表达式 `${...}`。
- `readable` / `writable`：控制读写权限。

## 外部表单
如果项目使用自定义前端表单，`flowable:formKey` 也可以只是外部表单的标识字符串，例如：

```xml
<userTask id="Activity_x9Y8z7W6" name="Review" flowable:formKey="external:/forms/review.html" />
```

此时表单 JSON 的生成工作由前端团队负责。

## 注意事项
- 字段 `id` 不要与流程变量命名冲突的关键字重复。
- 必填字段在 Flowable Form 引擎提交时会自动校验；外部表单需自行校验。
- 表单模型变更后，需与 BPMN XML 一起重新发布才能生效。
