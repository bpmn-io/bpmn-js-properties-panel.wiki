List for supported BPMN Properties in the bpmn-js-properties-panel.

Defined [here](https://docs.camunda.org/manual/latest/reference/bpmn20/custom-extensions/).

# General

- [x] id

## Process
- [x] isExecutable

## DataObjects
- [x] id
- [x] name 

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
- [x] id
- [x] name
- [x] escalationCode

## DataStores
- [x] id
- [x] name

## EventDefinition
- [x] activityRef
- [x] waitForCompletion
- [x] messageRef
- [x] signalRef
- [x] errorRef
- [x] escalationRef
- [x] timeDate
- [x] timeDuration
- [x] timeCycle
- [x] camunda:escalationCodeVariable
- [x] camunda:errorCodeVariable

## Sequence Flow
- [x] conditionalExpression
- [x] language
- [x] camunda:resource

## UserTask/StartEvent
- [ ] humanPerformer
- [ ] potentialOwner
- [x] camunda:formKey
- [x] camunda:assignee
- [x] camunda:candidateGroups
- [x] camunda:candidateUsers
- [x] camunda:dueDate
- [x] camunda:priority
- [x] camunda:followUpDate
- [x] camunda:initiator
- [ ] camunda:formHandlerClass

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
- [x] camunda:caseBinding
- [x] camunda:caseRef
- [x] camunda:caseVersion
- [x] camunda:in
- [x] camunda:out
- [x] businessKey
- [x] variables
- [x] source
- [x] sourceExpression
- [x] target
- [x] local

# Multi Instance

- [x] loopCardinality
- [x] completionCondition
- [x] camunda:collection
- [x] camunda:elementVariable
- [x] camunda:exclusive
- [x] camunda:asyncBefore
- [x] camunda:asyncAfter

# Asynchronous Continuations

- [x] camunda:async
- [x] camunda:asyncBefore
- [x] camunda:asyncAfter
- [x] camunda:exclusive
- [x] camunda:failedJobRetryTimeCycle
- [x] camunda:jobPriority

# Form Data/Form Field

- [x] camunda:formData
- [x] camunda:formField
- [x] camunda:validation
- [x] camunda:constraint
- [x] camunda:value
- [x] camunda:properties
- [x] camunda:property
- [x] defaultValue
- [x] label
- [x] type
- [x] name
- [x] id
- [x] config
- [x] value

# Input/Output Parameters + Connector

- [x] camunda:inputParameter
- [x] camunda:inputOutput
- [x] camunda:outputParameter
- [x] camunda:list
- [x] camunda:map
- [x] camunda:entry
- [x] camunda:value
- [x] camunda:script
- [x] scriptFormat
- [x] key
- [x] camunda:connector
- [x] camunda:connectorId

# Field Injection

- [ ] camunda:field
- [ ] camunda:string
- [ ] camunda:expression
- [ ] stringValue
- [ ] expression

# Documentation

- [x] documentation

## Others (not only for a current BPMN Element)
- [x] scriptFormat
- [x] script
- [x] camunda:class
- [x] camunda:expression
- [x] camunda:delegateExpression
- [x] camunda:resultVariable
- [x] camunda:type
- [x] camunda:topic
- [x] camunda:executionListener
- [x] camunda:taskListener
- [x] camunda:script
- [x] camunda:resource
- [ ] camunda:potentialStarter
- [ ] camunda:candidateStarterGroups
- [ ] camunda:candidateStarterUsers

# Extensions (for all Base Elements)
- [x] camunda:properties
- [x] camunda:property
- [x] value
- [x] name
- [ ] id
