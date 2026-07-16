---
name: flowable-bpmn
description: |
  用于为 Flowable 引擎创建、编辑和校验 BPMN 2.0 流程图。
  适用场景：新建 BPMN 流程、修改已有流程图、添加任务/网关/事件/子流程、配置 Flowable 扩展属性（服务任务实现、人员分配、多实例、定时器、消息关联等）、校验 BPMN XML。
---
# Flowable BPMN 建模
为 Flowable 引擎创建、编辑可执行的 BPMN 2.0 流程。生成符合 Flowable 扩展规范的 XML，并包含图形坐标。

## 前置条件
- Flowable 引擎环境：Flowable Spring Boot Starter、Flowable Work 或 Flowable Design 之一。
- 项目使用 JUEL / Spring EL 表达式时，流程条件、服务任务表达式均使用 `${...}`。

## 交叉引用
- [expressions](references/expressions.md)：网关条件、服务任务表达式、脚本任务等复杂表达式编写与验证。
- [forms](references/forms.md)：用户任务关联的表单模型（`flowable:formKey` 引用的表单）。
- [service-delegates](references/service-delegates.md)：JavaDelegate / Spring Bean 服务任务实现。

## 指令

### XML 结构
手写 BPMN 时采用可复现的规范化风格，使 Flowable Modeler 保存或引擎导入时差异最小。具体规则见 [references/canonical-style.md](references/canonical-style.md)。

关键约定：
- 标准 BPMN 元素使用默认命名空间 `http://www.omg.org/spec/BPMN/20100524/MODEL`。
- Flowable 扩展使用 `xmlns:flowable="http://flowable.org/bpmn"`。
- 图形信息使用 `bpmndi:`、`omgdc:`、`omgdi:` 命名空间。
- 每个 `<process>` 必须设置 `id`（对应流程定义 key）和 `isExecutable="true"`。
- `<bpmndi:BPMNDiagram>` 必须存在；每个流程元素对应 `<bpmndi:BPMNShape>`，每条序列流对应 `<bpmndi:BPMNEdge>`。

完整骨架：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xmlns:flowable="http://flowable.org/bpmn"
             xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI"
             xmlns:omgdc="http://www.omg.org/spec/DD/20100524/DC"
             xmlns:omgdi="http://www.omg.org/spec/DD/20100524/DI"
             targetNamespace="http://flowable.org/processdef">
  <process id="Flow_a1B2c3D4" name="My Process" isExecutable="true">
        <!-- 任务节点等信息   -->
  </process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Flow_a1B2c3D4">
      <bpmndi:BPMNShape id="Activity_x9Y8z7W6_di" bpmnElement="Activity_x9Y8z7W6">
        <omgdc:Bounds x="152" y="102" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_m3N4o5P6_di" bpmnElement="Activity_m3N4o5P6">
        <omgdc:Bounds x="240" y="80" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_u5V6w7X8_di" bpmnElement="Activity_u5V6w7X8">
        <omgdc:Bounds x="390" y="102" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_e5F6g7H8_di" bpmnElement="Flow_e5F6g7H8">
        <omgdi:waypoint x="188" y="120" />
        <omgdi:waypoint x="240" y="120" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_q1R2s3T4_di" bpmnElement="Flow_q1R2s3T4">
        <omgdi:waypoint x="340" y="120" />
        <omgdi:waypoint x="390" y="120" />
      </bpmndi:BPMNEdge>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</definitions>
```

### 特殊字符编码
XML 属性值中的特殊字符必须转义：
- `<` → `&lt;`，`>` → `&gt;`，`&` → `&amp;`，`"` → `&quot;`，`'` → `&apos;`

### 核心建模规则
**开始/结束事件：**
- 每条路径必须从一个无入序列流的 Start Event 开始，到一个无出序列流的 End Event 结束。
- 常用：None Start Event；Message Start Event 用于外部触发；Timer Start Event 用于定时启动。

**任务：**
- **用户任务（User Task）**：人工处理节点。使用 Flowable 人员分配扩展：
  ```xml
  <userTask id="Activity_m3N4o5P6" name="Review application"
            flowable:assignee="${initiator}"
            flowable:candidateGroups="reviewers"
            flowable:formKey="review-form" />
  ```
  `flowable:formKey` 引用表单模型时，需同步创建对应表单（见 [forms.md](references/forms.md)）。
- **服务任务（Service Task）**：自动化任务。常见实现方式：
  ```xml
  <!-- JavaDelegate 类 -->
  <serviceTask id="Activity_a1B2c3D4" name="Process payment" flowable:class="com.example.PaymentDelegate" />
  <!-- Spring Bean 表达式 -->
  <serviceTask id="Activity_e5F6g7H8" name="Send notification" flowable:delegateExpression="${notificationDelegate}" />
  <!-- 方法表达式 -->
  <serviceTask id="Activity_i1J2k3L4" name="Log request" flowable:expression="${auditService.log(orderId)}" flowable:resultVariable="logId" />
  ```
  也可使用内置类型：`flowable:type="mail"`、`flowable:type="http"`、`flowable:type="shell"` 等，配合 `<flowable:field>` 配置属性。
- **脚本任务（Script Task）**：
  ```xml
  <scriptTask id="Activity_m5N6o7P8" name="Calculate total" scriptFormat="groovy">
    <script>sum = items.sum { it.price }</script>
  </scriptTask>
  ```
  脚本结果通过 `flowable:resultVariable` 或脚本内赋值写入流程变量。
- 任务命名采用 **动词 + 对象**，如 "Review invoice"。

**网关：**
- **排他网关（Exclusive）**：只能走一条路径；使用 `default` 属性指定默认流，并为条件流标注名称。
- **并行网关（Parallel）**：所有路径并行执行；分叉与汇聚网关类型必须一致。
- **包容网关（Inclusive）**：可激活一条或多条路径；同样需要匹配的汇聚网关。

**序列流：**
- 排他网关出流使用条件表达式，格式如下：
  ```xml
  <sequenceFlow id="Flow_e5F6g7H8" sourceRef="Activity_x9Y8z7W6" targetRef="Activity_m3N4o5P6">
    <conditionExpression xsi:type="tFormalExpression">${approved == true}</conditionExpression>
  </sequenceFlow>
  ```

**表达式：**
- 流程条件、定时器、人员分配、服务任务统一使用 JUEL / Spring EL：`${approved}`、`${amount > 1000}`、`${reviewers}`。
- 定时器静态值使用 ISO 8601，例如 `PT7D`；动态值可使用表达式 `${timeout}`。

**ID 规范：**
- 所有 ID 必须全局唯一，使用 **8 位随机数字+字母**（例如 `a1B2c3D4`）。
- 前缀规则：
  - 流程：`Flow_xxxxxxxx`
  - 节点/活动：`Activity_xxxxxxxx`
  - 连线：`Flow_xxxxxxxx`
  - 图形 Shape：`Activity_xxxxxxxx_di`
  - 图形 Edge：`Flow_xxxxxxxx_di`
- `name` 属性保留人类可读的业务名称，不参与 ID。
- 详细规范见 [canonical-style.md](references/canonical-style.md)。

### 变量与数据传递
- 服务任务结果通过 `flowable:resultVariable` 写入变量；未指定时结果不保留。
- 调用活动（Call Activity）通过 `<flowable:in>` / `<flowable:out>` 控制变量传递：
  ```xml
  <callActivity id="Activity_a1B2c3D4" name="Execute payment" calledElement="Flow_x9Y8z7W6">
    <extensionElements>
      <flowable:in source="orderId" target="localOrderId" />
      <flowable:out source="paymentResult" target="paymentStatus" />
    </extensionElements>
  </callActivity>
  ```
- 多实例中通过 `flowable:elementVariable` 将集合元素注入每个实例的执行作用域。

### 处理已有 BPMN 文件
BPMN 文件可能很大，遵循以下规则：
1. 先用 Grep 定位元素，避免无差别读取整个文件。
2. 用 Edit 做精确修改。
3. 必要时用 Read 的 offset/limit 读取局部。

###  hygiene
- 遵循 canonical 风格（见 [references/canonical-style.md](references/canonical-style.md)）。
- 空元素自闭合：`<flowable:field />`。
- 保持 ID 全局唯一，使用随机 8 位数字+字母（见 [canonical-style.md](references/canonical-style.md)）。
- 包含完整的 BPMN DI 图形信息（见 [layout-rules.md](references/layout-rules.md)）。
- 每个元素正确设置 `<incoming>` / `<outgoing>`（如工具已生成则保留）。

### 校验闭环
BPMN 编辑在**结构上完成**前必须通过校验：
1. **Flowable Modeler / Design**：直接点击 Validate 按钮；这是最推荐的方式。
2. **无 Modeler 时**：使用 Flowable 引擎解析测试，快速发现 XML/语义错误：
   ```java
   BpmnXMLConverter converter = new BpmnXMLConverter();
   BpmnModel model = converter.convertToBpmnModel(
       new InputStreamSource(new FileInputStream("process.bpmn")), true, false);
   ```
   若抛出 `XMLException` 或 `BpmnXMLException`，根据提示修正。
3. 常见结构错误包括：
   - 元素子标签顺序错误（如 `<extensionElements>` 位置不对）。
   - 缺少 `flowable:` 扩展命名空间。
   - 条件表达式语法错误（如使用 `=` 前缀）。

修正所有错误并重新校验通过后，再声明 BPMN 任务完成。

## 参考资料与分级加载策略

references 目录下存放 BPMN 建模所需的规范、速查表与官方构造详解。为避免一次性全量读取导致 token 浪费，采用**按需、分级、条件加载**策略。

### 参考资料分类与加载时机

| 文件 | 类别 | 何时加载 | 主要用途 |
|---|---|---|---|
| [element-catalog.md](references/element-catalog.md) | 速查 | 建模任何元素前 | 确认元素名称、可配置属性与 Flowable 扩展速查 |
| [canonical-style.md](references/canonical-style.md) | 规范 | 生成或修改 XML 前 | 统一命名空间、属性顺序、ID 规则、空元素写法 |
| [layout-rules.md](references/layout-rules.md) | 规范 | 生成或调整 DI 图形时 | 元素尺寸、坐标、边路由、标签位置 |
| [flowable-extensions.md](references/flowable-extensions.md) | 详解 | 需要配置 Flowable 特有扩展时 | 服务任务、人员分配、多实例、定时器、消息、调用活动等 |
| [flowable-constructs-*.md](references/) | 官方构造详解 | 需要深入理解某类 BPMN 构造时 | 按主题拆分，仅加载对应主题文件 |
| [expressions.md](references/expressions.md) | 配套技能 | 编写复杂表达式时 | 网关条件、服务任务表达式、脚本任务 |
| [forms.md](references/forms.md) | 配套技能 | 设计用户任务表单时 | `flowable:formKey` 引用的表单模型 |
| [service-delegates.md](references/service-delegates.md) | 配套技能 | 实现 JavaDelegate/Spring Bean 时 | 服务任务实现类与 Spring Bean 规范 |

- `flowable-constructs-overview.md` — 章节总览
- `flowable-constructs-custom-extensions.md` — Flowable 自定义扩展原则
- `flowable-constructs-events.md` — 事件定义与各类事件（开始、中间、边界、结束）
- `flowable-constructs-sequence-flow.md` — 序列流与条件表达式
- `flowable-constructs-gateways.md` — 排他/并行/包容等网关
- `flowable-constructs-tasks.md` — 用户任务、服务任务、脚本任务等
- `flowable-constructs-sub-processes-and-call-activities.md` — 子流程与调用活动
- `flowable-constructs-transactions-and-concurrency.md` — 事务与并发
- `flowable-constructs-data-objects.md` — 数据对象
- `flowable-constructs-process-initiation-authorization.md` — 流程启动授权

### 条件加载机制

默认情况下，**不主动全量加载** references 下任何文件。按以下触发条件决定读取范围：

1. **新建/修改流程结构前**：先加载 `canonical-style.md` 与 `element-catalog.md`，确认整体风格与可用元素。
2. **配置具体元素时**：
   - 网关相关 → `flowable-constructs-gateways.md`
   - 事件相关 → `flowable-constructs-events.md`
   - 任务相关 → `flowable-constructs-tasks.md`
   - 子流程/调用活动 → `flowable-constructs-sub-processes-and-call-activities.md`
   - 事务/并发/数据对象/启动授权 → 对应 constructs 文件
3. **需要 Flowable 扩展属性时**：加载 `flowable-extensions.md` 查找属性说明。
4. **绘制或调整图形时**：加载 `layout-rules.md`。

### 避免全量读取的实现策略

- **目录索引优先**：先通过文件路径/文件名判断主题，而非打开文件全文扫描。
- **局部读取**：对已经按主题拆分的 `flowable-constructs-*.md`，通常只需读取对应单个文件；必要时使用 Read 工具的 `offset`/`limit` 读取相关段落。
- **关键词定位**：在不确定内容位置时，优先使用 Grep 或 SearchCodebase 在 references 目录中定位关键词，再 Read 目标片段。
- **顺序应用**：若一次任务需要多个参考文件，按建模步骤逐个读取并立即应用，避免同时缓存大量内容。
- **例外情况**：仅在用户明确要求"完整复制"、"全面审查"或"总结全部参考文档"时，才考虑全量读取。

### Token 使用优化

- 将大型官方文档按 h2 拆分为多个 `flowable-constructs-*.md` 文件，单文件主题聚焦，读取量自然受限。
- `canonical-style.md` 与 `layout-rules.md` 属于高频但体积较小的规范，可按需加载。
- 对于重复出现的建模模式，优先复用 SKILL.md 正文中的示例，只在需要深入细节时才查 references。
