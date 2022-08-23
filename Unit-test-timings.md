# Unit test times

The times reported on this page reflect snapshots taken at various points 
in time while investigating the duration of the test suite. They are not meant to be methodical, but should help point out areas of improvement.

## Overview

tl;dr `make tests` used to take ~38 seconds on my machine, see current time below.

Current:

| Method | Time | Tests Ran |
|----|----|----|
| make tests | 20.246s | 528 |
| make tests-cov | 28.048s | 528 |
| make tests-ind | 1m11.043s | 528 |

Original:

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
| ./tests/SpiffWorkflow/bpmn/events/TimerCycleStartTest.py | 2.165s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerCycleTest.py | 2.119s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelTest.py | 1.818s | 32 |
| ./tests/SpiffWorkflow/bpmn/events/MessageBoundaryEventTest.py | 1.549s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationBoundaryTest.py | 1.095s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationBoundaryOnTaskTest.py | 1.026s | 2 |
| ./tests/SpiffWorkflow/serializer/jsonTest.py | 0.887s | 3 |
| ./tests/SpiffWorkflow/bpmn/TooManyLoopsTest.py | 0.815s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDateTest.py | 0.700s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationTest.py | 0.638s | 2 |
| ./tests/SpiffWorkflow/specs/ExecuteTest.py | 0.506s | 19 |
| ./tests/SpiffWorkflow/bpmn/NITimerDurationBoundaryTest.py | 0.476s | 2 |
| ./tests/SpiffWorkflow/serializer/xmlTest.py | 0.475s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerIntermediateTest.py | 0.428s | 6 |
| ./tests/SpiffWorkflow/serializer/dictTest.py | 0.393s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenNestedParallelTest.py | 0.257s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/MessageNonInterruptTest.py | 0.244s | 6 |
| ./tests/SpiffWorkflow/bpmn/CallActivitySubProcessPropTest.py | 0.172s | 5 |
| ./tests/SpiffWorkflow/serializer/baseTest.py | 0.169s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/MessageInterruptsTest.py | 0.156s | 4 |
| ./tests/SpiffWorkflow/camunda/ResetTokenParallelMatrixTest.py | 0.144s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/MessageNonInterruptsSpTest.py | 0.128s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/ActionManagementTest.py | 0.121s | 5 |
| ./tests/SpiffWorkflow/docTest.py | 0.087s | 2 |
| ./tests/SpiffWorkflow/camunda/MultiInstanceArrayTest.py | 0.077s | 7 |
| ./tests/SpiffWorkflow/bpmn/BpmnWorkflowSerializerTest.py | 0.065s | 17 |
| ./tests/SpiffWorkflow/specs/WorkflowSpecTest.py | 0.065s | 7 |
| ./tests/SpiffWorkflow/bpmn/events/MessagesTest.py | 0.063s | 2 |
| ./tests/SpiffWorkflow/bpmn/SwimLaneTest.py | 0.058s | 2 |
| ./tests/SpiffWorkflow/bpmn/ExculsiveGatewayNonDefaultPathIntoMultiTest.py | 0.055s | 2 |
| ./tests/SpiffWorkflow/serializer/prettyxmlTest.py | 0.053s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TransactionSubprocssTest.py | 0.052s | 5 |
| ./tests/SpiffWorkflow/bpmn/events/CallActivityMessageTest.py | 0.051s | 2 |
| ./tests/SpiffWorkflow/camunda/MultiInstanceParallelArrayTest.py | 0.042s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/StartMessageEventTest.py | 0.040s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenTest.py | 0.039s | 4 |
| ./tests/SpiffWorkflow/camunda/ClashingNameTest.py | 0.038s | 4 |
| ./tests/SpiffWorkflow/camunda/ResetTokenSubWorkflowTest.py | 0.037s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelWithScriptTest.py | 0.034s | 5 |
| ./tests/SpiffWorkflow/camunda/SubWorkflowTest.py | 0.033s | 3 |
| ./tests/SpiffWorkflow/camunda/ExclusiveGatewayPMITest.py | 0.032s | 4 |
| ./tests/SpiffWorkflow/dmn/BoxDeepCopyTest.py | 0.032s | 3 |
| ./tests/SpiffWorkflow/bpmn/AntiLoopTaskTest.py | 0.031s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenMIParallelTest.py | 0.030s | 2 |
| ./tests/SpiffWorkflow/bpmn/SubWorkflowMultiTest.py | 0.029s | 3 |
| ./tests/SpiffWorkflow/bpmn/PythonScriptEngineTest.py | 0.029s | 13 |
| ./tests/SpiffWorkflow/PatternTest.py | 0.027s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/CancelBoundaryEventTest.py | 0.023s | 3 |
| ./tests/SpiffWorkflow/camunda/DefaultGatewayPMITest.py | 0.023s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelKwargsParameterTest.py | 0.022s | 5 |
| ./tests/SpiffWorkflow/bpmn/ResetSubProcessTest.py | 0.020s | 2 |
| ./tests/SpiffWorkflow/bpmn/NavListParallelGatewayTest.py | 0.020s | 3 |
| ./tests/SpiffWorkflow/bpmn/MultiInstanceTest.py | 0.019s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelDateDecisionTest.py | 0.019s | 5 |
| ./tests/SpiffWorkflow/bpmn/NavListExclusiveGatewayTest.py | 0.018s | 4 |
| ./tests/SpiffWorkflow/bpmn/MultiInstanceParallelCondTest.py | 0.017s | 2 |
| ./tests/SpiffWorkflow/spiff/PrescriptPostscriptTest.py | 0.016s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelBusinessRuleTaskParserTest.py | 0.015s | 3 |
| ./tests/SpiffWorkflow/bpmn/NavLeadFrogTest.py | 0.013s | 2 |
| ./tests/SpiffWorkflow/dmn/DMNDictTest.py | 0.013s | 3 |
| ./tests/SpiffWorkflow/dmn/Dmn20191111VersionTest.py | 0.013s | 4 |
| ./tests/SpiffWorkflow/bpmn/LoopTaskTest.py | 0.012s | 2 |
| ./tests/SpiffWorkflow/camunda/serializer/CamundaExtensionsTest.py | 0.011s | 6 |
| ./tests/SpiffWorkflow/dmn/BpmnDmnParserTest.py | 0.011s | 4 |
| ./tests/SpiffWorkflow/dmn/DMNCustomScriptTest.py | 0.011s | 3 |
| ./tests/SpiffWorkflow/bpmn/SameNameBugTest.py | 0.010s | 2 |
| ./tests/SpiffWorkflow/bpmn/ExternalMessageBoundaryEventTest.py | 0.009s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenParallelTaskCountTest.py | 0.009s | 2 |
| ./tests/SpiffWorkflow/specs/SubWorkflowTest.py | 0.009s | 7 |
| ./tests/SpiffWorkflow/bpmn/FeelExpressionEngineTest.py | 0.008s | 2 |
| ./tests/SpiffWorkflow/bpmn/DataObjectReferenceTest.py | 0.008s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelStringDecisionTest.py | 0.007s | 4 |
| ./tests/SpiffWorkflow/dmn/InvalidBusinessRuleTaskParserTest.py | 0.007s | 2 |
| ./tests/SpiffWorkflow/bpmn/LoopBackNavTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelOrderTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/dmn/NearMissNameTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelBoolDecisionTest.py | 0.006s | 3 |
| ./tests/SpiffWorkflow/dmn/DmnFailVersionTest.py | 0.006s | 4 |
| ./tests/SpiffWorkflow/bpmn/NavListBacktrackTest.py | 0.005s | 2 |
| ./tests/SpiffWorkflow/spiff/SpiffPropertiesTest.py | 0.005s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParserTest.py | 0.004s | 2 |
| ./tests/SpiffWorkflow/bpmn/ClashingName2Test.py | 0.004s | 4 |
| ./tests/SpiffWorkflow/WorkflowTest.py | 0.004s | 2 |
| ./tests/SpiffWorkflow/specs/MergeTest.py | 0.003s | 19 |
| ./tests/SpiffWorkflow/dmn/LongOrDoubleRangeTest.py | 0.003s | 4 |
| ./tests/SpiffWorkflow/dmn/DateDecisionTest.py | 0.003s | 5 |
| ./tests/SpiffWorkflow/PersistSmallWorkflowTest.py | 0.003s | 2 |
| ./tests/SpiffWorkflow/bpmn/NestedProcessesTest.py | 0.002s | 2 |
| ./tests/SpiffWorkflow/TaskTest.py | 0.002s | 2 |
| ./tests/SpiffWorkflow/specs/TransformTest.py | 0.002s | 19 |
| ./tests/SpiffWorkflow/specs/CeleryTest.py | 0.002s | 21 |
| ./tests/SpiffWorkflow/dmn/IntegerDecisionRangeTest.py | 0.002s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelStringIntegerDecisionTest.py | 0.002s | 5 |
| ./tests/SpiffWorkflow/dmn/FeelListDecisionTest.py | 0.002s | 5 |
| ./tests/SpiffWorkflow/camunda/specs/UserTaskSpecTest.py | 0.001s | 9 |
| ./tests/SpiffWorkflow/specs/DeepMergeTest.py | 0.001s | 22 |
| ./tests/SpiffWorkflow/specs/TaskSpecTest.py | 0.001s | 9 |
| ./tests/SpiffWorkflow/specs/JoinTest.py | 0.001s | 18 |
| ./tests/SpiffWorkflow/dmn/DictDecisionTest.py | 0.001s | 2 |
| ./tests/SpiffWorkflow/dmn/LongDoubleComparisonTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/StringDecisionTest.py | 0.001s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelIntegerDecisionComparisonTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/DictDotNotationDecisionWeirdCharactersTest.py | 0.001s | 2 |
| ./tests/SpiffWorkflow/dmn/DictDotNotationDecisionTest.py | 0.001s | 2 |
| ./tests/SpiffWorkflow/dmn/BoolDecisionTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/Dmn20151101VersionTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelNearMissNameTest.py | 0.001s | 3 |
| Method | Time | Tests Ran |
|----|----|----|
| ./tests/SpiffWorkflow/bpmn/events/TimerCycleStartTest.py | 2.165s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerCycleTest.py | 2.119s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelTest.py | 1.818s | 32 |
| ./tests/SpiffWorkflow/bpmn/events/MessageBoundaryEventTest.py | 1.549s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationBoundaryTest.py | 1.095s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationBoundaryOnTaskTest.py | 1.026s | 2 |
| ./tests/SpiffWorkflow/serializer/jsonTest.py | 0.887s | 3 |
| ./tests/SpiffWorkflow/bpmn/TooManyLoopsTest.py | 0.815s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDateTest.py | 0.700s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationTest.py | 0.638s | 2 |
| ./tests/SpiffWorkflow/specs/ExecuteTest.py | 0.506s | 19 |
| ./tests/SpiffWorkflow/bpmn/NITimerDurationBoundaryTest.py | 0.476s | 2 |
| ./tests/SpiffWorkflow/serializer/xmlTest.py | 0.475s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerIntermediateTest.py | 0.428s | 6 |
| ./tests/SpiffWorkflow/serializer/dictTest.py | 0.393s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenNestedParallelTest.py | 0.257s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/MessageNonInterruptTest.py | 0.244s | 6 |
| ./tests/SpiffWorkflow/bpmn/CallActivitySubProcessPropTest.py | 0.172s | 5 |
| ./tests/SpiffWorkflow/serializer/baseTest.py | 0.169s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/MessageInterruptsTest.py | 0.156s | 4 |
| ./tests/SpiffWorkflow/camunda/ResetTokenParallelMatrixTest.py | 0.144s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/MessageNonInterruptsSpTest.py | 0.128s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/ActionManagementTest.py | 0.121s | 5 |
| ./tests/SpiffWorkflow/docTest.py | 0.087s | 2 |
| ./tests/SpiffWorkflow/camunda/MultiInstanceArrayTest.py | 0.077s | 7 |
| ./tests/SpiffWorkflow/bpmn/BpmnWorkflowSerializerTest.py | 0.065s | 17 |
| ./tests/SpiffWorkflow/specs/WorkflowSpecTest.py | 0.065s | 7 |
| ./tests/SpiffWorkflow/bpmn/events/MessagesTest.py | 0.063s | 2 |
| ./tests/SpiffWorkflow/bpmn/SwimLaneTest.py | 0.058s | 2 |
| ./tests/SpiffWorkflow/bpmn/ExculsiveGatewayNonDefaultPathIntoMultiTest.py | 0.055s | 2 |
| ./tests/SpiffWorkflow/serializer/prettyxmlTest.py | 0.053s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TransactionSubprocssTest.py | 0.052s | 5 |
| ./tests/SpiffWorkflow/bpmn/events/CallActivityMessageTest.py | 0.051s | 2 |
| ./tests/SpiffWorkflow/camunda/MultiInstanceParallelArrayTest.py | 0.042s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/StartMessageEventTest.py | 0.040s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenTest.py | 0.039s | 4 |
| ./tests/SpiffWorkflow/camunda/ClashingNameTest.py | 0.038s | 4 |
| ./tests/SpiffWorkflow/camunda/ResetTokenSubWorkflowTest.py | 0.037s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelWithScriptTest.py | 0.034s | 5 |
| ./tests/SpiffWorkflow/camunda/SubWorkflowTest.py | 0.033s | 3 |
| ./tests/SpiffWorkflow/camunda/ExclusiveGatewayPMITest.py | 0.032s | 4 |
| ./tests/SpiffWorkflow/dmn/BoxDeepCopyTest.py | 0.032s | 3 |
| ./tests/SpiffWorkflow/bpmn/AntiLoopTaskTest.py | 0.031s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenMIParallelTest.py | 0.030s | 2 |
| ./tests/SpiffWorkflow/bpmn/SubWorkflowMultiTest.py | 0.029s | 3 |
| ./tests/SpiffWorkflow/bpmn/PythonScriptEngineTest.py | 0.029s | 13 |
| ./tests/SpiffWorkflow/PatternTest.py | 0.027s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/CancelBoundaryEventTest.py | 0.023s | 3 |
| ./tests/SpiffWorkflow/camunda/DefaultGatewayPMITest.py | 0.023s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelKwargsParameterTest.py | 0.022s | 5 |
| ./tests/SpiffWorkflow/bpmn/ResetSubProcessTest.py | 0.020s | 2 |
| ./tests/SpiffWorkflow/bpmn/NavListParallelGatewayTest.py | 0.020s | 3 |
| ./tests/SpiffWorkflow/bpmn/MultiInstanceTest.py | 0.019s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelDateDecisionTest.py | 0.019s | 5 |
| ./tests/SpiffWorkflow/bpmn/NavListExclusiveGatewayTest.py | 0.018s | 4 |
| ./tests/SpiffWorkflow/bpmn/MultiInstanceParallelCondTest.py | 0.017s | 2 |
| ./tests/SpiffWorkflow/spiff/PrescriptPostscriptTest.py | 0.016s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelBusinessRuleTaskParserTest.py | 0.015s | 3 |
| ./tests/SpiffWorkflow/bpmn/NavLeadFrogTest.py | 0.013s | 2 |
| ./tests/SpiffWorkflow/dmn/DMNDictTest.py | 0.013s | 3 |
| ./tests/SpiffWorkflow/dmn/Dmn20191111VersionTest.py | 0.013s | 4 |
| ./tests/SpiffWorkflow/bpmn/LoopTaskTest.py | 0.012s | 2 |
| ./tests/SpiffWorkflow/camunda/serializer/CamundaExtensionsTest.py | 0.011s | 6 |
| ./tests/SpiffWorkflow/dmn/BpmnDmnParserTest.py | 0.011s | 4 |
| ./tests/SpiffWorkflow/dmn/DMNCustomScriptTest.py | 0.011s | 3 |
| ./tests/SpiffWorkflow/bpmn/SameNameBugTest.py | 0.010s | 2 |
| ./tests/SpiffWorkflow/bpmn/ExternalMessageBoundaryEventTest.py | 0.009s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenParallelTaskCountTest.py | 0.009s | 2 |
| ./tests/SpiffWorkflow/specs/SubWorkflowTest.py | 0.009s | 7 |
| ./tests/SpiffWorkflow/bpmn/FeelExpressionEngineTest.py | 0.008s | 2 |
| ./tests/SpiffWorkflow/bpmn/DataObjectReferenceTest.py | 0.008s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelStringDecisionTest.py | 0.007s | 4 |
| ./tests/SpiffWorkflow/dmn/InvalidBusinessRuleTaskParserTest.py | 0.007s | 2 |
| ./tests/SpiffWorkflow/bpmn/LoopBackNavTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelOrderTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/dmn/NearMissNameTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelBoolDecisionTest.py | 0.006s | 3 |
| ./tests/SpiffWorkflow/dmn/DmnFailVersionTest.py | 0.006s | 4 |
| ./tests/SpiffWorkflow/bpmn/NavListBacktrackTest.py | 0.005s | 2 |
| ./tests/SpiffWorkflow/spiff/SpiffPropertiesTest.py | 0.005s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParserTest.py | 0.004s | 2 |
| ./tests/SpiffWorkflow/bpmn/ClashingName2Test.py | 0.004s | 4 |
| ./tests/SpiffWorkflow/WorkflowTest.py | 0.004s | 2 |
| ./tests/SpiffWorkflow/specs/MergeTest.py | 0.003s | 19 |
| ./tests/SpiffWorkflow/dmn/LongOrDoubleRangeTest.py | 0.003s | 4 |
| ./tests/SpiffWorkflow/dmn/DateDecisionTest.py | 0.003s | 5 |
| ./tests/SpiffWorkflow/PersistSmallWorkflowTest.py | 0.003s | 2 |
| ./tests/SpiffWorkflow/bpmn/NestedProcessesTest.py | 0.002s | 2 |
| ./tests/SpiffWorkflow/TaskTest.py | 0.002s | 2 |
| ./tests/SpiffWorkflow/specs/TransformTest.py | 0.002s | 19 |
| ./tests/SpiffWorkflow/specs/CeleryTest.py | 0.002s | 21 |
| ./tests/SpiffWorkflow/dmn/IntegerDecisionRangeTest.py | 0.002s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelStringIntegerDecisionTest.py | 0.002s | 5 |
| ./tests/SpiffWorkflow/dmn/FeelListDecisionTest.py | 0.002s | 5 |
| ./tests/SpiffWorkflow/camunda/specs/UserTaskSpecTest.py | 0.001s | 9 |
| ./tests/SpiffWorkflow/specs/DeepMergeTest.py | 0.001s | 22 |
| ./tests/SpiffWorkflow/specs/TaskSpecTest.py | 0.001s | 9 |
| ./tests/SpiffWorkflow/specs/JoinTest.py | 0.001s | 18 |
| ./tests/SpiffWorkflow/dmn/DictDecisionTest.py | 0.001s | 2 |
| ./tests/SpiffWorkflow/dmn/LongDoubleComparisonTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/StringDecisionTest.py | 0.001s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelIntegerDecisionComparisonTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/DictDotNotationDecisionWeirdCharactersTest.py | 0.001s | 2 |
| ./tests/SpiffWorkflow/dmn/DictDotNotationDecisionTest.py | 0.001s | 2 |
| ./tests/SpiffWorkflow/dmn/BoolDecisionTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/Dmn20151101VersionTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelNearMissNameTest.py | 0.001s | 3 |


## Improvements Made

1. Changed `make tests` to skip coverage, saves ~11s per run. If you need coverage `make tests-cov` is the same as the old `make tests`.
1. Changed `TaskState` to not be an enum, saves ~4s per run. This is a proxy for a general perf improvement in the library.
1. Reduced sleep times in `ActionManagementTest.py`, saves ~3s per run.

## More Granular Profiling

`cProfile` seems useful for more granular profiling. Using the longest running test (at time of writing) as an example:

```
tests/SpiffWorkflow$ PYTHONPATH=../.. python -m cProfile -s tottime bpmn/events/ActionManagementTest.py 
testRunThroughCancel (__main__.ActionManagementTest) ... ok
testRunThroughCancelAfterApproved (__main__.ActionManagementTest) ... ok
testRunThroughCancelAfterWorkStarted (__main__.ActionManagementTest) ... ok
testRunThroughHappy (__main__.ActionManagementTest) ... ok
testRunThroughOverdue (__main__.ActionManagementTest) ... ok

----------------------------------------------------------------------
Ran 5 tests in 3.090s

OK
         1461151 function calls (1423559 primitive calls) in 3.742 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        4    2.905    0.726    2.905    0.726 {built-in method time.sleep}
    88323    0.087    0.000    0.193    0.000 enum.py:986(__and__)
   184629    0.061    0.000    0.104    0.000 enum.py:359(__call__)
     1455    0.042    0.000    0.042    0.000 util.py:59(<lambda>)
   184616    0.039    0.000    0.040    0.000 enum.py:678(__new__)
5385/2322    0.038    0.000    0.183    0.000 _regex_core.py:426(parse_sequence)
     1909    0.022    0.000    0.454    0.000 regex.py:451(_compile)
    17167    0.022    0.000    0.063    0.000 _regex_core.py:2487(__init__)
       84    0.019    0.000    0.019    0.000 {built-in method builtins.compile}
     4547    0.017    0.000    0.052    0.000 task.py:174(_next)

 ....

```

We can see from the results that 2.9 out of ~3 seconds that the test takes is spent inside `time.sleep`. edit: this has been fixed.

## Musings

### Cross cutting

1. cProfile shows time is spent in the date/time parsers in the PythonScriptEngine. For testing these could be treated like dependencies and stubbed.

### Driver

1. Using `-qb` instead of `-v` for `make tests` saves ~500ms. Won't move the needle now but could be useful at some point.
