# Flowable 扩展属性与变量管理

Flowable 在标准 BPMN 2.0 基础上提供 `flowable:` 命名空间扩展，用于声明执行语义、人员分配、任务实现、定时器等。所有示例 ID 遵循 [canonical-style.md](canonical-style.md) 的随机 ID 规范。

## 命名空间

```xml
xmlns:flowable="http://flowable.org/bpmn"
```

Flowable 同时兼容旧 `activiti:` 命名空间，但新项目应统一使用 `flowable:`。

## 变量作用域

- **流程实例作用域**：根变量，所有元素可见。
- **执行作用域**：子流程、多实例、调用活动会创建子执行；子执行可访问父作用域变量，同名变量会覆盖（shadow）。
- **任务局部变量**：用户任务、服务任务通常不创建单独作用域；多实例会为每个实例创建子执行。

## 服务任务实现方式

| 属性 | 说明 | 示例 |
|------|------|------|
| `flowable:class` | 实现 `JavaDelegate` 的完整类名 | `com.example.MyDelegate` |
| `flowable:delegateExpression` | 解析为 JavaDelegate 的表达式 | `${myDelegateBean}` |
| `flowable:expression` | 方法表达式或值表达式 | `${myBean.compute(x)}` |
| `flowable:type` | 内置类型 | `mail`、`http`、`shell`、`camel` 等 |
| `flowable:resultVariable` | 将表达式结果存入变量 | `result` |
| `flowable:async` | 是否异步执行 | `true` / `false` |
| `flowable:exclusive` | 异步任务是否独占执行 | `true` / `false` |

### 字段注入

用于向 JavaDelegate 或内置类型传递参数：

```xml
<serviceTask id="Activity_a1B2c3D4" name="Send mail" flowable:type="mail">
  <extensionElements>
    <flowable:field name="to" expression="${recipient}" />
    <flowable:field name="subject" stringValue="Order confirmed" />
    <flowable:field name="text" expression="${body}" />
  </extensionElements>
</serviceTask>
```

## 用户任务人员分配

```xml
<userTask id="Activity_x9Y8z7W6" name="Review"
          flowable:assignee="${initiator}"
          flowable:candidateGroups="finance,hr"
          flowable:candidateUsers="alice,bob" />
```

- `assignee`：唯一办理人。
- `candidateGroups`：候选组，逗号分隔。
- `candidateUsers`：候选用户，逗号分隔。

## 表单关联

```xml
<userTask id="Activity_x9Y8z7W6" name="Review" flowable:formKey="review-form" />
<startEvent id="Activity_m3N4o5P6" flowable:formKey="start-form" />
```

`formKey` 通常对应 Flowable Form 的 key 或外部表单标识。

## 定时器

```xml
<timerEventDefinition>
  <timeDuration>PT4H</timeDuration>
</timerEventDefinition>
```

- `timeDate`：固定时间，如 `2025-07-13T09:00:00`。
- `timeDuration`：持续时长，ISO 8601，如 `PT30M`、`P1D`。
- `timeCycle`：周期，如 `R/PT24H`。
- 支持表达式：`<timeDuration>${timeout}</timeDuration>`。
- 可指定业务日历：`flowable:businessCalendarName="custom"`。

## 消息

```xml
<message id="Message_a1B2c3D4" name="approval-decision" />
```

- 开始事件通过 `messageRef` 引用消息定义。
- 中间捕获事件等待 `runtimeService.messageEventReceived(name, executionId, vars)`。
- Flowable 消息按名称匹配，不强制使用 correlationKey 属性；如需按流程实例关联，可在消息接收逻辑中通过 executionId 控制。

## 调用活动变量映射

```xml
<callActivity id="Activity_a1B2c3D4" calledElement="Flow_x9Y8z7W6">
  <extensionElements>
    <flowable:in source="parentVar" target="childVar" />
    <flowable:out source="childResult" target="parentResult" />
  </extensionElements>
</callActivity>
```

- `flowable:in`：进入子流程前将父变量映射到子变量。
- `flowable:out`：子流程结束时将子变量映射回父变量。

## 多实例扩展

```xml
<multiInstanceLoopCharacteristics isSequential="false"
                                   flowable:collection="${items}"
                                   flowable:elementVariable="item"
                                   flowable:elementIndexVariable="itemIndex">
  <completionCondition xsi:type="tFormalExpression">${nrOfCompletedInstances >= 3}</completionCondition>
</multiInstanceLoopCharacteristics>
```

- `flowable:collection`：集合变量或表达式。
- `flowable:elementVariable`：当前元素变量。
- `flowable:elementIndexVariable`：当前索引变量（默认 `loopCounter`）。
- `completionCondition`：提前结束条件。

## 错误与升级

```xml
<error id="Error_a1B2c3D4" name="API Failed" errorCode="API_ERROR" />
<escalation id="Escalation_e5F6g7H8" name="Level 2" escalationCode="LEVEL2" />
```

- 错误边界事件捕获 `errorCode` 匹配的错误。
- 升级边界事件用于非中断性升级场景。

## 执行监听器与任务监听器

```xml
<serviceTask id="Activity_a1B2c3D4" name="Task">
  <extensionElements>
    <flowable:executionListener event="start" delegateExpression="${startListener}" />
    <flowable:executionListener event="end" class="com.example.EndListener" />
  </extensionElements>
</serviceTask>

<userTask id="Activity_e5F6g7H8" name="Task">
  <extensionElements>
    <flowable:taskListener event="create" delegateExpression="${assignmentListener}" />
    <flowable:taskListener event="complete" class="com.example.CompleteListener" />
  </extensionElements>
</userTask>
```
