# Flowable BPMN Skill

一个面向 AI 编码助手的 **Flowable BPMN 2.0 建模 Skill**，帮助你在不打开 Modeler 的情况下，用自然语言即可生成、修改和校验符合 Flowable 规范的 BPMN 流程文件。

> 本 Skill 的定位与使用方式参考 [camunda/skills](https://github.com/camunda/skills/tree/main/skills/camunda-bpmn)，但目标引擎替换为 **Flowable**，扩展规范遵循 Flowable 官方文档。

---

## 简介

在企业级工作流、业务审批、自动化流程编排等场景下，Flowable 是最主流的开源 BPMN 引擎之一。直接手写 BPMN XML 容易踩到以下坑：

- 命名空间拼错、扩展属性用错；
- 缺少 `bpmndi:` 图形信息，导入 Modeler 后一片空白；
- 元素 ID 不规范，Modeler 重新保存后产生大量无关 diff；
- 条件表达式、调用活动变量映射等 Flowable 特有扩展记不清。

本 Skill 把上述经验沉淀成一份**可被 AI 助手加载的指令与参考集**，让 Agent 像资深 BPMN 工程师一样按规范产出可执行的流程定义。

---

## 适用场景

| 场景 | 典型需求 |
| --- | --- |
| **新建流程** | 从零生成一个可被 Flowable 引擎部署的 `.bpmn20.xml` |
| **修改流程** | 在已有 BPMN 文件中加节点、改分支、调人员分配 |
| **配置 Flowable 扩展** | 服务任务 `flowable:class` / `delegateExpression` / `expression`、人员分配 `assignee` / `candidateGroups`、多实例、定时器、消息/信号关联 |
| **子流程与调用活动** | 配置 `<flowable:in>` / `<flowable:out>` 变量映射 |
| **校验流程** | 通过 Modeler Validate 按钮，或用 `BpmnXMLConverter` 解析测试排查 XML/语义错误 |
| **学习/查阅** | 按需检索 Flowable 官方构造（事件、网关、任务、事务…）的速查与详解 |

---

## 功能特性

- **可执行的 BPMN 2.0 XML**：`isExecutable="true"`，包含完整的 `<bpmndi:BPMNDiagram>` 图形信息，导入 Modeler 即有正确布局。
- **规范化风格（Canonical Style）**：统一命名空间、ID 规则、缩进与空元素写法，使 Modeler 重新保存后的 diff 最小。
- **Flowable 扩展全覆盖**：服务任务（`class` / `delegateExpression` / `expression` / 内置 type）、用户任务人员分配、脚本任务、调用活动、多实例、定时器、消息/信号事件等。
- **分级、按需加载的参考资料**：将官方文档按主题拆分为 `flowable-constructs-*.md`，避免一次性全量读取消耗上下文。
- **校验闭环**：明确以 Flowable Modeler Validate 或 `BpmnXMLConverter` 解析作为完成判据。

---

## 仓库结构

```
.
├── skills/
│   ├── SKILL.md                              # 主指令：建模规则、XML 骨架、校验流程
│   └── references/
│       ├── canonical-style.md                # 规范化风格（命名空间、ID、空元素…）
│       ├── element-catalog.md                # 元素速查表
│       ├── layout-rules.md                   # BPMN-DI 布局规则
│       ├── expressions.md                    # JUEL / Spring EL 表达式
│       ├── forms.md                          # flowable:formKey 表单模型
│       ├── service-delegates.md              # JavaDelegate / Spring Bean
│       ├── flowable-extensions.md            # Flowable 特有扩展属性总览
│       └── flowable-constructs-*.md          # 官方构造详解（事件/网关/任务/子流程/事务/数据对象/启动授权…）
└── README.md
```

---

## 使用说明

### 1. 作为 Skill 加载

将本仓库（或 `skills/` 目录）按你所用 AI 助手的 Skill 规范安装：

- **Claude Code**：将 `skills/flowable-bpmn` 放到 `~/.claude/skills/` 或项目的 `.claude/skills/`。
- **Cursor / Trae / 其他兼容 Agent**：参考对应工具的 Skill 加载机制，使 Agent 在需要时能够读取 `SKILL.md` 和 `references/`。

加载后，Agent 在涉及 Flowable BPMN 建模、修改、校验的任务中会自动按本 Skill 的规则工作。

### 2. 与 Agent 协作的常见指令

- **新建流程**：`帮我创建一个请假审批流程：员工提交 → 直属经理审批 → HR 备案，要求 HR 节点配置 candidateGroups。`
- **修改流程**：`在现有流程的 “经理审批” 之后增加一个并行分支：通知财务 + 通知 IT。`
- **配置扩展**：`把这个服务任务改成调用 Spring Bean notificationDelegate，变量用 ${orderId}。`
- **校验**：`这个 BPMN 在 Modeler 里校验失败，帮我看看是哪儿的问题。`

### 3. 生成结果的最小骨架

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
    <!-- 任务节点等信息 -->
  </process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Flow_a1B2c3D4">
      <!-- BPMNShape / BPMNEdge -->
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</definitions>
```

完整示例与扩展写法见 [SKILL.md](skills/SKILL.md)。

### 4. 校验闭环

BPMN 编辑**结构上完成**前必须通过校验，推荐顺序：

1. **Flowable Modeler / Design**：直接点击 Validate 按钮（最推荐）。
2. **无 Modeler 时**：用 `BpmnXMLConverter` 在 Java 测试中解析：
   ```java
   BpmnXMLConverter converter = new BpmnXMLConverter();
   BpmnModel model = converter.convertToBpmnModel(
       new InputStreamSource(new FileInputStream("process.bpmn")), true, false);
   ```
   捕获 `XMLException` / `BpmnXMLException` 并按提示修正。

---

## 参考资料加载策略

`references/` 下的文件**不会**被 Agent 默认全量读取，而是按需加载：

| 触发条件 | 加载文件 |
| --- | --- |
| 新建/修改流程结构前 | `canonical-style.md`、`element-catalog.md` |
| 网关 / 事件 / 任务 / 子流程 / 事务 等具体元素 | 对应 `flowable-constructs-*.md` |
| 配置 Flowable 特有扩展 | `flowable-extensions.md` |
| 绘制或调整图形 | `layout-rules.md` |
| 复杂表达式 / 表单 / 服务任务实现 | `expressions.md` / `forms.md` / `service-delegates.md` |

该策略由 [SKILL.md](skills/SKILL.md) 中的"参考资料与分级加载策略"小节强制约束。

---

## 最佳实践

- **ID 全局唯一**：使用 8 位随机数字+字母，前缀按类型区分（`Flow_` / `Activity_` / `Flow_…_di`）。
- **保留 `bpmndi` 图形信息**：让流程在 Modeler 中"开箱即用"。
- **任务命名采用动词 + 对象**（如 "Review invoice"），业务名与 ID 分离。
- **条件表达式统一用 JUEL/Spring EL**：`${approved == true}` 而非裸 `approved`。
- **每次大改后立即校验**，避免错误在多轮编辑中累积。

---

## 许可证

本项目基于 [MIT License](LICENSE) 开源。

---

## 参考来源

1. [Flowable BPMN 2.0 Constructs](https://www.flowable.com/open-source/docs/bpmn/ch07b-BPMN-Constructs) — 本 Skill 中所有 BPMN 构造与扩展属性的权威依据。
2. [camunda/skills - camunda-bpmn](https://github.com/camunda/skills/tree/main/skills/camunda-bpmn) — Skill 的组织形式、按需加载策略与文档结构的参考蓝本。
