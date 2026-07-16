# Flowable BPMN 元素目录

本文件列出 Flowable 引擎支持的 BPMN 2.0 元素及其对应的 XML 写法，重点覆盖与流程创建、修改直接相关的常用元素。所有示例 ID 遵循 [canonical-style.md](canonical-style.md) 的随机 ID 规范。

## 开始事件

| 类型 | XML | 使用场景 |
|------|-----|----------|
| None | `<startEvent id="Activity_xxxxxxxx" />` | 默认手动启动入口 |
| Message | `<startEvent><messageEventDefinition messageRef="Message_xxxxxxxx" /></startEvent>` | 外部消息触发 |
| Timer | `<startEvent><timerEventDefinition><timeCycle>R/PT24H</timeCycle></timerEventDefinition></startEvent>` | 定时或周期启动 |
| Signal | `<startEvent><signalEventDefinition signalRef="Signal_xxxxxxxx" /></startEvent>` | 广播信号触发 |
| Error | `<startEvent><errorEventDefinition errorRef="Error_xxxxxxxx" /></startEvent>` | 事件子流程中捕获错误 |

**消息开始事件示例：**

```xml
<message id="Message_a1B2c3D4" name="order-received" />
<startEvent id="Activity_x9Y8z7W6" name="Order received">
  <messageEventDefinition messageRef="Message_a1B2c3D4" />
</startEvent>
```

**定时开始事件示例：**

```xml
<startEvent id="Activity_m3N4o5P6" name="Daily trigger">
  <timerEventDefinition>
    <timeCycle>R/PT24H</timeCycle>
  </timerEventDefinition>
</startEvent>
```

注意：仅包含 Timer Start Event 的流程无法手动启动；开发测试时建议再添加一个 None Start Event。

## 结束事件

| 类型 | XML |
|------|-----|
| None | `<endEvent id="Activity_xxxxxxxx" />` |
| Error | `<endEvent><errorEventDefinition errorRef="Error_xxxxxxxx" /></endEvent>` |
| Message | `<endEvent><messageEventDefinition messageRef="Message_xxxxxxxx" /></endEvent>` |
| Terminate | `<endEvent><terminateEventDefinition /></endEvent>` |
| Signal | `<endEvent><signalEventDefinition signalRef="Signal_xxxxxxxx" /></endEvent>` |

## 中间事件

**中间捕获事件（等待）：**

```xml
<!-- 消息捕获 -->
<intermediateCatchEvent id="Activity_a1B2c3D4" name="Approval received">
  <messageEventDefinition messageRef="Message_e5F6g7H8" />
</intermediateCatchEvent>

<!-- 定时捕获 -->
<intermediateCatchEvent id="Activity_i1J2k3L4" name="Wait 3 days">
  <timerEventDefinition>
    <timeDuration>PT3D</timeDuration>
  </timerEventDefinition>
</intermediateCatchEvent>
```

**中间抛出事件：**

```xml
<intermediateThrowEvent id="Activity_m5N6o7P8" name="Notify">
  <signalEventDefinition signalRef="Signal_q1R2s3T4" />
</intermediateThrowEvent>
```

## 边界事件

附加在任务或子流程边界，默认中断（`cancelActivity="true"`）。

```xml
<!-- 中断定时边界事件：4 小时后取消任务 -->
<boundaryEvent id="Activity_a1B2c3D4" attachedToRef="Activity_x9Y8z7W6" cancelActivity="true">
  <timerEventDefinition>
    <timeDuration>PT4H</timeDuration>
  </timerEventDefinition>
</boundaryEvent>

<!-- 非中断定时边界事件：发送提醒，任务继续 -->
<boundaryEvent id="Activity_e5F6g7H8" attachedToRef="Activity_x9Y8z7W6" cancelActivity="false">
  <timerEventDefinition>
    <timeDuration>PT1H</timeDuration>
  </timerEventDefinition>
</boundaryEvent>

<!-- 错误边界事件 -->
<boundaryEvent id="Activity_i1J2k3L4" attachedToRef="Activity_m3N4o5P6" cancelActivity="true">
  <errorEventDefinition errorRef="Error_u5V6w7X8" />
</boundaryEvent>
<error id="Error_u5V6w7X8" name="API Failed" errorCode="API_ERROR" />
```

## 任务

任务子元素顺序遵循 XSD。通常顺序为：`<extensionElements>` → `<incoming>` → `<outgoing>`。若顺序错误，解析时可能抛出 `cvc-complex-type` 异常。

### 用户任务

```xml
<userTask id="Activity_x9Y8z7W6" name="Review application"
          flowable:assignee="${initiator}"
          flowable:candidateGroups="reviewers"
          flowable:candidateUsers="user1,user2"
          flowable:formKey="review-form"
          flowable:dueDate="${dueDate}" />
```

- `flowable:assignee`：直接指定办理人。
- `flowable:candidateGroups`：候选组，多个组用逗号分隔。
- `flowable:candidateUsers`：候选用户，多个用户用逗号分隔。
- `flowable:formKey`：关联表单 key；若使用 Flowable Forms，需同步创建对应表单。

### 服务任务

```xml
<!-- JavaDelegate 类 -->
<serviceTask id="Activity_a1B2c3D4" name="Process payment"
             flowable:class="com.example.PaymentDelegate" />

<!-- Spring Bean / JavaDelegate 表达式 -->
<serviceTask id="Activity_e5F6g7H8" name="Send notification"
             flowable:delegateExpression="${notificationDelegate}" />

<!-- 方法表达式，结果写入 resultVariable -->
<serviceTask id="Activity_i1J2k3L4" name="Audit"
             flowable:expression="${auditService.log(orderId)}"
             flowable:resultVariable="auditId" />

<!-- 内置类型：邮件 -->
<serviceTask id="Activity_m5N6o7P8" name="Send mail" flowable:type="mail">
  <extensionElements>
    <flowable:field name="to" expression="${recipient}" />
    <flowable:field name="subject" stringValue="Order confirmed" />
    <flowable:field name="text" expression="${body}" />
  </extensionElements>
</serviceTask>
```

### 脚本任务

```xml
<scriptTask id="Activity_q1R2s3T4" name="Calculate total" scriptFormat="groovy">
  <script>def total = items.sum { it.price }</script>
</scriptTask>
```

Flowable 支持 `groovy`、`javascript` 等脚本语言。脚本结果可通过 `flowable:resultVariable` 指定变量名。

### 手动任务 / 接收任务 / 发送任务

```xml
<manualTask id="Activity_u5V6w7X8" name="Manual step" />
<receiveTask id="Activity_y1Z2a3B4" name="Receive message" messageRef="Message_c5D6e7F8" />
<sendTask id="Activity_g9H0i1J2" name="Send message" messageRef="Message_k3L4m5N6" />
```

## 网关

### 排他网关（XOR）

```xml
<exclusiveGateway id="Activity_x9Y8z7W6" name="Approved?" default="Flow_e5F6g7H8" />
<sequenceFlow id="Flow_a1B2c3D4" name="Yes" sourceRef="Activity_x9Y8z7W6" targetRef="Activity_m3N4o5P6">
  <conditionExpression xsi:type="tFormalExpression">${approved == true}</conditionExpression>
</sequenceFlow>
<sequenceFlow id="Flow_e5F6g7H8" name="No" sourceRef="Activity_x9Y8z7W6" targetRef="Activity_i1J2k3L4" />
```

### 并行网关（AND）

```xml
<parallelGateway id="Activity_a1B2c3D4" />
<parallelGateway id="Activity_e5F6g7H8" />
```

分叉与汇聚必须成对出现，类型一致。

### 包容网关（OR）

结构与并行网关相同，但出流可带条件，一条或多条路径被激活。

### 事件网关

用于在多个捕获事件之间选择首个触发的事件：

```xml
<eventBasedGateway id="Activity_x9Y8z7W6" />
```

## 子流程

### 嵌入子流程

```xml
<subProcess id="Activity_a1B2c3D4" name="Process order">
  <startEvent id="Activity_e5F6g7H8" />
  <!-- 内部元素 -->
  <endEvent id="Activity_i1J2k3L4" />
</subProcess>
```

### 调用活动（Call Activity）

```xml
<callActivity id="Activity_a1B2c3D4" name="Execute payment" calledElement="Flow_x9Y8z7W6">
  <extensionElements>
    <flowable:in source="orderId" target="localOrderId" />
    <flowable:out source="paymentStatus" target="paymentResult" />
  </extensionElements>
</callActivity>
```

`calledElement` 值为被调用流程的 key（process id）。

### 事件子流程

```xml
<subProcess id="Activity_a1B2c3D4" triggeredByEvent="true">
  <startEvent id="Activity_e5F6g7H8">
    <messageEventDefinition messageRef="Message_i1J2k3L4" />
  </startEvent>
  <!-- 处理逻辑 -->
</subProcess>
```

## 多实例

应用于任务或子流程的重复执行：

```xml
<userTask id="Activity_x9Y8z7W6" name="Approve" flowable:candidateGroups="${groupId}">
  <multiInstanceLoopCharacteristics isSequential="false"
                                     flowable:collection="${reviewerGroups}"
                                     flowable:elementVariable="groupId">
    <completionCondition xsi:type="tFormalExpression">${nrOfCompletedInstances >= 1}</completionCondition>
  </multiInstanceLoopCharacteristics>
</userTask>
```

- `isSequential="true"`：串行；`false`：并行。
- `flowable:collection`：集合表达式。
- `flowable:elementVariable`：当前元素变量名。
- 引擎自动维护 `nrOfInstances`、`nrOfActiveInstances`、`nrOfCompletedInstances`、`loopCounter`。

## 序列流

```xml
<sequenceFlow id="Flow_a1B2c3D4" sourceRef="Activity_x9Y8z7W6" targetRef="Activity_m3N4o5P6" />
<sequenceFlow id="Flow_e5F6g7H8" sourceRef="Activity_i1J2k3L4" targetRef="Activity_q1R2s3T4">
  <conditionExpression xsi:type="tFormalExpression">${amount > 1000}</conditionExpression>
</sequenceFlow>
```
