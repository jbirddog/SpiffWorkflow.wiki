# Unit test times

The times reported on this page reflect snapshots taken at various points 
in time while investigating the duration of the test suite. They are not meant to be methodical, but should help point out areas of improvement.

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
| ./tests/SpiffWorkflow/bpmn/events/ActionManagementTest.py | 3.023s | 5 |
| ./tests/SpiffWorkflow/bpmn/ParallelTest.py | 2.837s | 32 |
| ./tests/SpiffWorkflow/bpmn/events/TimerCycleStartTest.py | 2.269s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerCycleTest.py | 2.177s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/MessageBoundaryEventTest.py | 1.633s | 2 |
| ./tests/SpiffWorkflow/serializer/jsonTest.py | 1.257s | 3 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationBoundaryTest.py | 1.144s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationBoundaryOnTaskTest.py | 1.035s | 2 |
| ./tests/SpiffWorkflow/bpmn/TooManyLoopsTest.py | 0.988s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/TimerIntermediateTest.py | 0.806s | 6 |
| ./tests/SpiffWorkflow/serializer/xmlTest.py | 0.713s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDateTest.py | 0.710s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TimerDurationTest.py | 0.651s | 2 |
| ./tests/SpiffWorkflow/serializer/dictTest.py | 0.583s | 2 |
| ./tests/SpiffWorkflow/bpmn/NITimerDurationBoundaryTest.py | 0.520s | 2 |
| ./tests/SpiffWorkflow/specs/ExecuteTest.py | 0.507s | 19 |
| ./tests/SpiffWorkflow/camunda/ResetTokenNestedParallelTest.py | 0.414s | 4 |
| ./tests/SpiffWorkflow/serializer/baseTest.py | 0.333s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/MessageNonInterruptTest.py | 0.285s | 6 |
| ./tests/SpiffWorkflow/bpmn/CallActivitySubProcessPropTest.py | 0.257s | 5 |
| ./tests/SpiffWorkflow/camunda/ResetTokenParallelMatrixTest.py | 0.224s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/MessageInterruptsTest.py | 0.180s | 4 |
| ./tests/SpiffWorkflow/bpmn/events/MessageNonInterruptsSpTest.py | 0.162s | 4 |
| ./tests/SpiffWorkflow/specs/WorkflowSpecTest.py | 0.139s | 7 |
| ./tests/SpiffWorkflow/camunda/MultiInstanceArrayTest.py | 0.102s | 7 |
| ./tests/SpiffWorkflow/bpmn/SwimLaneTest.py | 0.099s | 2 |
| ./tests/SpiffWorkflow/docTest.py | 0.085s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/CallActivityMessageTest.py | 0.084s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/TransactionSubprocssTest.py | 0.077s | 5 |
| ./tests/SpiffWorkflow/bpmn/BpmnWorkflowSerializerTest.py | 0.076s | 17 |
| ./tests/SpiffWorkflow/bpmn/events/MessagesTest.py | 0.072s | 2 |
| ./tests/SpiffWorkflow/bpmn/ExculsiveGatewayNonDefaultPathIntoMultiTest.py | 0.068s | 2 |
| ./tests/SpiffWorkflow/bpmn/events/StartMessageEventTest.py | 0.065s | 2 |
| ./tests/SpiffWorkflow/camunda/MultiInstanceParallelArrayTest.py | 0.059s | 2 |
| ./tests/SpiffWorkflow/bpmn/SubWorkflowMultiTest.py | 0.058s | 3 |
| ./tests/SpiffWorkflow/camunda/ResetTokenSubWorkflowTest.py | 0.056s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenTest.py | 0.054s | 4 |
| ./tests/SpiffWorkflow/camunda/ClashingNameTest.py | 0.054s | 4 |
| ./tests/SpiffWorkflow/serializer/prettyxmlTest.py | 0.054s | 2 |
| ./tests/SpiffWorkflow/camunda/SubWorkflowTest.py | 0.048s | 3 |
| ./tests/SpiffWorkflow/bpmn/ParallelWithScriptTest.py | 0.047s | 5 |
| ./tests/SpiffWorkflow/bpmn/AntiLoopTaskTest.py | 0.047s | 2 |
| ./tests/SpiffWorkflow/camunda/ResetTokenMIParallelTest.py | 0.045s | 2 |
| ./tests/SpiffWorkflow/camunda/ExclusiveGatewayPMITest.py | 0.045s | 4 |
| ./tests/SpiffWorkflow/dmn/BoxDeepCopyTest.py | 0.041s | 3 |
| ./tests/SpiffWorkflow/PatternTest.py | 0.036s | 2 |
| ./tests/SpiffWorkflow/bpmn/PythonScriptEngineTest.py | 0.034s | 13 |
| ./tests/SpiffWorkflow/bpmn/events/CancelBoundaryEventTest.py | 0.033s | 3 |
| ./tests/SpiffWorkflow/bpmn/ResetSubProcessTest.py | 0.031s | 2 |
| ./tests/SpiffWorkflow/camunda/DefaultGatewayPMITest.py | 0.031s | 2 |
| ./tests/SpiffWorkflow/bpmn/NavListParallelGatewayTest.py | 0.029s | 3 |
| ./tests/SpiffWorkflow/bpmn/NavListExclusiveGatewayTest.py | 0.028s | 4 |
| ./tests/SpiffWorkflow/bpmn/MultiInstanceTest.py | 0.028s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelKwargsParameterTest.py | 0.028s | 5 |
| ./tests/SpiffWorkflow/bpmn/MultiInstanceParallelCondTest.py | 0.024s | 2 |
| ./tests/SpiffWorkflow/spiff/PrescriptPostscriptTest.py | 0.023s | 4 |
| ./tests/SpiffWorkflow/dmn/FeelDateDecisionTest.py | 0.019s | 5 |
| ./tests/SpiffWorkflow/bpmn/LoopTaskTest.py | 0.018s | 2 |
| ./tests/SpiffWorkflow/dmn/DMNDictTest.py | 0.018s | 3 |
| ./tests/SpiffWorkflow/dmn/FeelBusinessRuleTaskParserTest.py | 0.018s | 3 |
| ./tests/SpiffWorkflow/specs/SubWorkflowTest.py | 0.017s | 7 |
| ./tests/SpiffWorkflow/bpmn/NavLeadFrogTest.py | 0.016s | 2 |
| ./tests/SpiffWorkflow/dmn/DMNCustomScriptTest.py | 0.015s | 3 |
| ./tests/SpiffWorkflow/bpmn/ExternalMessageBoundaryEventTest.py | 0.014s | 2 |
| ./tests/SpiffWorkflow/dmn/Dmn20191111VersionTest.py | 0.013s | 4 |
| ./tests/SpiffWorkflow/camunda/ResetTokenParallelTaskCountTest.py | 0.012s | 2 |
| ./tests/SpiffWorkflow/bpmn/SameNameBugTest.py | 0.011s | 2 |
| ./tests/SpiffWorkflow/dmn/BpmnDmnParserTest.py | 0.011s | 4 |
| ./tests/SpiffWorkflow/bpmn/DataObjectReferenceTest.py | 0.010s | 3 |
| ./tests/SpiffWorkflow/bpmn/LoopBackNavTest.py | 0.010s | 2 |
| ./tests/SpiffWorkflow/camunda/serializer/CamundaExtensionsTest.py | 0.010s | 6 |
| ./tests/SpiffWorkflow/bpmn/FeelExpressionEngineTest.py | 0.008s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParallelOrderTest.py | 0.008s | 2 |
| ./tests/SpiffWorkflow/dmn/InvalidBusinessRuleTaskParserTest.py | 0.008s | 2 |
| PYTHONPATH=../.. find . -name "*Test.py | 0.007s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelStringDecisionTest.py | 0.007s | 4 |
| ./tests/SpiffWorkflow/spiff/SpiffPropertiesTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/specs/MergeTest.py | 0.006s | 19 |
| ./tests/SpiffWorkflow/dmn/NearMissNameTest.py | 0.006s | 2 |
| ./tests/SpiffWorkflow/dmn/FeelBoolDecisionTest.py | 0.006s | 3 |
| ./tests/SpiffWorkflow/dmn/DmnFailVersionTest.py | 0.006s | 4 |
| ./tests/SpiffWorkflow/WorkflowTest.py | 0.005s | 2 |
| ./tests/SpiffWorkflow/PersistSmallWorkflowTest.py | 0.005s | 2 |
| ./tests/SpiffWorkflow/bpmn/ParserTest.py | 0.004s | 2 |
| ./tests/SpiffWorkflow/bpmn/ClashingName2Test.py | 0.004s | 4 |
| ./tests/SpiffWorkflow/specs/TransformTest.py | 0.003s | 19 |
| ./tests/SpiffWorkflow/dmn/LongOrDoubleRangeTest.py | 0.003s | 4 |
| ./tests/SpiffWorkflow/dmn/DateDecisionTest.py | 0.003s | 5 |
| ./tests/SpiffWorkflow/bpmn/NestedProcessesTest.py | 0.002s | 2 |
| ./tests/SpiffWorkflow/TaskTest.py | 0.002s | 2 |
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

We can see from the results that 2.9 out of ~3 seconds that the test takes is spent inside `time.sleep`.

## Improvements Made

1. Changed `make tests` to skip coverage, saves ~11 seconds per run. If you need coverage `make tests-cov` is the same as the old `make tests`.

## Musings

### Cross cutting

1. cProfile shows time is spent in the date/time parsers in the PythonScriptEngine. For testing these could be treated like dependencies and stubbed.
1. cProfile shows time is spent in the TaskState enum. Can the states just be uints?

### Driver

1. Using `-qb` instead of `-v` for `make tests` saves ~500ms. Won't move the needle now but could be useful at some point.
