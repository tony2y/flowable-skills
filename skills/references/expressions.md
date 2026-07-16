# Flowable 表达式编写

Flowable 在 BPMN 中使用 JUEL（Java Unified Expression Language）以及与 Spring 集成时的 Spring EL。统一使用 `${...}` 形式。

## 使用位置

| 位置 | 示例 |
|------|------|
| 排他网关条件 | `<conditionExpression xsi:type="tFormalExpression">${amount > 1000}</conditionExpression>` |
| 用户任务办理人 | `flowable:assignee="${initiator}"` |
| 用户任务候选组 | `flowable:candidateGroups="${approverGroups}"` |
| 服务任务方法表达式 | `flowable:expression="${pricingService.calculate(order)}"` |
| 服务任务委托表达式 | `flowable:delegateExpression="${paymentDelegate}"` |
| 服务任务结果变量 | `flowable:resultVariable="result"` |
| 定时器 | `<timeDuration>${timeout}</timeDuration>` |
| 多实例集合 | `flowable:collection="${itemList}"` |
| 调用活动映射 | `<flowable:in source="orderId" target="localOrderId" />` |

## 语法规则

- 统一使用 `${...}`。Spring EL 也支持 `#{...}`，但为避免与 JUEL 混淆，建议统一使用 `${...}`。
- 变量名区分大小写。
- 访问对象属性：`${order.customer.name}`。
- 访问集合：`${items[0]}`、`${map['key']}`。
- 算术、比较、逻辑运算符与 Java 一致：`+ - * / % == != > < >= <= && || !`。
- 三元表达式：`${amount > 1000 ? 'high' : 'low'}`。
- 字符串拼接：`${'ID:' + orderId}`。
- 空值判断：`${orderId != null}`。

## 常见错误

| 错误 | 正确 |
|------|------|
| `=amount > 1000`（FEEL 写法） | `${amount > 1000}` |
| `${approved = true}`（赋值号） | `${approved == true}` 或 `${approved}` |
| `${"pending"}`（字符串未转义） | 属性值中双引号需转义为 `&quot;`，或改用单引号 `${'pending'}` |

## 复杂表达式处理

如果表达式超过简单取值/计算，应将其下沉到 Spring Bean 或 JavaDelegate：

```xml
<serviceTask id="Activity_a1B2c3D4" name="Calculate discount"
             flowable:expression="${discountService.compute(order, customer)}"
             flowable:resultVariable="discount" />
```

这样 BPMN XML 只保留声明式调用，复杂逻辑由 Java 代码维护。

## 快速验证

在单元测试中可直接调用 Flowable 的表达式解析：

```java
Expression expression = expressionManager.createExpression("${amount > 1000}");
Object value = expression.getValue(execution);
```

或在本地流程引擎中运行一个简单流程实例，观察条件是否按预期流转。
