# Flowable 服务任务委托实现

Flowable 服务任务可通过 `flowable:class`、`flowable:delegateExpression` 或 `flowable:expression` 实现。推荐将业务逻辑封装在 Spring Bean 中，通过 `flowable:delegateExpression` 引用。所有 BPMN 示例 ID 遵循 [canonical-style.md](canonical-style.md) 的随机 ID 规范。

## 实现方式对比
| 方式 | XML | 说明 |
|------|-----|------|
| JavaDelegate 类 | `flowable:class="com.example.PaymentDelegate"` | 每次实例化新类，适合无状态逻辑 |
| Spring Bean 委托 | `flowable:delegateExpression="${paymentDelegate}"` | 使用 Spring 容器管理的 Bean，推荐 |
| 方法表达式 | `flowable:expression="${paymentService.process(orderId)}"` | 直接调用 Bean 方法，最轻量 |

## JavaDelegate 示例
```java
package com.example.flowable;

import org.flowable.engine.delegate.JavaDelegate;
import org.flowable.engine.delegate.DelegateExecution;
import org.springframework.stereotype.Component;

@Component
public class PaymentDelegate implements JavaDelegate {

    @Override
    public void execute(DelegateExecution execution) {
        String orderId = (String) execution.getVariable("orderId");
        // 业务逻辑
        boolean paid = processPayment(orderId);
        // 写回流程变量
        execution.setVariable("paid", paid);
    }

    private boolean processPayment(String orderId) {
        // 调用支付网关等
        return true;
    }
}
```

对应的 BPMN：

```xml
<serviceTask id="Activity_a1B2c3D4" name="Process payment"
             flowable:delegateExpression="${paymentDelegate}" />
```

## 字段注入
需要向 Delegate 传参时，使用 `<flowable:field>`：

```xml
<serviceTask id="Activity_e5F6g7H8" name="Send notification" flowable:delegateExpression="${notificationDelegate}">
  <extensionElements>
    <flowable:field name="templateName" stringValue="order-confirmation" />
    <flowable:field name="recipient" expression="${customerEmail}" />
  </extensionElements>
</serviceTask>
```

Java 中通过字段注入接收：
```java
public class NotificationDelegate implements JavaDelegate {
    private Expression templateName;
    private Expression recipient;

    @Override
    public void execute(DelegateExecution execution) {
        String tpl = (String) templateName.getValue(execution);
        String to = (String) recipient.getValue(execution);
        // 发送通知
    }
}
```

## 监听器
### 执行监听器

```xml
<serviceTask id="Activity_a1B2c3D4" name="Task">
  <extensionElements>
    <flowable:executionListener event="start" delegateExpression="${startListener}" />
    <flowable:executionListener event="end" class="com.example.EndListener" />
  </extensionElements>
</serviceTask>
```

### 任务监听器

```xml
<userTask id="Activity_e5F6g7H8" name="Review">
  <extensionElements>
    <flowable:taskListener event="create" delegateExpression="${assignmentListener}" />
    <flowable:taskListener event="complete" class="com.example.CompleteListener" />
  </extensionElements>
</userTask>
```

## 最佳实践
- **幂等性**：Delegate 应设计为幂等，因为异步任务可能重试。
- **错误处理**：对可恢复异常抛出 `BpmnError`，由 BPMN 边界错误事件捕获；不可恢复异常直接抛出，触发事务回滚。
- **避免在 BPMN 中写业务规则**：所有复杂判断下沉到 Java 代码。
- **日志与追踪**：记录 `execution.getProcessInstanceId()` 和 `execution.getCurrentActivityId()`，便于排障。
- **变量命名**：避免使用 Flowable 保留变量名，如 `nrOfInstances`、`loopCounter` 等。
