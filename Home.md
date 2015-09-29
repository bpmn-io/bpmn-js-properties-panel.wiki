List for supported BPMN Properties in the bpmn-js-properties-panel

# General

## Process
- [ ] id
- [x] name
- [x] isExecutable
- [ ] camunda:candidateStarterGroups
- [ ] camunda:candidateStarterUsers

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

## UserTask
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
- [ ] camunda:resource

## CallActivity
- [x] calledElement
- [x] camunda:calledElementBinding
- [x] camunda:calledElementVersion
- [ ] camunda:caseBinding
- [ ] camunda:caseRef
- [ ] camunda:caseVersion

## Error Events
- [ ] camunda:errorCodeVariable

## Escalation Events
- [ ] camunda:escalationCodeVariable

## Others (not only for a current BPMN Element)
- [x] messageRef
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
- [ ] camunda:constraint
- [ ] camunda:entry
- [ ] camunda:executionListener
- [ ] camunda:field
- [ ] camunda:formData
- [ ] camunda:formField
- [ ] camunda:formProperty
- [ ] camunda:in
- [ ] camunda:inputParameter
- [ ] camunda:inputOutput
- [ ] camunda:list
- [ ] camunda:map
- [ ] camunda:out
- [ ] camunda:outputParameter
- [ ] camunda:potentialStarter
- [ ] camunda:properties
- [ ] camunda:property
- [ ] camunda:script
- [ ] camunda:string
- [ ] camunda:taskListener
- [ ] camunda:validation
- [ ] camunda:value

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

# Documentation

- [x] documentation