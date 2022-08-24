# Unit test times

The times reported on this page reflect snapshots taken at various points 
in time while investigating the duration of the test suite. They are not meant to be methodical, but should help point out areas of improvement.

## Overview

`make tests` used to take ~38 seconds on my machine, which felt long during development. To help shorten dev cycles the original `make tests` was renamed to `make tests-cov` and a new `make tests` was added that did not generate coverage reports. A `make tests-ind` target was added to run each test file individually. `make tests-timing` was added to take the individual test times and generate a sorted report (which is displayed below). Once the longest tests were identified `cProfile` was used to determine where the time was being spent in each file.

This is an ongoing effort, but the current times are:

| Method | Time | Tests Ran |
|----|----|----|
| make tests | 10.598s | 528 |
| make tests-cov | 16.841s | 528 |
| make tests-ind | 1m02.528s | 528 |

## Improvements Made

1. Changed `make tests` to skip coverage, saves ~11s per run. If you need coverage `make tests-cov` is the same as the old `make tests`.
1. Changed `TaskState` to not be an enum, saves ~4s per run. This is a proxy for a general perf improvement in the library.
1. Reduced sleep times in `ActionManagementTest.py`, saves ~3s per run.
1. Reduced sleep times in `TimerCycleStartTest.py`, saves ~2s per run.
1. Reduced sleep times in `TimerCycleTest.py`, saves ~2s per run.
1. Reduced sleep times in `MessageBoundaryEventTest.py`, saves ~1s per run.
1. Reduced sleep times in `TimerDurationBoundaryTest.py`, saves ~1s per run.
1. Reduced sleep times in `TimerDurationBoundaryOnTaskTest.py`, saves ~1s per run.
1. Reduced sleep times in `TimerDateTest.py`, saves ~0.5s per run.
1. Reduced sleep times in `TimerDurationTest.py`, saves ~0.5s per run.
1. Reduced sleep times in `TimerIntermediateTest.py`, saves ~0.5s per run.
1. Split `ParallelTest.py`, saves ~1s per run.

## Timing Per Test File

To generate the table below run `make tests-timing`. This target leverages 
`make tests-ind` so expect to wait at least that long. To copy the output to the clipboard, I use `make tests-timing | xclip -sel clip`.

| Method | Time | Tests Ran |
|----|----|----|
| ./tests/SpiffWorkflow/serializer/jsonTest.py | 0.853s | 2 |
| ./tests/SpiffWorkflow/bpmn/TooManyLoopsTest.py | 0.812s | 4 |
| ./tests/SpiffWorkflow/specs/ExecuteTest.py | 0.506s | 19 |
| ./tests/SpiffWorkflow/bpmn/events/CallActivityEscalationTest.py | 0.501s | 6 |
| ./tests/SpiffWorkflow/bpmn/NITimerDurationBoundaryTest.py | 0.483s | 2 |
| ./tests/SpiffWorkflow/serializer/xmlTest.py | 0.480s | 2 |
| ./tests/SpiffWorkflow/serializer/dictTest.py | 0.397s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelJoinLongTest.py | 0.307s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenNestedParallelTest.py | 0.282s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/MessageBoundaryEventTest.py | 0.276s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelMultipleSplitsAndJoinsTest.py | 0.268s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/MessageNonInterruptTest.py | 0.249s | 6 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationBoundaryOnTaskTest.py | 0.234s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerCycleTest.py | 0.193s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerCycleStartTest.py | 0.184s | 2 |
| ./tests/SpiffWorkflow/bpmn/ApprovalsTest.py | 0.176s | 5 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDateTest.py | 0.175s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/MessageInterruptsTest.py | 0.171s | 4 |
| ./tests/SpiffWorkflow/serializer/baseTest.py | 0.168s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/ActionManagementTest.py | 0.157s | 5 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationBoundaryTest.py | 0.149s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/MessageNonInterruptsSpTest.py | 0.146s | 4 |
| ./tests/SpiffWorkflow/PatternTest.py | 0.146s | 1 |
| ./tests/SpiffWorkflow/camunda/ResetTokenParallelMatrixTest.py | 0.146s | 4 |
| ./tests/SpiffWorkflow/bpmn/ParallelLoopingAfterJoinTest.py | 0.114s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelThroughSameTaskTest.py | 0.096s | 6 |
| ./tests/SpiffWorkflow/bpmn/ParallelJoinLongInclusiveTest.py | 0.090s | 2 |
| ./tests/SpiffWorkflow/docTest.py | 0.087s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationTest.py | 0.081s | 2 |
| ./tests/SpiffWorkflow/camunda/MultiInstanceArrayTest.py | 0.079s | 7 |
| ./tests/SpiffWorkflow/bpmn/BpmnWorkflowSerializerTest.py | 0.073s | 17 |
| ./tests/SpiffWorkflow/bpmn/events/MessagesTest.py | 0.070s | 2 |
| ./tests/SpiffWorkflow/specs/WorkflowSpecTest.py | 0.066s | 7 |
| ./tests/SpiffWorkflow/bpmn/events/MessageInterruptsSpTest.py | 0.064s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelManyThreadsAtSamePointTest.py | 0.062s | 2 |
| ./tests/SpiffWorkflow/bpmn/NIMessageBoundaryTest.py | 0.060s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/CallActivityMessageTest.py | 0.058s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TransactionSubprocssTest.py | 0.058s | 5 |
| ./tests/SpiffWorkflow/serializer/prettyxmlTest.py | 0.053s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/StartMessageEventTest.py | 0.047s | 2 |
| ./tests/SpiffWorkflow/camunda/MultiInstanceParallelArrayTest.py | 0.043s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenTest.py | 0.039s | 4 |
| ./tests/SpiffWorkflow/camunda/ClashingNameTest.py | 0.039s | 4 |
| ./tests/SpiffWorkflow/bpmn/ParallelThenExclusiveTest.py | 0.038s | 6 |
| ./tests/SpiffWorkflow/bpmn/PythonScriptEngineTest.py | 0.038s | 1 |
| ./tests/SpiffWorkflow/bpmn/CallActivityEndEventTest.py | 0.037s | 5 |
| ./tests/SpiffWorkflow/camunda/ResetTokenSubWorkflowTest.py | 0.037s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenMITest.py | 0.035s | 2 |
| ./tests/SpiffWorkflow/camunda/ExclusiveGatewayPMITest.py | 0.033s | 4 |
| ./tests/SpiffWorkflow/camunda/SubWorkflowTest.py | 0.033s | 3 |
| ./tests/SpiffWorkflow/bpmn/SubWorkflowMultiTest.py | 0.032s | 3 |
| ./tests/SpiffWorkflow/dmn/MultiInstanceDMNTest.py | 0.032s | 3 |
| ./tests/SpiffWorkflow/bpmn/MultiInstanceParallelTest.py | 0.031s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenMIParallelTest.py | 0.030s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelFromCamundaTest.py | 0.028s | 2 |
| ./tests/SpiffWorkflow/bpmn/BpmnSerializerTest.py | 0.028s | 13 |
| ./tests/SpiffWorkflow/bpmn/events/MultipleEventsTest.py | 0.027s | 3 |
| ./tests/SpiffWorkflow/bpmn/ParallelMultipleSplitsTest.py | 0.025s | 1 |
| ./tests/SpiffWorkflow/bpmn/ResetSubProcessTest.py | 0.024s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerIntermediateTest.py | 0.024s | 1 |
| ./tests/SpiffWorkflow/camunda/DefaultGatewayPMITest.py | 0.022s | 2 |
| ./tests/SpiffWorkflow/dmn/BusinessRuleTaskParserTest.py | 0.022s | 5 |
| ./tests/SpiffWorkflow/bpmn/ParallelOnePathEndsTest.py | 0.020s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelDateDecisionTest.py | 0.020s | 5 |
| ./tests/SpiffWorkflow/bpmn/IOSpecTest.py | 0.019s | 4 |
| ./tests/SpiffWorkflow/bpmn/CustomScriptTest.py | 0.019s | 3 |
| ./tests/SpiffWorkflow/bpmn/MultiInstanceParallelCondTest.py | 0.018s | 2 |
| ./tests/SpiffWorkflow/bpmn/MultiInstanceTest.py | 0.018s | 3 |
| ./tests/SpiffWorkflow/bpmn/NestedProcessesTest.py | 0.017s | 1 |
| ./tests/SpiffWorkflow/spiff/PrescriptPostscriptTest.py | 0.016s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelBusinessRuleTaskParserTest.py | 0.015s | 3 |
| ./tests/SpiffWorkflow/dmn/DMNDictTest.py | 0.014s | 3 |
| ./tests/SpiffWorkflow/bpmn/CallActivitySubProcessPropTest.py | 0.013s | 1 |
| ./tests/SpiffWorkflow/bpmn/NavLeadFrogTest.py | 0.013s | 2 |
| ./tests/SpiffWorkflow/bpmn/LoopTaskTest.py | 0.012s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelLongOrDoubleRangeTest.py | 0.012s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelIntegerDecisionRangeTest.py | 0.011s | 4 |
| ./tests/SpiffWorkflow/dmn/DMNCustomScriptTest.py | 0.011s | 3 |
| ./tests/SpiffWorkflow/bpmn/SameNameBugTest.py | 0.010s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenParallelTaskCountTest.py | 0.010s | 2 |
| ./tests/SpiffWorkflow/camunda/serializer/UserTaskParserTest.py | 0.010s | 6 |
| ./tests/SpiffWorkflow/bpmn/FeelExpressionEngineTest.py | 0.009s | 2 |
| ./tests/SpiffWorkflow/bpmn/ExternalMessageBoundaryEventTest.py | 0.009s | 2 |
| ./tests/SpiffWorkflow/bpmn/NavListParallelGatewayTest.py | 0.009s | 1 |
| ./tests/SpiffWorkflow/specs/SubWorkflowTest.py | 0.009s | 7 |
| ./tests/SpiffWorkflow/bpmn/DataObjectReferenceTest.py | 0.008s | 3 |
| ./tests/SpiffWorkflow/bpmn/ExclusiveGatewayIntoMultiInstanceTest.py | 0.008s | 2 |
| ./tests/SpiffWorkflow/bpmn/SwimLaneTest.py | 0.007s | 1 |
| ./tests/SpiffWorkflow/dmn/FeelStringDecisionTest.py | 0.007s | 4 |
| ./tests/SpiffWorkflow/dmn/InvalidBusinessRuleTaskParserTest.py | 0.007s | 2 |
| ./tests/SpiffWorkflow/bpmn/LoopBackNavTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelDictDecisionTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelBoolDecisionTest.py | 0.006s | 3 |
| ./tests/SpiffWorkflow/dmn/DmnFailVersionTest.py | 0.006s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelListDecisionTest.py | 0.006s | 1 |
| ./tests/SpiffWorkflow/bpmn/ScriptTest.py | 0.005s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParserTest.py | 0.005s | 2 |
| ./tests/SpiffWorkflow/bpmn/ExculsiveGatewayNonDefaultPathIntoMultiTest.py | 0.005s | 1 |
| ./tests/SpiffWorkflow/bpmn/ParallelOrderTest.py | 0.005s | 1 |
| ./tests/SpiffWorkflow/spiff/SpiffPropertiesTest.py | 0.005s | 2 |
| ./tests/SpiffWorkflow/bpmn/NavListExclusiveGatewayTest.py | 0.004s | 1 |
| ./tests/SpiffWorkflow/bpmn/ParallelWithScriptTest.py | 0.004s | 1 |
| ./tests/SpiffWorkflow/bpmn/NavListExclusiveGatewayTwiceTest.py | 0.004s | 1 |
| ./tests/SpiffWorkflow/bpmn/InvalidWorkflowsTest.py | 0.004s | 4 |
| ./tests/SpiffWorkflow/bpmn/NavDoubleGatewayTest.py | 0.004s | 1 |
| ./tests/SpiffWorkflow/WorkflowTest.py | 0.004s | 2 |
| ./tests/SpiffWorkflow/bpmn/NavListBacktrackTest.py | 0.003s | 1 |
| ./tests/SpiffWorkflow/bpmn/ExclusiveGatewayNoDefaultTest.py | 0.003s | 1 |
| ./tests/SpiffWorkflow/TaskTest.py | 0.003s | 2 |
| ./tests/SpiffWorkflow/camunda/serializer/CamundaExtensionsTest.py | 0.003s | 1 |
| ./tests/SpiffWorkflow/specs/MergeTest.py | 0.003s | 19 |
| ./tests/SpiffWorkflow/dmn/LongOrDoubleRangeTest.py | 0.003s | 4 |
| ./tests/SpiffWorkflow/dmn/DateDecisionTest.py | 0.003s | 5 |
| ./tests/SpiffWorkflow/PersistSmallWorkflowTest.py | 0.003s | 2 |
| ./tests/SpiffWorkflow/bpmn/InvalidProcessIDTest.py | 0.002s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/CancelBoundaryEventTest.py | 0.002s | 1 |
| ./tests/SpiffWorkflow/bpmn/AntiLoopTaskTest.py | 0.002s | 1 |
| ./tests/SpiffWorkflow/specs/TransformTest.py | 0.002s | 19 |
| ./tests/SpiffWorkflow/specs/CeleryTest.py | 0.002s | 21 |
| ./tests/SpiffWorkflow/dmn/IntegerDecisionRangeTest.py | 0.002s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelStringIntegerDecisionTest.py | 0.002s | 5 |
| ./tests/SpiffWorkflow/dmn/StringIntegerDecisionTest.py | 0.002s | 5 |
| ./tests/SpiffWorkflow/bpmn/ClashingName2Test.py | 0.001s | 1 |
| ./tests/SpiffWorkflow/camunda/specs/UserTaskSpecTest.py | 0.001s | 9 |
| ./tests/SpiffWorkflow/specs/DeepMergeTest.py | 0.001s | 22 |
| ./tests/SpiffWorkflow/specs/TaskSpecTest.py | 0.001s | 9 |
| ./tests/SpiffWorkflow/specs/JoinTest.py | 0.001s | 18 |
| ./tests/SpiffWorkflow/dmn/DictDecisionTest.py | 0.001s | 2 |
| ./tests/SpiffWorkflow/dmn/LongDoubleComparisonTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/StringDecisionTest.py | 0.001s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelIntegerDecisionComparisonTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/DictDotNotationDecisionWeirdCharactersTest.py | 0.001s | 1 |
| ./tests/SpiffWorkflow/dmn/FeelDictDotNotationDecisionTest.py | 0.001s | 2 |
| ./tests/SpiffWorkflow/dmn/NearMissNameTest.py | 0.001s | 1 |
| ./tests/SpiffWorkflow/dmn/InvalidBusinessRuleNameErrorTest.py | 0.001s | 1 |
| ./tests/SpiffWorkflow/dmn/DictDotNotationDecisionTest.py | 0.001s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelKwargsParameterTest.py | 0.001s | 1 |
| ./tests/SpiffWorkflow/dmn/BoolDecisionTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/ListDecisionTest.py | 0.001s | 1 |
| ./tests/SpiffWorkflow/dmn/FeelLongDoubleComparisonTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelNearMissNameTest.py | 0.001s | 1 |
| ./tests/SpiffWorkflow/dmn/IntegerDecisionComparisonTest.py | 0.001s | 3 |
| ./tests/SpiffWorkflow/camunda/serializer/CamundaParserTest.py | 0.000s | 1 |
| ./tests/SpiffWorkflow/dmn/Dmn20191111VersionTest.py | 0.000s | 1 |
| ./tests/SpiffWorkflow/dmn/BpmnDmnParserTest.py | 0.000s | 1 |
| ./tests/SpiffWorkflow/dmn/Dmn20151101VersionTest.py | 0.000s | 1 |
| ./tests/SpiffWorkflow/dmn/BoxDeepCopyTest.py | 0.000s | 1 |

## Musings

### More Granular Profiling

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

### Cross cutting

1. cProfile shows time is spent in the date/time parsers in the PythonScriptEngine. For testing these could be treated like dependencies and stubbed.

### Driver

1. Using `-qb` instead of `-v` for `make tests` saves ~500ms. Won't move the needle now but could be useful at some point.
