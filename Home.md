List for supported BPMN Properties in the bpmn-js-properties-panel.

Defined [here](https://docs.camunda.org/manual/latest/reference/bpmn20/custom-extensions/).

# General

- [x] id

## Process
- [x] isExecutable

## DataObjects
- [x] id
- [ ] name 

## Message
- [x] id
- [x] name

## Error
- [x] id
- [x] name
- [ ] errorCode

## Signal
- [x] id
- [x] name

## Escalation
- [x] id
- [x] name
- [ ] escalationCode

## DataStores
- [x] id
- [ ] name

## EventDefinition
- [ ] activityRef
- [x] messageRef
- [x] signalRef
- [x] errorRef
- [x] escalationRef
- [x] timeDate
- [x] timeDuration
- [x] timeCycle
- [ ] camunda:escalationCodeVariable
- [ ] camunda:errorCodeVariable
- [ ] camunda:async

## Sequence Flow
- [x] conditionalExpression

## UserTask
- [ ] humanPerformer
- [ ] potentialOwner
- [x] camunda:assignee
- [x] camunda:candidateGroups
- [x] camunda:candidateUsers
- [x] camunda:dueDate
- [x] camunda:priority
- [x] camunda:followUpDate

## BusinessRuleTask
- [x] camunda:decisionRef
- [x] camunda:decisionRefBinding
- [x] camunda:descisionRefVersion

## ScriptTask
- [x] scriptFormat
- [x] script
- [x] camunda:resource
- [x] camunda:resultVariable

## CallActivity
- [x] calledElement
- [x] camunda:calledElementBinding
- [x] camunda:calledElementVersion
- [ ] camunda:caseBinding
- [ ] camunda:caseRef
- [ ] camunda:caseVersion
- [ ] camunda:in
- [ ] camunda:out

## Others (not only for a current BPMN Element)
- [ ] waitForCompletion
- [x] language
- [x] camunda:class
- [x] camunda:expression
- [x] camunda:delegateExpression
- [x] camunda:formKey
- [x] camunda:initiator
- [x] camunda:resultVariable
- [x] camunda:type
- [x] camunda:topic
- [ ] camunda:formHandlerClass
- [ ] camunda:connector
- [ ] camunda:connectorId
- [x] camunda:executionListener
- [ ] camunda:field
- [ ] camunda:formProperty
- [ ] camunda:potentialStarter
- [ ] camunda:string
- [ ] camunda:taskListener
- [ ] camunda:candidateStarterGroups
- [ ] camunda:candidateStarterUsers

# Multi Instance

- [x] loopCardinality
- [x] completionCondition
- [x] camunda:collection
- [x] camunda:elementVariable
- [x] camunda:exclusive
- [x] camunda:asyncBefore
- [x] camunda:asyncAfter

# Asynchronous Continuations

- [x] camunda:asyncBefore
- [x] camunda:asyncAfter
- [x] camunda:exclusive
- [x] camunda:failedJobRetryTimeCycle
- [ ] camunda:jobPriority

# Extension Elements

- [ ] defaultValue
- [ ] label
- [ ] type
- [ ] value
- [ ] config
- [x] scriptFormat
- [x] script
- [x] camunda:resource
- [ ] camunda:formData
- [ ] camunda:formField
- [ ] camunda:validation
- [ ] camunda:constraint
- [ ] camunda:value
- [ ] camunda:properties
- [ ] camunda:property
- [ ] camunda:inputParameter
- [ ] camunda:inputOutput
- [ ] camunda:outputParameter
- [ ] camunda:list
- [ ] camunda:map
- [ ] camunda:entry

# Documentation

- [x] documentation