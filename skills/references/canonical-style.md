# Flowable BPMN 规范化风格

BPMN 文件在 Flowable Modeler 中保存时会被序列化器重新格式化。如果初始写法不规范，每次保存都会产生大量无关差异，导致后续 Edit 匹配失败。

## 规则

- **`<definitions>` 写在一行**：命名空间按以下顺序声明：`xmlns`（默认 BPMN）、`xmlns:xsi`、`xmlns:flowable`、`xmlns:bpmndi`、`xmlns:omgdc`、`xmlns:omgdi`。随后是 `id`、`targetNamespace`。
- **ID 使用随机 8 位数字+字母**，保证全局唯一，避免人工命名冲突：
  - 流程（`<process>`）：`Flow_xxxxxxxx`
  - 节点/活动（startEvent、endEvent、userTask、serviceTask、scriptTask、callActivity、subProcess、exclusiveGateway、parallelGateway 等）：`Activity_xxxxxxxx`
  - 连线（`<sequenceFlow>`）：`Flow_xxxxxxxx`
  - 图形 Shape ID：对应节点 ID + `_di`，如 `Activity_xxxxxxxx_di`
  - 图形 Edge ID：对应连线 ID + `_di`，如 `Flow_xxxxxxxx_di`
- **两空格缩进**，不使用 Tab。
- **同级元素之间不留空行**。
- **空元素自闭合**，`/>` 前保留一个空格：`<flowable:field />`、`<omgdc:Bounds ... />`。
- 多属性扩展元素在长度合理时保持单行。
- 任务对应的 `<bpmndi:BPMNShape>` 内通常包含空的 `<bpmndi:BPMNLabel />`。
- 属性之间单空格分隔，不要为对齐而添加额外空格。
- `name` 属性保持人类可读的中文/英文业务名称，不参与 ID 生成。

## 骨架

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xmlns:flowable="http://flowable.org/bpmn"
             xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI"
             xmlns:omgdc="http://www.omg.org/spec/DD/20100524/DC"
             xmlns:omgdi="http://www.omg.org/spec/DD/20100524/DI"
             id="Definitions_1"
             targetNamespace="http://flowable.org/processdef">
  <process id="Flow_a1B2c3D4" name="My Process" isExecutable="true">
    <startEvent id="Activity_x9Y8z7W6" />
    <sequenceFlow id="Flow_e5F6g7H8" sourceRef="Activity_x9Y8z7W6" targetRef="Activity_m3N4o5P6" />
    <serviceTask id="Activity_m3N4o5P6" name="Do work" flowable:delegateExpression="${doWorkDelegate}" />
    <sequenceFlow id="Flow_q1R2s3T4" sourceRef="Activity_m3N4o5P6" targetRef="Activity_u5V6w7X8" />
    <endEvent id="Activity_u5V6w7X8" />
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

## 为什么重要

- **Edit 匹配可靠**：`Edit` 按字节匹配 `old_string`。Modeler 保存会改变空格、属性顺序；不规范文件首次保存后所有旧匹配都会失效。
- **差异清晰**：规范化文件在版本控制中只显示真实语义变更，不会混入格式调整噪声。
- **ID 全局唯一**：随机 ID 避免不同流程、不同文件之间出现同名元素，降低合并与引用错误风险。
