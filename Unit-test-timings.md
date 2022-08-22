# Unit test times

## Overview

| Method | Time | Tests Ran |
|----|----|----|
| make tests | 27.223s | 528 |
| make tests-cov | 38.614s | 528 |
| make tests-ind | 1m17.907s | 528 |

## Breakdown Per Test File

To generate the table below run `make tests-timing`. This target leverages 
`make tests-ind` so expect to wait at least that long. To copy the output to the clipboard, I use `make tests-timing | xclip -sel clip`.

| Method | Time | Tests Ran |
|----|----|----|
| ./bpmn/events/ActionManagementTest.py | 3.095s | 5 |
| ./bpmn/ParallelTest.py | 3.069s | 32 |
| ./bpmn/events/TimerCycleStartTest.py | 2.217s | 2 |
| ./bpmn/events/TimerCycleTest.py | 2.146s | 2 |
| ./bpmn/events/MessageBoundaryEventTest.py | 1.714s | 2 |
| ./serializer/jsonTest.py | 1.507s | 3 |
| ./bpmn/events/TimerDurationBoundaryTest.py | 1.173s | 2 |
| ./bpmn/events/TimerDurationBoundaryOnTaskTest.py | 1.027s | 2 |
| ./specs/ExecuteTest.py | 1.009s | 19 |
| ./bpmn/TooManyLoopsTest.py | 1.005s | 4 |
| ./bpmn/events/TimerIntermediateTest.py | 0.877s | 6 |
| ./serializer/xmlTest.py | 0.794s | 2 |
| ./bpmn/events/TimerDateTest.py | 0.693s | 2 |
| ./bpmn/events/TimerDurationTest.py | 0.666s | 2 |
| ./serializer/dictTest.py | 0.662s | 2 |
| ./bpmn/NITimerDurationBoundaryTest.py | 0.483s | 2 |
| ./camunda/ResetTokenNestedParallelTest.py | 0.470s | 4 |
| ./serializer/baseTest.py | 0.390s | 2 |
| ./bpmn/events/MessageNonInterruptTest.py | 0.373s | 6 |
| ./bpmn/CallActivitySubProcessPropTest.py | 0.276s | 5 |
| ./camunda/ResetTokenParallelMatrixTest.py | 0.249s | 4 |
| ./bpmn/events/MessageInterruptsTest.py | 0.194s | 4 |
| ./bpmn/events/MessageNonInterruptsSpTest.py | 0.184s | 4 |
| ./specs/WorkflowSpecTest.py | 0.154s | 7 |
| ./camunda/MultiInstanceArrayTest.py | 0.135s | 7 |
| ./bpmn/SwimLaneTest.py | 0.107s | 2 |
| ./bpmn/ExculsiveGatewayNonDefaultPathIntoMultiTest.py | 0.101s | 2 |
| ./docTest.py | 0.101s | 2 |
| ./bpmn/events/CallActivityMessageTest.py | 0.090s | 2 |
| ./bpmn/events/TransactionSubprocssTest.py | 0.090s | 5 |
| ./bpmn/BpmnWorkflowSerializerTest.py | 0.083s | 17 |
| ./bpmn/events/MessagesTest.py | 0.079s | 2 |
| ./bpmn/events/StartMessageEventTest.py | 0.073s | 2 |
| ./camunda/ResetTokenSubWorkflowTest.py | 0.066s | 2 |
| ./camunda/MultiInstanceParallelArrayTest.py | 0.064s | 2 |
| ./camunda/ResetTokenTest.py | 0.064s | 4 |
| ./bpmn/SubWorkflowMultiTest.py | 0.062s | 3 |
| ./camunda/ClashingNameTest.py | 0.058s | 4 |
| ./serializer/prettyxmlTest.py | 0.057s | 2 |
| ./camunda/SubWorkflowTest.py | 0.056s | 3 |
| ./bpmn/ParallelWithScriptTest.py | 0.055s | 5 |
| ./bpmn/AntiLoopTaskTest.py | 0.053s | 2 |
| ./camunda/ExclusiveGatewayPMITest.py | 0.052s | 4 |
| ./camunda/ResetTokenMIParallelTest.py | 0.047s | 2 |
| ./dmn/BoxDeepCopyTest.py | 0.047s | 3 |
| ./PatternTest.py | 0.043s | 2 |
| ./bpmn/PythonScriptEngineTest.py | 0.038s | 13 |
| ./camunda/DefaultGatewayPMITest.py | 0.038s | 2 |
| ./bpmn/NavListParallelGatewayTest.py | 0.037s | 3 |
| ./bpmn/events/CancelBoundaryEventTest.py | 0.036s | 3 |
| ./dmn/FeelBusinessRuleTaskParserTest.py | 0.034s | 3 |
| ./bpmn/ResetSubProcessTest.py | 0.033s | 2 |
| ./dmn/FeelKwargsParameterTest.py | 0.033s | 5 |
| ./bpmn/NavListExclusiveGatewayTest.py | 0.029s | 4 |
| ./bpmn/MultiInstanceTest.py | 0.029s | 3 |
| ./bpmn/MultiInstanceParallelCondTest.py | 0.026s | 2 |
| ./spiff/PrescriptPostscriptTest.py | 0.025s | 4 |
| ./bpmn/LoopTaskTest.py | 0.022s | 2 |
| ./dmn/FeelDateDecisionTest.py | 0.021s | 5 |
| ./dmn/DMNDictTest.py | 0.020s | 3 |
| ./specs/SubWorkflowTest.py | 0.019s | 7 |
| ./bpmn/NavLeadFrogTest.py | 0.016s | 2 |
| ./bpmn/ExternalMessageBoundaryEventTest.py | 0.016s | 2 |
| ./dmn/DMNCustomScriptTest.py | 0.016s | 3 |
| ./dmn/Dmn20191111VersionTest.py | 0.014s | 4 |
| ./dmn/BpmnDmnParserTest.py | 0.014s | 4 |
| ./bpmn/SameNameBugTest.py | 0.013s | 2 |
| ./camunda/ResetTokenParallelTaskCountTest.py | 0.013s | 2 |
| ./bpmn/DataObjectReferenceTest.py | 0.012s | 3 |
| ./camunda/serializer/CamundaExtensionsTest.py | 0.012s | 6 |
| ./bpmn/LoopBackNavTest.py | 0.010s | 2 |
| ./bpmn/ParallelOrderTest.py | 0.010s | 2 |
| ./bpmn/FeelExpressionEngineTest.py | 0.009s | 2 |
| ./bpmn/NavListBacktrackTest.py | 0.008s | 2 |
| ./WorkflowTest.py | 0.008s | 2 |
| ./dmn/FeelStringDecisionTest.py | 0.008s | 4 |
| ./dmn/InvalidBusinessRuleTaskParserTest.py | 0.008s | 2 |
| ./spiff/SpiffPropertiesTest.py | 0.007s | 2 |
| ./dmn/NearMissNameTest.py | 0.007s | 2 |
| ./dmn/FeelBoolDecisionTest.py | 0.007s | 3 |
| ./dmn/DmnFailVersionTest.py | 0.007s | 4 |
| ./specs/MergeTest.py | 0.006s | 19 |
| ./PersistSmallWorkflowTest.py | 0.005s | 2 |
| ./bpmn/ParserTest.py | 0.004s | 2 |
| ./bpmn/ClashingName2Test.py | 0.004s | 4 |
| ./bpmn/NestedProcessesTest.py | 0.003s | 2 |
| ./TaskTest.py | 0.003s | 2 |
| ./specs/TransformTest.py | 0.003s | 19 |
| ./dmn/LongOrDoubleRangeTest.py | 0.003s | 4 |
| ./dmn/DateDecisionTest.py | 0.003s | 5 |
| ./specs/CeleryTest.py | 0.002s | 21 |
| ./dmn/IntegerDecisionRangeTest.py | 0.002s | 4 |
| ./dmn/FeelStringIntegerDecisionTest.py | 0.002s | 5 |
| ./dmn/FeelListDecisionTest.py | 0.002s | 5 |
| ./camunda/specs/UserTaskSpecTest.py | 0.001s | 9 |
| ./specs/DeepMergeTest.py | 0.001s | 22 |
| ./specs/TaskSpecTest.py | 0.001s | 9 |
| ./specs/JoinTest.py | 0.001s | 18 |
| ./dmn/DictDecisionTest.py | 0.001s | 2 |
| ./dmn/LongDoubleComparisonTest.py | 0.001s | 3 |
| ./dmn/StringDecisionTest.py | 0.001s | 4 |
| ./dmn/FeelIntegerDecisionComparisonTest.py | 0.001s | 3 |
| ./dmn/DictDotNotationDecisionWeirdCharactersTest.py | 0.001s | 2 |
| ./dmn/DictDotNotationDecisionTest.py | 0.001s | 2 |
| ./dmn/BoolDecisionTest.py | 0.001s | 3 |
| ./dmn/Dmn20151101VersionTest.py | 0.001s | 3 |
| ./dmn/FeelNearMissNameTest.py | 0.001s | 3 |

