List for supported BPMN Properties in the bpmn-js-properties-panel

# General

## Process
- [ ] id
- [x] name
- [x] isExecutable

## DataObjects
- [ ] id
- [ ] name 

## Message
- [x] id
- [x] name

## Error
- [x] id
- [x] name
- [x] errorCode

## Signal
- [x] id
- [x] name

## Escalation
- [ ] id
- [ ] name
- [ ] escalationCode

## DataStores
- [ ] id
- [ ] name

## EventDefinition
- [ ] cancelActivity
- [ ] activityRef
- [ ] messageRef
- [ ] signalRef
- [ ] errorRef
- [ ] timeDate
- [ ] timeDuration
- [ ] timeCycle
- [ ] camunda:escalationCodeVariable
- [ ] camunda:errorCodeVariable
- [ ] camunda:async

## Tasks, Events, Gateways, Subprocess
- [ ] id
- [ ] name

## XOR-, OR-Gateway
- [ ] conditionalExpression

## UserTask
- [ ] humanPerformer?
- [ ] potentialOwner?
- [x] camunda:assignee
- [x] camunda:candidateGroups
- [x] camunda:candidateUsers
- [x] camunda:dueDate
- [x] camunda:priority
- [x] camunda:followUpDate

## BusinessRuleTask
- [ ] camunda:decisionRef
- [ ] camunda:decisionRefBinding
- [ ] camunda:descisionRefVersion

## ScriptTask
- [ ] scriptFormat
- [ ] script
- [ ] camunda:resource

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
- [ ] default (default flow)
- [ ] triggeredByEvent
- [ ] isForCompensation
- [ ] waitForCompletion
- [x] camunda:class
- [x] camunda:expression
- [x] camunda:delegateExpression
- [x] camunda:formKey
- [x] camunda:initiator
- [ ] camunda:resultVariable
- [ ] camunda:formHandlerClass
- [ ] camunda:type
- [ ] camunda:connector
- [ ] camunda:connectorId
- [ ] camunda:executionListener
- [ ] camunda:field
- [ ] camunda:formProperty
- [ ] camunda:potentialStarter
- [ ] camunda:string
- [ ] camunda:taskListener
- [ ] camunda:candidateStarterGroups
- [ ] camunda:candidateStarterUsers

# Multi Instance

- [ ] standardLoopCharacteristics (isLoop)
- [ ] isSequential
- [x] multiInstanceLoopCharacteristics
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

- [ ] id
- [ ] name
- [ ] defaultValue
- [ ] label
- [ ] type
- [ ] value
- [ ] config
- [ ] scriptFormat
- [ ] script
- [ ] camunda:resource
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