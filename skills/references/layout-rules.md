# Flowable BPMN 图形布局规则

管理 `<bpmndi:BPMNDiagram>` 中元素坐标与连线的规则。Flowable Modeler 示例中事件常用 30×30，但为与主流建模习惯保持一致，本技能采用以下标准尺寸；若项目要求与 Flowable Modeler 默认输出完全一致，可调整为 30×30。

## 标准元素尺寸

| 元素类型 | 宽度 | 高度 |
|----------|------|------|
| 开始事件 | 36 | 36 |
| 结束事件 | 36 | 36 |
| 中间事件 | 36 | 36 |
| 边界事件 | 36 | 36 |
| 任务（所有类型） | 100 | 80 |
| 网关 | 50 | 50 |
| 子流程 | 可变 | 可变 |

## 间距规则

- **水平间距**：相邻元素中心间距约 150 px（任务之间中心距约 200 px）。
- **垂直分支间距**：并行分支中心间距 100 px。
- **最小间隙**：元素边界之间至少 20 px，避免重叠。
- **子流程内边距**：四边至少保留 50 px 内边距。

## 布局模式

### 线性流程（从左到右）

```
Start(152,102) → Task(240,80) → Gateway(390,95) → End(490,102)
```

```xml
<bpmndi:BPMNShape id="Activity_x9Y8z7W6_di" bpmnElement="Activity_x9Y8z7W6">
  <omgdc:Bounds x="152" y="102" width="36" height="36" />
</bpmndi:BPMNShape>
<bpmndi:BPMNShape id="Activity_m3N4o5P6_di" bpmnElement="Activity_m3N4o5P6">
  <omgdc:Bounds x="240" y="80" width="100" height="80" />
</bpmndi:BPMNShape>
<bpmndi:BPMNShape id="Activity_i1J2k3L4_di" bpmnElement="Activity_i1J2k3L4">
  <omgdc:Bounds x="390" y="95" width="50" height="50" />
</bpmndi:BPMNShape>
<bpmndi:BPMNShape id="Activity_u5V6w7X8_di" bpmnElement="Activity_u5V6w7X8">
  <omgdc:Bounds x="490" y="102" width="36" height="36" />
</bpmndi:BPMNShape>
```

### 并行分支

以分叉网关为中心，上下对称分布：

```
                    ┌─ Task_A (y=0) ──┐
Start → Fork(y=95) ┤                  ├ Join → End
                    └─ Task_B (y=190) ┘
```

- 上分支：`y = forkY - verticalSpacing/2 - taskHeight/2`
- 下分支：`y = forkY + verticalSpacing/2 - taskHeight/2`

### 排他网关两分支

```
                              ┌─ End_Approved (y=80)
Task → Gateway(390,95) ──────┤
                              └─ End_Rejected (y=170)
```

### 居中公式

- **事件与任务垂直居中**：`eventY = taskY + (taskHeight - eventHeight) / 2`
  - 例：任务 `y=80, h=80`，事件 `y = 80 + (80-36)/2 = 102`。
- **网关与任务垂直居中**：`gatewayY = taskY + (taskHeight - gatewayHeight) / 2`
  - 例：任务 `y=80, h=80`，网关 `y = 80 + (80-50)/2 = 95`。

## 序列流边线

边线通过 `<omgdi:waypoint>` 连接形状；简单水平连接需要两个点：

```xml
<bpmndi:BPMNEdge id="Flow_a1B2c3D4_di" bpmnElement="Flow_a1B2c3D4">
  <omgdi:waypoint x="188" y="120" />  <!-- 开始事件右边缘 -->
  <omgdi:waypoint x="240" y="120" />  <!-- 任务左边缘 -->
</bpmndi:BPMNEdge>
```

### 航点计算

- **事件右边缘**：`x = eventX + eventWidth`，`y = eventY + eventHeight/2`
- **任务左边缘**：`x = taskX`，`y = taskY + taskHeight/2`
- **任务右边缘**：`x = taskX + taskWidth`，`y = taskY + taskHeight/2`
- **网关右边缘**：`x = gatewayX + gatewayWidth`，`y = gatewayY + gatewayHeight/2`
- **网关下边缘**：`x = gatewayX + gatewayWidth/2`，`y = gatewayY + gatewayHeight`

**仅允许正交线段。** 相邻航点之间必须纯水平或纯垂直。需要转弯时，添加中间航点实现 90° 转向：

```xml
<bpmndi:BPMNEdge id="Flow_e5F6g7H8_di" bpmnElement="Flow_e5F6g7H8">
  <omgdi:waypoint x="415" y="145" />  <!-- 网关底部 -->
  <omgdi:waypoint x="415" y="230" />  <!-- 中间点：向下 -->
  <omgdi:waypoint x="490" y="230" />  <!-- 下侧任务左侧 -->
</bpmndi:BPMNEdge>
```

## 边界事件定位

边界事件放在附加任务底部中央：

```xml
<!-- 任务 (240,80,100,80) -->
<bpmndi:BPMNShape id="Activity_m5N6o7P8_di" bpmnElement="Activity_m5N6o7P8">
  <omgdc:Bounds x="272" y="142" width="36" height="36" />
</bpmndi:BPMNShape>
```

公式：`x = taskX + taskWidth/2 - eventWidth/2`，`y = taskY + taskHeight - eventHeight/2`

## 子流程布局

子流程边界必须包含所有内部元素，并保留 ≥50 px 内边距：

```xml
<bpmndi:BPMNShape id="Activity_q1R2s3T4_di" bpmnElement="Activity_q1R2s3T4" isExpanded="true">
  <omgdc:Bounds x="200" y="50" width="400" height="200" />
</bpmndi:BPMNShape>
```

## 增量布局原则

修改已有流程时：

1. 只调整新增/移动元素的 DI。
2. 在序列流中插入新元素时，将下游元素整体右移。
3. 新增分支时，为分支腾出垂直空间。
4. 除非明确要求，否则不要重新计算整个布局。
