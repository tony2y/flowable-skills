---
source: https://www.flowable.com/open-source/docs/bpmn/ch07b-BPMN-Constructs#sequence-flow
title: Sequence Flow
---

# Sequence Flow

> 本文档内容来源于 [Flowable BPMN 2.0 Constructs](https://www.flowable.com/open-source/docs/bpmn/ch07b-BPMN-Constructs#sequence-flow)，仅作为 BPMN 建模参考。

### Description

A sequence flow is the connector between two elements of a process. After an element is visited during process execution, all outgoing sequence flows will be followed. This means that the default nature of BPMN 2.0 is to be parallel: two outgoing sequence flows will create two separate, parallel paths of execution.

### Graphical notation

A sequence flow is visualized as an arrow going from the source element towards the target element. The arrow always points towards the target.

![bpmn.sequence.flow](https://www.flowable.com/open-source/docs/assets/bpmn/bpmn.sequence.flow.png)

### XML representation

Sequence flows need to have a process-unique **id** and references to an existing **source** and **target** element.

```
<sequenceFlow id="flow1" sourceRef="theStart" targetRef="theTask" />
```

### Conditional sequence flow

#### Description

A sequence flow can have a condition defined on it. When a BPMN 2.0 activity is left, the default behavior is to evaluate the conditions on the outgoing sequence flows. When a condition evaluates to *true*, that outgoing sequence flow is selected. When multiple sequence flows are selected that way, multiple *executions* will be generated and the process will be continued in a parallel way.

**Note:** the above holds for BPMN 2.0 activities (and events), but not for gateways. Gateways will handle sequence flows with conditions in specific ways, depending on the gateway type.

#### Graphical notation

A conditional sequence flow is visualized as a regular sequence flow, with a small diamond at the beginning. The condition expression is shown next to the sequence flow.

![bpmn.conditional.sequence.flow](https://www.flowable.com/open-source/docs/assets/bpmn/bpmn.conditional.sequence.flow.png)

#### XML representation

A conditional sequence flow is represented in XML as a regular sequence flow, containing a **conditionExpression** sub-element. Note that currently only *tFormalExpressions* are supported, Omitting the *xsi:type=""* definition will simply default to the only supported type of expressions.

```
<sequenceFlow id="flow" sourceRef="theStart" targetRef="theTask">
  <conditionExpression xsi:type="tFormalExpression">
    <![CDATA[${order.price > 100 && order.price < 250}]]>
  </conditionExpression>
</sequenceFlow>
```

Currently, conditionalExpressions can **only be used with UEL**. Detailed information about these can be found in the section on [Expressions](https://www.flowable.com/open-source/docs/bpmn/ch04-API#expressions). The expression used should resolve to a boolean value, otherwise an exception is thrown while evaluating the condition.

- The example below references the data of a process variable, in the typical JavaBean style through getters.

```
<conditionExpression xsi:type="tFormalExpression">
  <![CDATA[${order.price > 100 && order.price < 250}]]>
</conditionExpression>
```

- This example invokes a method that resolves to a boolean value.

```
<conditionExpression xsi:type="tFormalExpression">
  <![CDATA[${order.isStandardOrder()}]]>
</conditionExpression>
```

The Flowable distribution contains the following example process using value and method expressions (see *org.flowable.examples.bpmn.expression)*:

![bpmn.uel expression.on.seq.flow](https://www.flowable.com/open-source/docs/assets/bpmn/bpmn.uel-expression.on.seq.flow.png)

### Default sequence flow

#### Description

All BPMN 2.0 tasks and gateways can have a **default sequence flow**. This sequence flow is only selected as the outgoing sequence flow for that activity if and only if none of the other sequence flows could be selected. Conditions on a default sequence flow are always ignored.

#### Graphical notation

A default sequence flow is visualized as a regular sequence flow, with a 'slash' marker at the beginning.

![bpmn.default.sequence.flow](https://www.flowable.com/open-source/docs/assets/bpmn/bpmn.default.sequence.flow.png)

#### XML representation

A default sequence flow for a certain activity is defined by the **default attribute** on that activity. The following XML snippet shows an example of an exclusive gateway that has as default sequence flow, *flow 2*. Only when *conditionA* and *conditionB* both evaluate to false, will it be chosen as the outgoing sequence flow for the gateway.

```
<exclusiveGateway id="exclusiveGw" name="Exclusive Gateway" default="flow2" />

<sequenceFlow id="flow1" sourceRef="exclusiveGw" targetRef="task1">
    <conditionExpression xsi:type="tFormalExpression">${conditionA}</conditionExpression>
</sequenceFlow>

<sequenceFlow id="flow2" sourceRef="exclusiveGw" targetRef="task2"/>

<sequenceFlow id="flow3" sourceRef="exclusiveGw" targetRef="task3">
    <conditionExpression xsi:type="tFormalExpression">${conditionB}</conditionExpression>
</sequenceFlow>
```

Which corresponds with the following graphical representation:
