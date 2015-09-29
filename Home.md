List for supported BPMN Properties in the bpmn-js-properties-panel

# General

## Process, Participants
- [x] name
- [x] isExecutable

## ServiceTask
- [x] camunda:class
- [x] camunda:expression
- [x] camunda:delegateExpression

## UserTask
- [x] camunda:assignee
- [x] camunda:formKey
- [x] camunda:candidateUsers
- [x] camunda:candidateGroups
- [x] camunda:dueDate
- [x] camunda:followUpDate
- [x] camunda:priority

## ReceiveTask
- [x] messageRef

## CallActivity
- [x] calledElement
- [x] camunda:calledElementBinding
- [x] camunda:calledElementVersion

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

# Documentation

- [x] documentation