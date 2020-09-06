Test status of [Zircon unit tests](https://fuchsia.dev/fuchsia-src/development/testing/testing).

Fuchsia source version: 2020-06-30.

Test files are in `/boot/test/core` directory.

Now all test results are collected on QEMU. There may be some problems on real PC.

| Lable | Description |
|-------|-------------|
| ✅    | 已经完成        |
| ⚠️   | 部分完成        |
| ❌    | 完全没有完成      |
| -     | 没有变化        |
| New！  | 新增          |
| ❗    | 退步、着重注意     |

<div style="clear:both"></div>

<div style="float:left;">

### 暑假前 core test 情况 

| Test                         | Status  | 
|------------------------------|---------|
| Bti                          | ⚠️ 7/9 | 
| BadAccessTest                | ⚠️  0/6 | 
| ConditionalVariableTest      | ✅ 3/3  |
| C11MutexTest                 | ✅ 5/5  | 
| C11ThreadTest                | ✅ 6/6  | 
| ChannelInternalTest          | ✅ 2/2  | 
| ChannelTest                  | ✅ 38/38 | 
| ChannelWriteEtcTest          | ✅ 27/27 | 
| CppThreadTest                | ✅ 1/1  | 
| CpuMaskProfile               | ❌ 0/2  | New!     |
| ClockTest                    | ✅ 2/2  | -        |
| DefaultExceptionHandlerTest  | ❌ 0/2  | New!     |
| DebugLogTest                 | ✅ 1/1  | New!     |
| ProcessDebugUtilsTest        | ✅ 1/1  | -        |
| ProcessDebugTest             | ✅ 4/4  | -        |
| ExceptionTest                | ⚠️ 42/48 | -        |
| ExecutableTlsTest            | ✅ 12/12 | -        |
| EventPairTest                | ✅ 8/8  | -        |
| FifoTest                     | ✅ 9/9  | -        |
| FPUTest                      | ✅ 1/1  | -        |
| FutexTest                    | ✅ 14/14 | -        |
| HandleCloseTest              | ⚠️ 2/3 | -        |
| HandleDup                    | ✅ 4/4  | -        |
| HandleInfoTest               | ✅ 4/4  | -        |
| HandleTransferTest           | ✅ 2/2  | -        |
| HandleWaitTest               | ✅ 2/2  | -        |
| InterruptTest                | ⚠️ 6/8 | ⚠️ 6/7   |
| JobTest                      | ⚠️ 8/26 | -        |
| MemoryMappingTest            | ⚠️ 5/8 | -        | - |
| MsiTest                      | ✅ 3/3  | New!     |
| ObjectChildTest              | ✅ 1/1  | -        |
| ObjectGetInfoTest            | ✅ 4/4  | -        |
| JobGetInfoTest               | ⚠️ 24/39 | -        |
| ProcessGetInfoTest           | ⚠️ 24/69 ❗| 
| TaskGetInfoTest              | ⚠️ 12/14 | 
| ThreadGetInfoTest            | ⚠️ 28/41 | 
| VmarGetInfoTest              | ⚠️ 19/21 | -        |
| ObjectWaitOneTest            | ✅ 6/6  | 
| ObjectWaitManyTest           | ✅ 5/5  | 
| Pager                        | ❌ 0/92 | 
| ProcessDebugVDSO             | ❌ 0/1  | New!     |
| PortTest                     | ⚠️ 13/18 | -        |
| PortStressTest               | ⚠️ 1/3 | -        |
| ProcessTest                  | ⚠️ 11/26 | -        |
| SchedulerProfileTest         | ❌ 0/14 | -        |
| ProfileTest                  | ❌ 0/14 | New!     |
| Pthread                      | ✅ 6/6  | -        |
| PThreadBarrierTest           | ✅ 3/3  | -        |
| PthreadTls                   | ✅ 1/1  | -        |
| Resource                     | ❌ 0/11 | -        |
| SocketTest                   | ⚠️ 24/26 | -        |
| StackTest                    | ✅ 2/2  | -        |
| StreamTestCase               | ✅ 11/11 | -        |
| SyncCompletionTest           | ✅ 11/11 | -        |
| SyncCondition                | ✅ 2/2  | 
| SyncMutex                    | ✅ 3/3  | 
| SystemEvent                  | ❌ 0/9  | 
| Threads                      | ⚠️ 16/41 | 
| Thread                       | ✅  1/1 | 
| TicksTest                    | ✅ 1/1  | 
| Vmar                         | ⚠️ 10/35 | 
| VmoCloneTestCase             | ✅ 6/6  | 
| VmoClone2TestCase            | ⚠️ 36/39 | 
| VmoCloneDisjointClonesTests  | ✅ 2/2  | 
| VmoCloneResizeTests          | ✅ 2/2  | 
| ProgressiveCloneDiscardTests | ✅ 2/2  | 
| VmoSignalTestCase            | ✅ 3/3  | 
| VmoSliceTestCase             | ⚠️ 15/16 | 
| VmoZeroTestCase              | ✅ 15/15 | 
| VmoTestCase                  | ⚠️ 13/29 | 
| VersionTest                  | ✅ 4/4  |

</div>

<div style="float:left;padding:1%">
</div>

<div style="float:left;">

### 暑假后 core test 情况


| Test                         | Status  | 
|------------------------------|---------|
| Bti                          | ✅ 6/6 | 
| BadAccessTest                | - | 
| ConditionalVariableTest      | ✅ 3/3  |
| C11MutexTest                 | ✅ 5/5  | 
| C11ThreadTest                | ✅ 6/6  | 
| ChannelInternalTest          | ✅ 2/2  | 
| ChannelTest                  | ✅ 38/38 | 
| ChannelWriteEtcTest          | ✅ 27/27 | 
| CppThreadTest                | ✅ 1/1  | 
| CpuMaskProfile               | -  | 
| ClockTest                    | ✅ 2/2  | 
| DefaultExceptionHandlerTest  | ⚠️ 1/2  | 
| DebugLogTest                 | ✅ 1/1  |
| ProcessDebugUtilsTest        | ✅ 1/1  | -        |
| ProcessDebugTest             | ✅ 4/4  | -        |
| ExceptionTest                | - |
| ExecutableTlsTest            | ✅ 12/12 | -        |
| EventPairTest                | ✅ 8/8  | -        |
| FifoTest                     | ✅ 9/9  | -        |
| FPUTest                      | ✅ 1/1  | -        |
| FutexTest                    | ✅ 14/14 | -        |
| HandleCloseTest              | ⚠️ 2/3 | -        |
| HandleDup                    | ✅ 4/4  | -        |
| HandleInfoTest               | ✅ 4/4  | -        |
| HandleTransferTest           | ✅ 2/2  | -        |
| HandleWaitTest               | ✅ 2/2  | 
| InterruptTest                | ⚠️ 6/8 | 
| JobTest                      | - | 
| MemoryMappingTest            | ⚠️ 5/8 | 
| MsiTest                      | ✅ 3/3  |
| ObjectChildTest              | ✅ 1/1  | -        |
| ObjectGetInfoTest            | ✅ 4/4  | -        |
| JobGetInfoTest               | ⚠️ 24/37 | -        |
| ProcessGetInfoTest           | ⚠️ 24/69| 
| TaskGetInfoTest              | ⚠️ 12/14 | 
| ThreadGetInfoTest            | ⚠️ 29/41 | 
| VmarGetInfoTest              | ⚠️ 19/21 |
| ObjectWaitOneTest            | ✅ 6/6  | 
| ObjectWaitManyTest           | ✅ 5/5  | 
| Pager                        | ❌ 0/92 | 
| ProcessDebugVDSO             | -  | 
| PortTest                     | ⚠️ 13/16 |
| PortStressTest               | ⚠️ 1/3 | 
| ProcessTest                  | ⚠️ 11/27 |
| SchedulerProfileTest         | - |
| ProfileTest                  | - |
| Pthread                      | - | 
| PThreadBarrierTest           | ✅ 3/3  | 
| PthreadTls                   | ✅ 1/1  | 
| Resource                     | - |
| SocketTest                   | ⚠️ 24/26 |
| StackTest                    | ✅ 2/2  |
| StreamTestCase               | ✅ 11/11 | 
| SyncCompletionTest           | ✅ 11/11 | -        |
| SyncCondition                | ✅ 2/2  | -        |
| SyncMutex                    | ✅ 3/3  | -        |
| SystemEvent                  | -  | -        |
| Threads                      | ⚠️ 18/34 |
| Thread                       | ✅  1/1 | New!     |
| TicksTest                    | ✅ 1/1  | -        |
| Vmar                         | ⚠️ 12/29 | 
| VmoCloneTestCase             | ✅ 6/6  | 
| VmoClone2TestCase            | ⚠️ 36/39 | 
| VmoCloneDisjointClonesTests  | ✅ 2/2  | -        |
| VmoCloneResizeTests          | ✅ 2/2  | ⚠️ 2/2   |
| ProgressiveCloneDiscardTests | ✅ 2/2  | -        |
| VmoSignalTestCase            | ✅ 3/3  | -        |
| VmoSliceTestCase             | ⚠️ 15/16 |
| VmoZeroTestCase              | ✅ 15/15 |
| VmoTestCase                  | ⚠️ 14/21 |
| VersionTest                  | -  |

</div>

<div style="float:left;padding:1%">
</div>

<div style="float:left;">

### Time info 

| count | name | time |
|--|--|--|
| 3 | ConditionalVariableTest | 16 ms total |
| 5 | C11MutexTest | 4750 ms total |
| 6 | C11ThreadTest | 628 ms total |
| 1 | CppThreadTest | 1 ms total |
| 2 | ChannelInternalTest | 5 ms total |
| 38 | ChannelTest | 369 ms total |
| 27 | ChannelWriteEtcTest | 32 ms total |
| 2 | ClockTest | 769 ms total |
| 12 | ExecutableTlsTest | 199 ms total |
| 8 | EventPairTest | 4 ms total |
| 9 | FifoTest | 7 ms total |
| 1 | FPUTest | 6 ms total |
| 14 | FutexTest | 2904 ms total |
| 2 | HandleCloseTest | 6 ms total |
| 4 | HandleDup | 9 ms total |
| 4 | HandleInfoTest | 13 ms total |
| 2 | HandleTransferTest | 16 ms total |
| 2 | HandleWaitTest | 30 ms total |
| 8 | MemoryMappingTest | 20 ms total |
| 1 | ObjectChildTest | 1 ms total |
| 4 | ObjectGetInfoTest | 4 ms total |
| 37 | JobGetInfoTest | 59 ms total |
| 69 | ProcessGetInfoTest | 195 ms total |
| 14 | TaskGetInfoTest | 25 ms total |
| 41 | ThreadGetInfoTest | 56 ms total |
| 21 | VmarGetInfoTest | 16 ms total |
| 6 | ObjectWaitOneTest | 25 ms total |
| 5 | ObjectWaitManyTest | 6 ms total |
| 92 | Pager | 182 ms total |
| 16 | PortTest | 242 ms total |
| 1 | PortStressTest | 140 ms total |
| 27 | ProcessTest | 2564 ms total |
| 1 | ProcessDebugUtilsTest | 0 ms total |
| 4 | ProcessDebugTest | 3 ms total |
| 2 | PThreadBarrierTest | 248 ms total |
| 1 | PthreadTls | 3677 ms total |
| 26 | SocketTest | 275 ms total |
| 2 | StackTest | 61 ms total |
| 11 | StreamTestCase | 140 ms total |
| 11 | SyncCompletionTest | 1997 ms total |
| 2 | SyncCondition | 367 ms total |
| 3 | SyncMutex | 12197 ms total |
| 34 | Threads | 2728 ms total |
| 1 | Thread | 60 ms total |
| 1 | TicksTest | 0 ms total |
| 29 | Vmar | 895 ms total |
| 6 | VmoCloneTestCase | 1039 ms total |
| 38 | VmoClone2TestCase | 413 ms total |
| 2 | VmoCloneDisjointClonesTests | 63 ms total |
| 2 | VmoCloneResizeTests | 1 ms total |
| 2 | ProgressiveCloneDiscardTests | 3 ms total |
| 3 | VmoSignalTestCase | 64 ms total |
| 16 | VmoSliceTestCase | 136 ms total |
| 15 | VmoZeroTestCase | 72 ms total |
| 1 | VmoZeroTestcase | 0 ms total |
| 21 | VmoTestCase | 1782 ms total |
| 7 | Bti | 68 ms total |
| 2 | DefaultExceptionHandlerTest | 246 ms total |
| 1 | DebugLogTest | 1 ms total |
| 6 | InterruptTest | 121 ms total |
| 3 | MsiTest | 1 ms total |

</div>

<div style="clear:both"></div>

-----------------------------------------------------
Now ,there is a not working well test case name list.  

Waiting for passed.

Note: '*' is a wildcard which mean more than one test case.

This list and doc can be updated if you complete the zcore code to pass any of the following tests.

```txt
-Bti.NoDelayedUnpin
-ProcessDebugTest.*
-ProcessDebugVDSO.*
-HandleCloseTest.ManyDuplicateTest*
-JobTest.*
-JobGetInfoTest.InfoJobProcessesPartiallyUnmappedBufferIsInvalidArgs
-JobGetInfoTest.InfoJobChildrenPartiallyUnmappedBufferIsInvalidArgs
-PortTest.AsyncWaitInvalidOption
-PortTest.Timestamp
-PortTest.QueueTooMany
-PortStressTest.*
-ProcessTest.Kill*
-ProcessTest.ProcessWaitAsyncCancelSelf
-Pthread.*
-PThreadBarrierTest.SingleThreadWinsBarrierObjectResetsBetweenIterations
-SyncMutex.NoRecursion
-Threads.ThreadStartWithZeroInstructionPointer
-Threads.SuspendMultiple
-Threads.Reading*State
-Threads.WriteReadDebugRegisterState
-Threads.DebugRegistersValidation
-Vmar.*
-VmoClone2TestCase.PinClonePages
-VmoClone2TestCase.ContiguousVmo*
-VmoCloneResizeTests.ContiguousVmoResize*
-VmoTestCase.ReadOnlyMap
-VmoTestCase.NoPermMap
-VmoTestCase.NoPermProtect
-VmoTestCase.Commit
-VmoTestCase.CacheOp
-VmoTestCase.ResizeHazard
-VmoTestCase.Cache*
-VersionTest.*
-BadAccessTest.*
-DefaultExceptionHandlerTest.*
-InterruptTest.BindTriggeredIrqToPort
-InterruptTest.WaitThreadFunctionsAfterSuspendResume
-*Profile*
-SystemEvent.*
-Resource.*
```

## All Test Case

### Bti
```
Bti.Create
Bti.Pin
Bti.PinContiguous
Bti.PinContigFlag
Bti.Resize
Bti.Clone
Bti.GetInfoTest
Bti.NoDelayedUnpin
Bti.DecommitRace
```
-----------------
### BadAccessTest
```
BadAccessTest.InvalidMappedAddressFails
BadAccessTest.KernelMappedAddressChannelWriteFails
BadAccessTest.NormalMappedAddressChannelWriteSucceeds
BadAccessTest.SyscallNumTest
BadAccessTest.PciCfgPioRwChannelReadHandle
BadAccessTest.ChannelReadHandle
```

-----------------
### ConditionalVariableTest
```
ConditionalVariableTest.BroadcastSignalThreadWait
ConditionalVariableTest.SignalThreadWait
ConditionalVariableTest.ConditionalVariablesTimeout
```

-----------------
### C11MutexTest
```
C11MutexTest.MultiThreadedContention
C11MutexTest.TryMutexMultiThreadedContention
C11MutexTest.InitalizeLocalMutex
C11MutexTest.StaticInitalizerSameBytesAsAuto
C11MutexTest.TimeoutElapsed
```

-----------------
### C11ThreadTest
```
C11ThreadTest.ThreadLocalErrno
C11ThreadTest.NullNameThreadShouldSucceed
C11ThreadTest.CreateAndVerifyThreadHandle
C11ThreadTest.DetachedThreadKeepsRunning
C11ThreadTest.LongNameSucceeds
C11ThreadTest.SelfDetachAndFree
```

-----------------
### ChannelTest
```
ChannelInternalTest.CallFinishWithoutPreviouslyCallingCallReturnsBadState
ChannelInternalTest.TransferChannelWithPendingCallInSourceProcess
ChannelTest.CreateIsOkAndEndpointsAreRelated
ChannelTest.IsWriteableByDefault
ChannelTest.WriteToEndpointCausesOtherToBecomeReadable
ChannelTest.WriteConsumesAllHandles
ChannelTest.WaitManyIsSignaledOnAnyElementWrite
ChannelTest.WaitManyIsSignaledForBothWrites
ChannelTest.ReadWhenEmptyReturnsShouldWait
ChannelTest.ReadWhenEmptyAndClosedReturnsPeerClosed
ChannelTest.ReadRemainingMessagesWhenPeerIsClosed
ChannelTest.CloseSignalsPeerClosed
ChannelTest.CloseClearsSignalsWriteable
ChannelTest.CloseSignalsPeerReturnsPeerClosed
ChannelTest.OnFlightHandlesSignalledWhenPeerIsClosed
ChannelTest.WriteNonTransferableHandleReturnsAccessDeniedAndClosesHandle
ChannelTest.WriteRepeatedHandlesReturnsBadHandlesAndClosesHandle
ChannelTest.ConcurrentReadsConsumeUniqueElements
ChannelTest.ReadMayDiscardWithNullBuffersReturnsBufferTooSmall
ChannelTest.ReadMayDiscardWithNullBufferDiscardsDataReturnsBufferTooSmall
ChannelTest.ReadMayDiscardWithNullBufferDiscardHandlesReturnsBufferTooSmall
ChannelTest.ReadMayDiscardWithZeroSizeBuffersDiscardHandlesAndDataReturnsBufferTooSmall
ChannelTest.ReadMayDiscardWithSmallerBufferDiscardHandlesAndDateReturnsBufferTooSmall
ChannelTest.CallWrittenBytesSmallerThanZxTxIdReturnsInvalidArgs
ChannelTest.CallResponseBiggerThanRdNumBytesReturnsBufferTooSmall
ChannelTest.CallResponseBiggerThanRdNumHandlesReturnsBufferTooSmall
ChannelTest.CallBytesFitIsOk
ChannelTest.CallHandlesFitIsOk
ChannelTest.CallHandleAndBytesFitsIsOk
ChannelTest.CallNullptrNumBytesIsInvalidArgs
ChannelTest.CallNullptrNumHandlesInvalidArgs
ChannelTest.CallPendingTransactionsUseDifferentIds
ChannelTest.CallDeadlineExceededReturnsTimedOut
ChannelTest.CallConsumesHandlesOnSuccess
ChannelTest.CallConsumesHandlesOnError
ChannelTest.CallNotifiedOnPeerClosed
ChannelTest.NestingIsOk
ChannelTest.WriteSelfHandleReturnsNotSupported
ChannelTest.ReadEtcHandleInfoValidation
ChannelTest.ReadAndWriteWithMultipleSizes
```

-----------------
### ChannelWriteEtcTest
```
ChannelWriteEtcTest.MultipleHandlesSomeInvalidResultsReportedCorrectly
ChannelWriteEtcTest.ImproperlyInitalizedResultsArgReportedBackAsOriginallyInitalized
ChannelWriteEtcTest.FailureDoesNotResultInReceivedPacket
ChannelWriteEtcTest.SentHandleReferrsToSameObject
ChannelWriteEtcTest.InvalidOpArgShouldFail
ChannelWriteEtcTest.HandleArgNotAChannelHandleShouldFail
ChannelWriteEtcTest.ChannelHandleNotValidShouldFail
ChannelWriteEtcTest.ChannelHandleWithoutWriteRightShouldFail
ChannelWriteEtcTest.HandleWithoutTransferRightShouldFail
ChannelWriteEtcTest.InvalidHandleInTransferredHandlesShouldFail
ChannelWriteEtcTest.RepeatedHandlesWithOpMoveHandlesShouldFail
ChannelWriteEtcTest.DuplicateHandlesInTransferredHandlesShouldSucceed
ChannelWriteEtcTest.HandleDoesNotMatchTypeShouldFail
ChannelWriteEtcTest.OptionsArgNonZeroShouldFail
ChannelWriteEtcTest.ChannelHandleInTransferredHandlesShouldFail
ChannelWriteEtcTest.OppositeChannelEndClosedShouldFail
ChannelWriteEtcTest.HandleCountBoundaryChecks
ChannelWriteEtcTest.HandleCountAndDataCountBothZeroShouldSucceed
ChannelWriteEtcTest.MaximumNumberHandlesWithZeroCountArrayArgShouldSucceed
ChannelWriteEtcTest.ByteCountIsMaxShouldSucceed
ChannelWriteEtcTest.ByteCountIsMaxPlusOneShouldFail
ChannelWriteEtcTest.NullptrArgWhenSizeNonZeroShouldFail
ChannelWriteEtcTest.RemoveAllHandleRightsShouldSucceed
ChannelWriteEtcTest.RemovingSomeHandleRightsShouldSucceed
ChannelWriteEtcTest.SameHandleRightsBitsShouldSucceed
ChannelWriteEtcTest.SameHandleRightsFlagShouldSucceed
ChannelWriteEtcTest.HandleWithoutDuplicateRightsMoveOpSucceedsDuplicateOpFails
```

-----------------
### CppThreadTest
```
CppThreadTest.CreateAndVerifyThreadHandle
```

-----------------
### CpuMaskProfile
```
CpuMaskProfile.EmptyMaskIsValid
CpuMaskProfile.ApplyProfile
```

-----------------
### ClockTest
```
ClockTest.ClockMonotonic
ClockTest.DeadlineAfter
```

-----------------
### DefaultExceptionHandlerTest
```
DefaultExceptionHandlerTest.UnhandledHardwareException
DefaultExceptionHandlerTest.UnhandledPolicyException
```

-----------------
### DebugLogTest
```
DebugLogTest.WriteRead
```

-----------------
### ExecutableTlsTest
```
ExecutableTlsTest.BasicInitalizersInThread
ExecutableTlsTest.BasicInitalizersInMain
ExecutableTlsTest.ArrayInitializerInThread
ExecutableTlsTest.ArrayInitializerInMain
ExecutableTlsTest.BigArrayInitializerInThread
ExecutableTlsTest.BigArrayInitializerInMain
ExecutableTlsTest.StructureInitializerInThread
ExecutableTlsTest.StructureInitalizierInMain
ExecutableTlsTest.AlignmentInitializerInThread
ExecutableTlsTest.AlignmentInitializierInMain
ExecutableTlsTest.ArrayInitializerSpamThread
ExecutableTlsTest.ArrayInitializierSpamMain
```

-----------------
### EventPairTest
```
EventPairTest.HandlesNotInvalid
EventPairTest.HandleRightsAreCorrect
EventPairTest.KoidsAreCorrect
EventPairTest.CheckNoFlagsSupported
EventPairTest.SignalEventPairAndClearVerifySignals
EventPairTest.SignalPeerAndVerifyRecived
EventPairTest.SignalPeerThenCloseAndVerifySignalReceived
EventPairTest.SignalingClosedPeerReturnsPeerClosed
```

-----------------
### FifoTest
```
FifoTest.InvalidParametersReturnOutOfRange
FifoTest.EndpointsAreRelated
FifoTest.EmptyQueueReturnsErrShouldWait
FifoTest.ReadAndWriteValidatesSizeAndElementCount
FifoTest.DequeueSignalsWriteable
FifoTest.FifoOrderIsPreserved
FifoTest.PartialWriteQueuesElementsThatFit
FifoTest.IndividualReadsPreserveOrder
FifoTest.EndpointCloseSignalsPeerClosed
```

-----------------
### FPUTest
```
FPUTest.LongComputeLoop
```

-----------------
### FutexTest
```
FutexTest.WaitValueMismatch
FutexTest.WaitTimeout
FutexTest.WaitTimeoutElapsed
FutexTest.WaitBadAddress
FutexTest.Wakeup
FutexTest.WakeupLimit
FutexTest.WakeupAddress
FutexTest.RequeueValueMismatch
FutexTest.RequeueSameAddr
FutexTest.Requeue
FutexTest.RequeueUnqueuedOnTimeout
FutexTest.ThreadSuspended
FutexTest.MisalignedFutextAddr
FutexTest.EventSignaling
```

-----------------
### HandleCloseTest
```
HandleCloseTest.Many
HandleCloseTest.ManyInvalidHandlesShouldNotFail
HandleCloseTest.ManyDuplicateTest
```

-----------------
### HandleDup
```
HandleDup.ReplaceSuccessOrigInvalid
HandleDup.ReplaceFailureBothInvalid
HandleDup.Replace
HandleDup.Duplicate
```

-----------------
### HandleInfoTest
```
HandleInfoTest.DupAndInfoRights
HandleInfoTest.RelatedKoid
HandleInfoTest.DuplicateRights
HandleInfoTest.ReplaceRights
```

-----------------
### HandleTransferTest
```
HandleTransferTest.OverChannelThenRead
HandleTransferTest.CancelsWait
```

-----------------
### HandleWaitTest
```
HandleWaitTest.HandleWaitTest
HandleWaitTest.HandleWaitMultipleThreads
```

-----------------
### InterruptTest
```
InterruptTest.NonBindablePort
InterruptTest.BindTriggeredIrqToPorts
InterruptTest.BindPort
InterruptTest.UnBindPort
InterruptTest.VirtualInterrupts
InterruptTest.WaitThreadFunctionsAfterSuspendResume
InterruptTest.MAYBE_BindVcpuTest
InterruptTest.UnableToBindVirtualInterruptToVcpu
InterruptTest.MAYBE_UnableToBindToVcpuAfterPort
InterruptTest.NullOutputTimestamp
```

-----------------
### JobTest
```
JobTest.BasicTest
JobTest.CreateTest
JobTest.CreateMissingRightsTest
JobTest.PolicyInvalidTopicTest
JobTest.PolicyBasicOverrideAllowTest
JobTest.PolicyTimerSlackInvalidOptionsTest
JobTest.PolicyTimerSlackInvalidCountTest
JobTest.PolicyTimerSlackValid
JobTest.KillJobNoChildTest
JobTest.JobSignals
JobTest.PolicyBasicOverrideDenyTest
JobTest.PolicyTimerSlackInvalidPolicyTest
JobTest.PolicyTimerSlackNonEmptyTest
JobTest.KillTest
JobTest.KillJobRemovesFromTree
JobTest.CloseJobRemovesFromTree
JobTest.KillJobChain
JobTest.OneCriticalProcessKillsOneJob
JobTest.ManyCriticalProcessesKillOneJob
JobTest.OneCriticalProcessKillsJobTree
JobTest.OneCriticalProcessKillsOneJobIfRetcodeNonzero
JobTest.CriticalProcessNotInAncestor
JobTest.CriticalProcessAlreadySet
JobTest.SetJobOomKillBit
JobTest.WaitTest
JobTest.MaxHeightSmoke
JobTest.GetRuntimeTest
```

-----------------
### JobGetInfoTest
```
JobGetInfoTest.InfoJobProcessesPartiallyUnmappedBufferIsInvalidArgs
JobGetInfoTest.InfoJobProcessesGetChild
JobGetInfoTest.InfoJobChildJobsGetChild
JobGetInfoTest.InfoJobProcessesOnSelfSuceeds
JobGetInfoTest.InfoJobProcessesInvalidHandleFails
JobGetInfoTest.InfoJobProcessesZeroSizedBufferIsOk
JobGetInfoTest.InfoJobProcessesSmallBufferIsOk
JobGetInfoTest.InfoJobProcessesNullAvailSucceeds
JobGetInfoTest.InfoJobProcessesNullActualSucceeds
JobGetInfoTest.InfoJobProcessesNullActualAndAvailSucceeds
JobGetInfoTest.InfoJobProcessesInvalidBufferPointerFails
JobGetInfoTest.InfoJobProcessesBadActualgIsInvalidArg
JobGetInfoTest.InfoJobProcessesBadAvailIsInvalidArg
```

-----------------
### MemoryMappingTest
```
MemoryMappingTest.MmapZerofilledTest
MemoryMappingTest.MmapLenTest
MemoryMappingTest.MmapOffsetTest
MemoryMappingTest.MmapProtExecTest
MemoryMappingTest.MmapFlagsTest
MemoryMappingTest.AddressSpaceLimitsTest
MemoryMappingTest.MmapProtTest
MemoryMappingTest.MprotectTest
```

-----------------
### MsiTest
```
MsiTest.AllocateSyscall
MsiTest.CreateSyscallArgs
MsiTest.Msi
```

-----------------
### ObjectWaitManyTest
```
ObjectWaitManyTest.TooManyObjects
ObjectWaitManyTest.InvalidHandle
ObjectWaitManyTest.WaitForEventsSignaled
ObjectWaitManyTest.WaitForEventsThenSignal
ObjectWaitManyTest.TransientSignalsNotReturned
```

-----------------
### ObjectChildTest
```
ObjectChildTest.InvalidHandleReturnsBadHandle
```

-----------------
### ObjectGetInfoTest
```
ObjectGetInfoTest.OpenValidHandleSuceeds
ObjectGetInfoTest.ClosedValidHandleFails
ObjectGetInfoTest.HandleCountCorrectness
ObjectGetInfoTest.InvalidHandleFails
```

-----------------
### ObjectWaitOneTest
```
ObjectWaitOneTest.WaitForEventSignaled
ObjectWaitOneTest.WaitForEventTimeout
ObjectWaitOneTest.EmptySignalSet
ObjectWaitOneTest.WaitForEventTimeoutPreSignalClear
ObjectWaitOneTest.WaitForEventThenSignal
ObjectWaitOneTest.TransientSignalsNotReturned
```

-----------------
### Pager
```
Pager.SinglePageTest_vmar
Pager.SinglePageTest_vmo
Pager.UncommittedSinglePageTest_vmar
Pager.UncommittedSinglePageTest_vmo
Pager.PresupplyTest_vmar
Pager.PresupplyTest_vmo
Pager.EarlySupplyTest_vmar
Pager.EarlySupplyTest_vmo
Pager.SequentialMultipageTest_vmar
Pager.SequentialMultipageTest_vmo
Pager.ConcurrentMultipageAccessTest_vmar
Pager.ConcurrentMultipageAccessTest_vmo
Pager.ConcurrentOverlappingAccessTest_vmar
Pager.ConcurrentOverlappingAccessTest_vmo
Pager.BulkSingleSupplyTest_vmar
Pager.BulkSingleSupplyTest_vmo
Pager.BulkOddLengthSupplyTest_vmar
Pager.BulkOddLengthSupplyTest_vmo
Pager.BulkOddOffsetSupplyTest_vmar
Pager.BulkOddOffsetSupplyTest_vmo
Pager.OverlapSupplyTest_vmar
Pager.OverlapSupplyTest_vmo
Pager.ManyRequestTest_vmar
Pager.ManyRequestTest_vmo
Pager.SuccessiveVmoTest
Pager.MultipleConcurrentVmoTest
Pager.VmarUnmapTest
Pager.VmarRemapTest
Pager.VmarMapRangeTest
Pager.ReadResizeTest_vmar
Pager.ReadResizeTest_vmo
Pager.SuspendReadTest_vmar
Pager.SuspendReadTest_vmo
Pager.VmoInfoPagerTest
Pager.DetachPageCompleteTest
Pager.ClosePageCompleteTest
Pager.ReadCloseInterruptLateTest_vmar
Pager.ReadCloseInterruptLateTest_vmo
Pager.ReadDetachInterruptLateTest_vmar
Pager.ReadDetachInterruptLateTest_vmo
Pager.ReadCloseInterruptEarlyTest_vmar
Pager.ReadCloseInterruptEarlyTest_vmo
Pager.ReadDetachInterruptEarlyTest_vmar
Pager.ReadDetachInterruptEarlyTest_vmo
Pager.ClosePagerTest
Pager.DetachClosePagerTest
Pager.ClosePortTest
Pager.CloneReadFromCloneTest_vmar
Pager.CloneReadFromCloneTest_vmo
Pager.CloneReadFromParentTest_vmar
Pager.CloneReadFromParentTest_vmo
Pager.CloneSimultaneousReadTest_vmar
Pager.CloneSimultaneousReadTest_vmo
Pager.CloneSimultaneousChildReadTest_vmar
Pager.CloneSimultaneousChildReadTest_vmo
Pager.CloneWriteToCloneTest_vmar
Pager.CloneWriteToCloneTest_vmo
Pager.CloneDetachTest
Pager.CloneCommitTest
Pager.CloneSplitCommitTest
Pager.CloneResizeCloneHazard
Pager.CloneResizeParentOK
Pager.CloneShrinkGrowParent
Pager.SimpleCommitTest
Pager.SplitCommitTest
Pager.OverlapCommitTest
Pager.OverlapCommitSupplyTest
Pager.MultisupplyCommitTest
Pager.MulticommitSupplyTest
Pager.CommitRedundantSupplyTest
Pager.ResizeCommitTest
Pager.SuspendCommitTest
Pager.InvalidPagerCreate
Pager.InvalidPagerCreateVmo
Pager.InvalidPagerDetachVmo
Pager.InvalidPagerSupplyPages
Pager.ResizeNonresizableVmo
Pager.DecommitTest
Pager.UncommittedSupply
Pager.InvalidPagerOpRange
Pager.FailSinglePage_vmar
Pager.FailSinglePage_vmo
Pager.FailExactRange
Pager.FailMultipleCommits
Pager.FailMultipleVmos
Pager.FailOverlappingRange
Pager.FailRedundant
Pager.FailAfterDetach
Pager.SupplyAfterFail
Pager.FailErrorCode
Pager.WritingZeroFork
Pager.CleanThreadKill
```

-----------------
### PortTest
```
PortTest.AsyncWaitInvalidOption
PortTest.QueueNullPtrReturnsInvalidArgs
PortTest.QueueWaitVerifyUserPacket
PortTest.PortTimeout
PortTest.QueueAndClose
PortTest.QueueTooMany
PortTest.AsyncWaitChannelTimedOut
PortTest.AsyncWaitChannel
PortTest.AsyncWaitCloseOrder
PortTest.AsyncWaitEventRepeat
PortTest.AsyncWaitEventManyAllProcessed
PortTest.EventAsyncSignalWaitSingle
PortTest.ChannelAsyncWaitOnExistingStateIsNotified
PortTest.CancelEventKey
PortTest.CancelEventKeyAfter
PortTest.ThreadEvents
PortTest.Timestamp
PortTest.CloseQueueRace
```

-----------------
### PortStressTest
```
PortStressTest.WaitSignalCancel
PortStressTest.SignalCloseWait
PortStressTest.CloseWaitRace
```

-----------------
### ProcessTest
```
ProcessTest.ProcessWaitAsyncCancelSelf
ProcessTest.LongNameSucceeds
ProcessTest.EmptyNameSucceeds
ProcessTest.MiniProcessSanity
ProcessTest.ProcessStartNoHandle
ProcessTest.ProcessStartFail
ProcessTest.ProcessNotKilledViaThreadClose
ProcessTest.ProcessNotKilledViaProcessClose
ProcessTest.KillProcessViaThreadKill
ProcessTest.KillChannelHandleCycle
ProcessTest.SuspendSelf
ProcessTest.CreateAndKillJobRaceStress
ProcessTest.GetRuntimeNoPermission
ProcessTest.InfoReflectsProcessState
ProcessTest.Suspend
ProcessTest.SuspendMultipleThreads
ProcessTest.SuspendBeforeCreatingThreads
ProcessTest.SuspendBeforeStartingThreads
ProcessTest.SuspendProcessThenThread
ProcessTest.SuspendThreadThenProcess
ProcessTest.SuspendThreadAndProcessBeforeStartingProcess
ProcessTest.SuspendTwice
ProcessTest.SuspendTwiceBeforeCreatingThreads
ProcessTest.SuspendWithDyingThread
ProcessTest.GetTaskRuntime
ProcessTest.ProcessStartWriteThreadState
ProcessTest.ForbidDestroyRootVmar
```

-----------------
### ProcessDebugUtilsTest
```
ProcessDebugUtilsTest.XorShiftIsOk
```
-----------------
### ProcessDebugTest
```
ProcessDebugTest.ReadMemoryAtOffsetIsOk
ProcessDebugTest.WriteMemoryAtOffsetIsOk
ProcessDebugTest.ReadMemoryAtInvalidOffsetReturnsErrorNoMemory
ProcessDebugTest.WriteAtInvalidOffsetReturnsErrorNoMemory
```
-----------------
### ProcessDebugVDSO
```
ProcessDebugVDSO.WriteToVdsoAddressReturnsAccessDenied
```

-----------------
### Pthread
```
Pthread.Basic
Pthread.SelfMainThread
Pthread.BigStackSize
Pthread.GetstackMainThread
Pthread.GetstackOtherThread
Pthread.GetstackOtherThreadExplicitSize
```

-----------------
### PThreadBarrierTest
```
PThreadBarrierTest.SingleThreadWinsBarrierObject
PThreadBarrierTest.SingleThreadWinsBarrierObjectResetsBetweenIterations
PThreadBarrierTest.InitWithNoThreadsReturnsInval
```

-----------------
### PthreadTls
```
PthreadTls.PthreadTls
```

-----------------
### ProcessGetInfoTest
```
ProcessGetInfoTest.InfoHandleBasicOnSelfSuceeds
ProcessGetInfoTest.InfoHandleBasicInvalidHandleFails
ProcessGetInfoTest.InfoHandleBasicNullAvailSucceeds
ProcessGetInfoTest.InfoHandleBasicNullActualSucceeds
ProcessGetInfoTest.InfoHandleBasicNullActualAndAvailSucceeds
ProcessGetInfoTest.InfoHandleBasicInvalidBufferPointerFails
ProcessGetInfoTest.InfoHandleBasicBadActualgIsInvalidArg
ProcessGetInfoTest.InfoHandleBasicBadAvailIsInvalidArg
ProcessGetInfoTest.InfoProcessOnSelfSuceeds
ProcessGetInfoTest.InfoProcessInvalidHandleFails
ProcessGetInfoTest.InfoProcessNullAvailSucceeds
ProcessGetInfoTest.InfoProcessNullActualSucceeds
ProcessGetInfoTest.InfoProcessNullActualAndAvailSucceeds
ProcessGetInfoTest.InfoProcessInvalidBufferPointerFails
ProcessGetInfoTest.InfoProcessBadActualgIsInvalidArg
ProcessGetInfoTest.InfoProcessBadAvailIsInvalidArg
ProcessGetInfoTest.InfoProcessJobHandleIsBadHandle
ProcessGetInfoTest.InfoProcessThreadHandleIsBadHandle
ProcessGetInfoTest.InfoProcessThreadsSelfSuceeds
ProcessGetInfoTest.InfoProcessThreadsInvalidHandleFails
ProcessGetInfoTest.InfoProcessThreadsZeroSizedBufferSucceeds
ProcessGetInfoTest.InfoProcessMapsUnstartedSuceeds
ProcessGetInfoTest.InfoProcessMapsSmokeTest
ProcessGetInfoTest.InfoProcessHandleStats
ProcessGetInfoTest.InfoProcessHandleTable
ProcessGetInfoTest.InfoProcessHandleTableInsufficientRights
ProcessGetInfoTest.InfoProcessHandleTableEmpty
ProcessGetInfoTest.InfoProcessHandleTableSelf
ProcessGetInfoTest.InfoProcessHandleTableInvalidHandleFails
ProcessGetInfoTest.InfoProcessHandleTableNullAvailSuceeds
ProcessGetInfoTest.InfoProcessHandleTableNullActualAvailSuceeds
ProcessGetInfoTest.InfoProcessHandleTableInvalidBufferPointerFails
ProcessGetInfoTest.InfoProcessMapsOnSelfFails
ProcessGetInfoTest.InfoProcessMapsInvalidHandleFails
ProcessGetInfoTest.InfoProcessMapsNullAvailSucceeds
ProcessGetInfoTest.InfoProcessMapsNullActualSucceeds
ProcessGetInfoTest.InfoProcessMapsNullActualAndAvailSucceeds
ProcessGetInfoTest.InfoProcessMapsInvalidBufferPointerFails
ProcessGetInfoTest.InfoProcessMapsBadActualgIsInvalidArg
ProcessGetInfoTest.InfoProcessMapsBadAvailIsInvalidArg
ProcessGetInfoTest.InfoProcessMapsZeroSizedBufferIsOk
ProcessGetInfoTest.InfoProcessMapsSmallBufferIsOk
ProcessGetInfoTest.InfoProcessMapsPartiallyUnmappedBufferIsInvalidArgs
ProcessGetInfoTest.InfoProcessMapsRequiresInspectRights
ProcessGetInfoTest.InfoProcessVmosSmokeTest
ProcessGetInfoTest.InfoProcessVmosInvalidHandleFails
ProcessGetInfoTest.InfoProcessVmosNullAvailSucceeds
ProcessGetInfoTest.InfoProcessVmosNullActualSucceeds
ProcessGetInfoTest.InfoProcessVmosNullActualAndAvailSucceeds
ProcessGetInfoTest.InfoProcessVmosInvalidBufferPointerFails
ProcessGetInfoTest.InfoProcessVmosBadActualgIsInvalidArg
ProcessGetInfoTest.InfoProcessVmosBadAvailIsInvalidArg
ProcessGetInfoTest.InfoProcessVmosZeroSizedBufferIsOk
ProcessGetInfoTest.InfoProcessVmosSmallBufferIsOk
ProcessGetInfoTest.InfoProcessVmosPartiallyUnmappedBufferIsInvalidArgs
ProcessGetInfoTest.InfoProcessVmosRequiresInspectRights
ProcessGetInfoTest.InfoProcessVmosJobHandleIsBadHandle
ProcessGetInfoTest.InfoProcessVmosThreadHandleIsBadHandle
ProcessGetInfoTest.InfoHandleBasicZeroSizedFails
ProcessGetInfoTest.InfoProcessZeroSizedBufferFails
ProcessGetInfoTest.InfoProcessThreadsNullAvailSucceeds
ProcessGetInfoTest.InfoProcessThreadsNullActualSucceeds
ProcessGetInfoTest.InfoProcessThreadsNullActualAndAvailSucceeds
ProcessGetInfoTest.InfoProcessThreadsInvalidBufferPointerFails
ProcessGetInfoTest.InfoProcessThreadsBadActualgIsInvalidArg
ProcessGetInfoTest.InfoProcessThreadsBadAvailIsInvalidArg
```

-----------------
### ProgressiveCloneDiscardTests
```
ProgressiveCloneDiscardTests.ProgressiveCloneClose
ProgressiveCloneDiscardTests.ProgressiveCloneTruncate
```

-----------------
### ProfileTest
```
ProfileTest.CreateProfileWithDefaultInitializedProfileInfoIsError 
ProfileTest.CreateProfileWithMutuallyExclusiveFlagsIsInvalidArgs 
ProfileTest.CreateProfileWithNoProfileInfoIsInvalidArgs 
ProfileTest.CreateProfileWithInvalidHandleIsBadHandle 
ProfileTest.CreateProfileWithNullProfileIsInvalidArgs 
```

-----------------
### Resource
```
Resource.ProbeAddressSpace
Resource.BasicActions 
Resource.InvalidArgs 
Resource.ExclusiveShared 
Resource.SharedExclusive 
Resource.VmoCreation
Resource.VmoCreationSmaller 
Resource.VmoCreationUnaligned 
Resource.VmoReplaceAsExecutable 
Resource.CreateResourceSlice 
Resource.Ioports 
```

-----------------
### SocketTest
```
SocketTest.EndpointsAreRelated
SocketTest.EmptySocketShouldWait
SocketTest.WriteReadDataVerify
SocketTest.PeerClosedError
SocketTest.PeekingLeavesData
SocketTest.PeekingIntoEmpty
SocketTest.Signals
SocketTest.SetThreshholdsProp
SocketTest.SetThreshholdsAndCheckSignals
SocketTest.SignalClosedPeer
SocketTest.PeerClosedSetProperty
SocketTest.ShutdownWrite
SocketTest.ShutdownRead
SocketTest.BytesOutstanding
SocketTest.ShutdownWriteBytesOutstanding
SocketTest.ShutdownReadBytesOutstanding
SocketTest.ShortWrite
SocketTest.Datagram
SocketTest.DatagramPeek
SocketTest.DatagramPeekEmpty
SocketTest.DatagramNoShortWrite
SocketTest.ZeroSize
SocketTest.ReadIntoNullBuffer
SocketTest.ReadIntoBadBuffer
SocketTest.WriteFromNullBuffer
SocketTest.WriteFromBadBuffer
```

-----------------
### StackTest
```
StackTest.MainThreadStack
StackTest.ThreadStack
```

-----------------
### StreamTestCase
```
StreamTestCase.Create
StreamTestCase.Seek
StreamTestCase.ReadV
StreamTestCase.WriteV
StreamTestCase.WriteExtendsContentSize
StreamTestCase.WriteExtendsVMOSize
StreamTestCase.ReadVAt
StreamTestCase.WriteVAt
StreamTestCase.ReadVectorAlias
StreamTestCase.Append
StreamTestCase.ExtendFillsWithZeros
```

-----------------
### SyncCompletionTest
```
SyncCompletionTest.Initializer
SyncCompletionTest.SingleWait
SyncCompletionTest.MultiWait
SyncCompletionTest.TimeoutSingleWait
SyncCompletionTest.TimeoutMultiWait
SyncCompletionTest.PresignalSingleWait
SyncCompletionTest.PresignalMultiWait
SyncCompletionTest.ResetCycleSingleWait
SyncCompletionTest.ResetCycleMultiWait
SyncCompletionTest.SignalRequeue
SyncCompletionTest.SpuriousWakeupHandled
```

-----------------
### SyncCondition
```
SyncCondition.ConditionTest
SyncCondition.TimeoutTest
```

-----------------
### SyncMutex
```
SyncMutex.NoRecursion
SyncMutex.Mutexes
SyncMutex.TryMutexes
SyncMutex.TimeoutElapsed
```

-----------------
### SystemEvent
```
SystemEvent.RetrieveOom
SystemEvent.CannotSignalOomFromUserspace
SystemEvent.RetrieveMempressureCritical
SystemEvent.CannotSignalMempressureCriticalFromUserspace
SystemEvent.RetreiveMempressureWarning
SystemEvent.CannotSignalMempressureWarningFromUserspace
SystemEvent.RetrieveMempressureNormal
SystemEvent.CannotSignalMempressureNormalFromUserspace
SystemEvent.ExactlyOneMemoryEventSignaled
```

-----------------
### SchedulerProfileTest
```
SchedulerProfileTest.CreateProfileWithDefaultPriorityIsOk
SchedulerProfileTest.CreateProfileWithLowestPriorityIsOk
SchedulerProfileTest.CreateProfileWithLowPriorityIsOk
SchedulerProfileTest.CreateProfileWithHihgPriorityIsOk
SchedulerProfileTest.CreateProfileWithHighestPriorityIsOk
SchedulerProfileTest.CreateProfileWithPriorityExceedingHighestIsInvalidArgs
SchedulerProfileTest.CreateProfileWithPriorityBelowLowestIsInvalidArgs
SchedulerProfileTest.CreateProfileWithDeadlineIsOk
SchedulerProfileTest.CreateProfileWithZeroCapacityIsInvalidArgs
SchedulerProfileTest.CreateProfileWithDeadlineBelowCapacityIsInvalidArgs
SchedulerProfileTest.CreateProfileWithPeriodBelowDeadlineIsInvalidArgs
SchedulerProfileTest.CreateProfileOnNonRootJobIsAccessDenied
SchedulerProfileTest.CreateProfileWithNonZeroOptionsIsInvalidArgs
SchedulerProfileTest.SetThreadPriorityIsOk
```

-----------------
### Threads
```
Threads.ThreadStartWithZeroInstructionPointer
Threads.Basics
Threads.InvalidRights
Threads.Detach
Threads.EmptyNameSucceeds
Threads.LongNameSucceeds
Threads.ThreadStartOnInitialThread
Threads.NonstartedThread
Threads.InfoTaskStatsFails
Threads.GetLastScheduledCpu
Threads.GetInfoRuntime
Threads.GetAffinity
Threads.ResumeSuspended
Threads.SuspendSleeping
Threads.SuspendChannelCall
Threads.SuspendPortCall
Threads.SuspendStopsThread
Threads.SuspendMultiple
Threads.SuspendSelf
Threads.KillSuspendedThread
Threads.StartSuspendedThread
Threads.StartSuspendedAndResumedThread
Threads.SuspendSingleWaitAsyncSignalDelivery
Threads.SuspendRepeatingWaitAsyncSignalDelivery
Threads.ReadingGeneralRegisterState
Threads.ReadingFpRegisterState
Threads.ReadingVectorRegisterState
Threads.WritingGeneralRegisterState
Threads.WritingSingleStepState
Threads.WritingFpRegisterState
Threads.WritingVectorRegisterState
Threads.WritingVectorRegisterState_UnsupportedFieldsIgnored
Threads.WriteThreadStateWithInvalidMxcsrIsInvalidArgs
Threads.ThreadLocalRegisterState
Threads.NoncanonicalRipAddressSyscall
Threads.NoncanonicalRipAddressIRETQ
Threads.WritingArmFlagsRegister
Threads.WriteReadDebugRegisterState
Threads.DebugRegistersValidation
Threads.X86AcFlagUserCopy
```

-----------------
### TaskGetInfoTest
```
TaskGetInfoTest.InfoStatsUnstartedSuceeds
TaskGetInfoTest.InfoStatsSmokeTest
TaskGetInfoTest.InfoTaskStatsInvalidHandleFails
TaskGetInfoTest.InfoTaskStatsNullAvailSucceeds
TaskGetInfoTest.InfoTaskStatsNullActualSucceeds
TaskGetInfoTest.InfoTaskStatsNullActualAndAvailSucceeds
TaskGetInfoTest.InfoTaskStatsInvalidBufferPointerFails
TaskGetInfoTest.InfoTaskStatsBadActualgIsInvalidArg
TaskGetInfoTest.InfoTaskStatsBadAvailIsInvalidArg
TaskGetInfoTest.InfoTaskStatsJobHandleIsBadHandle
TaskGetInfoTest.InfoTaskStatsThreadHandleIsBadHandle
TaskGetInfoTest.InfoTaskRuntimeWrongType
TaskGetInfoTest.InfoTaskStatsZeroSizedBufferIsTooSmall
TaskGetInfoTest.InfoTaskRuntimeInvalidHandle
```

-----------------
### ThreadGetInfoTest
```
ThreadGetInfoTest.InfoHandleBasicOnSelfSuceeds
ThreadGetInfoTest.InfoHandleBasicInvalidHandleFails
ThreadGetInfoTest.InfoHandleBasicNullAvailSucceeds
ThreadGetInfoTest.InfoHandleBasicNullActualSucceeds
ThreadGetInfoTest.InfoHandleBasicNullActualAndAvailSucceeds
ThreadGetInfoTest.InfoHandleBasicInvalidBufferPointerFails
ThreadGetInfoTest.InfoHandleBasicBadActualgIsInvalidArg
ThreadGetInfoTest.InfoHandleBasicBadAvailIsInvalidArg
ThreadGetInfoTest.InfoHandleCountOnSelfSuceeds
ThreadGetInfoTest.InfoHandleCountInvalidHandleFails
ThreadGetInfoTest.InfoHandleCountNullAvailSucceeds
ThreadGetInfoTest.InfoHandleCountNullActualSucceeds
ThreadGetInfoTest.InfoHandleCountNullActualAndAvailSucceeds
ThreadGetInfoTest.InfoHandleCountInvalidBufferPointerFails
ThreadGetInfoTest.InfoHandleCountBadActualgIsInvalidArg
ThreadGetInfoTest.InfoHandleCountBadAvailIsInvalidArg
ThreadGetInfoTest.InfoThreadOnSelfSuceeds
ThreadGetInfoTest.InfoThreadInvalidHandleFails
ThreadGetInfoTest.InfoThreadNullAvailSucceeds
ThreadGetInfoTest.InfoThreadNullActualSucceeds
ThreadGetInfoTest.InfoThreadNullActualAndAvailSucceeds
ThreadGetInfoTest.InfoThreadInvalidBufferPointerFails
ThreadGetInfoTest.InfoThreadBadActualgIsInvalidArg
ThreadGetInfoTest.InfoThreadBadAvailIsInvalidArg
ThreadGetInfoTest.InfoThreadJobHandleIsBadHandle
ThreadGetInfoTest.InfoThreadProcessHandleIsBadHandle
ThreadGetInfoTest.InfoThreadStatsJobHandleIsBadHandle
ThreadGetInfoTest.InfoThreadStatsProcessHandleIsBadHandle
ThreadGetInfoTest.InfoHandleBasicZeroSizedBufferFails
ThreadGetInfoTest.InfoHandleCountZeroSizedBufferFails
ThreadGetInfoTest.InfoThreadZeroSizedBufferFails
ThreadGetInfoTest.InfoThreadStatsOnSelfSuceeds
ThreadGetInfoTest.InfoThreadStatsInvalidHandleFails
ThreadGetInfoTest.InfoThreadStatsNullAvailSucceeds
ThreadGetInfoTest.InfoThreadStatsNullActualSucceeds
ThreadGetInfoTest.InfoThreadStatsNullActualAndAvailSucceeds
ThreadGetInfoTest.InfoThreadStatsInvalidBufferPointerFails
ThreadGetInfoTest.InfoThreadStatsBadActualgIsInvalidArg
ThreadGetInfoTest.InfoThreadStatsBadAvailIsInvalidArg
ThreadGetInfoTest.InfoThreadStatsZeroSizedBufferFails
ThreadGetInfoTest.InfoThreadExceptionReportInvalidHandleFails
```

-----------------
### Thread
```
Thread.SuspendAfterDeath
```

-----------------
### TicksTest
```
TicksTest.ElapsedTimeUsingTicks
```

-----------------
### Vmar
```
Vmar.DestroyTest
Vmar.BasicAllocateTest
Vmar.MapInCompactTest
Vmar.AllocateOobTest
Vmar.UnalignedLenTest
Vmar.UnalignedLenMapTest
Vmar.ObjectInfoTest
Vmar.UnmapSplitTest
Vmar.UnmapMultipleTest
Vmar.UnmapBaseNotMappedTest
Vmar.MapInUppderLimitTest
Vmar.AllocateUnsatisfiableTest
Vmar.DestroyedVmarTest
Vmar.MapOverDestroyedTest
Vmar.AlignmentVmarMapTest
Vmar.AlignmentVmarAllocateTest
Vmar.VmarMapRangeOffsetTest
Vmar.OvermappingTest
Vmar.InvalidArgsTest
Vmar.RightsDropTest
Vmar.ProtectTest
Vmar.NestedRegionPermsTest
Vmar.MapSpecificOverwriteTest
Vmar.ProtectSplitTest
Vmar.ProtectMultipleTest
Vmar.ProtectOverDemandPagedTest
Vmar.ProtectLargeUncomittedTest
Vmar.RangeOpCommitVmoPages
Vmar.UnmapLargeUncommittedTest
Vmar.PartialUnmapAndRead
Vmar.PartialUnmapAndWrite
Vmar.PartialUnmapWithVmarOffset
Vmar.AllowFaultsTest
Vmar.ConcurrentUnmapReadMemory
```

-----------------
### VmoTestCase
```
VmoTestCase.ReadOnlyMap
VmoTestCase.Create
VmoTestCase.ReadWriteBadLen
VmoTestCase.ReadWrite
VmoTestCase.ReadWriteRange
VmoTestCase.Map
VmoTestCase.MapRead
VmoTestCase.ParallelRead
VmoTestCase.NoPermMap
VmoTestCase.NoPermProtect
VmoTestCase.Resize
VmoTestCase.NoResize
VmoTestCase.Info
VmoTestCase.SizeAlign
VmoTestCase.ResizeAlign
VmoTestCase.ContentSize
VmoTestCase.Rights
VmoTestCase.Commit
VmoTestCase.ZeroPage
VmoTestCase.Cache
VmoTestCase.PhysicalSlice
VmoTestCase.CacheOp
VmoTestCase.CacheFlush
VmoTestCase.DecommitMisaligned
VmoTestCase.ResizeHazard
VmoTestCase.CompressedContiguous
VmoTestCase.UncachedContiguous
```

-----------------
### VmarGetInfoTest
```
VmarGetInfoTest.InfoHandleBasicOnSelfSuceeds
VmarGetInfoTest.InfoHandleBasicInvalidHandleFails
VmarGetInfoTest.InfoHandleBasicNullAvailSucceeds
VmarGetInfoTest.InfoHandleBasicNullActualSucceeds
VmarGetInfoTest.InfoHandleBasicNullActualAndAvailSucceeds
VmarGetInfoTest.InfoHandleBasicInvalidBufferPointerFails
VmarGetInfoTest.InfoHandleBasicBadActualgIsInvalidArg
VmarGetInfoTest.InfoHandleBasicBadAvailIsInvalidArg
VmarGetInfoTest.InfoVmarOnSelfFails
VmarGetInfoTest.InfoVmarInvalidHandleFails
VmarGetInfoTest.InfoVmarNullAvailSucceeds
VmarGetInfoTest.InfoVmarNullActualSucceeds
VmarGetInfoTest.InfoVmarNullActualAndAvailSucceeds
VmarGetInfoTest.InfoVmarInvalidBufferPointerFails
VmarGetInfoTest.InfoVmarBadActualgIsInvalidArg
VmarGetInfoTest.InfoVmarBadAvailIsInvalidArg
VmarGetInfoTest.InfoVmarJobHandleIsBadHandle
VmarGetInfoTest.InfoVmarProcessHandleIsBadHandle
VmarGetInfoTest.InfoVmarThreadHandleIsBadHandle
VmarGetInfoTest.InfoHandleBasicZeroSizedBufferFails
VmarGetInfoTest.InfoVmarZeroSizedBufferFails
```

-----------------
### VersionTest
```
VersionTest.ZxStringView
VersionTest.StdStringView
VersionTest.StdString
VersionTest.CXX14StdString
```

-----------------
### VmoCloneTestCase
```
VmoCloneTestCase.SizeAlign
VmoCloneTestCase.NameProperty
VmoCloneTestCase.Commit
VmoCloneTestCase.Decommit
VmoCloneTestCase.Rights
VmoCloneTestCase.NoResize
```

-----------------
### VmoClone2TestCase
```
VmoClone2TestCase.Info
VmoClone2TestCase.Read
VmoClone2TestCase.CloneVmoWrite
VmoClone2TestCase.ParentVmoWrite
VmoClone2TestCase.CloneVmarWrite
VmoClone2TestCase.ParentVmarWrite
VmoClone2TestCase.CloseOriginal
VmoClone2TestCase.CloseClone
VmoClone2TestCase.ObjMemAccounting
VmoClone2TestCase.ZeroPageWrite
VmoClone2TestCase.SplitPageClosure
VmoClone2TestCase.Offset
VmoClone2TestCase.OffsetTest2
VmoClone2TestCase.OffsetProgressiveWrite
VmoClone2TestCase.Overflow
VmoClone2TestCase.OutOfBounds
VmoClone2TestCase.SmallClone
VmoClone2TestCase.SmallCloneChild
VmoClone2TestCase.SmallClones
VmoClone2TestCase.DisjointCloneTest2
VmoClone2TestCase.DisjointCloneProgressive
VmoClone2TestCase.ResizeGrow
VmoClone2TestCase.ResizeOffsetChild
VmoClone2TestCase.ResizeDisjointChild
VmoClone2TestCase.ResizeMultipleProgressive
VmoClone2TestCase.ResizeOverSiblingRange
VmoClone2TestCase.Children
VmoClone2TestCase.ManyChildren
VmoClone2TestCase.ManyChildrenRevClose
VmoClone2TestCase.ManyCloneMapping
VmoClone2TestCase.ManyCloneOffset
VmoClone2TestCase.ForbidContiguousVmo
VmoClone2TestCase.PinBeforeCreateFailure
VmoClone2TestCase.PinClonePages
VmoClone2TestCase.Uncached
VmoClone2TestCase.ParentStartLimitRegression
VmoClone2TestCase.ManyCloneMappingOffset
VmoClone2TestCase.NoPhysical
VmoClone2TestCase.NoSnapshotPager
```

-----------------
### VmoZeroTestCase
```
VmoZeroTestCase.UnalignedSubPage
VmoZeroTestCase.UnalignedCommitted
VmoZeroTestCase.UnalignedUnCommitted
VmoZeroTestCase.DecommitMiddle
VmoZeroTestCase.Contiguous
VmoZeroTestCase.ContentInParentAndChild
VmoZeroTestCase.EmptyCowChildren
VmoZeroTestCase.MergeZeroChildren
VmoZeroTestCase.AllocateAfterMerge
VmoZeroTestCase.AllocateAfterMergeHiddenChild
VmoZeroTestCase.WriteCowParent
VmoZeroTestCase.ChildZeroThenWrite
VmoZeroTestCase.Nested
VmoZeroTestCase.ZeroLengths
VmoZeroTestCase.ResizeOverHiddenMarkers
```

-----------------
### VmoSliceTestCase
```
VmoSliceTestCase.WriteThrough
VmoSliceTestCase.DecommitParent
VmoSliceTestCase.Nested
VmoSliceTestCase.NonSlice
VmoSliceTestCase.NonResizable
VmoSliceTestCase.CommitChild
VmoSliceTestCase.DecommitChild
VmoSliceTestCase.ZeroSized
VmoSliceTestCase.ChildSliceOfContiguousParentIsContiguous
VmoSliceTestCase.ZeroChildren
VmoSliceTestCase.ZeroChildrenGrandchildClosedLast
VmoSliceTestCase.CowPageSourceThroughSlices
VmoSliceTestCase.RoundUpSizePhysical
VmoSliceTestCase.RoundUpSize
VmoSliceTestCase.NotCoWType
VmoSliceTestCase.Pin
```

-----------------
### VmoSignalTestCase
```
VmoSignalTestCase.SignalSanity
VmoSignalTestCase.ChildSignalClone
VmoSignalTestCase.ChildSignalMap
```

-----------------
### VmoCloneResizeTests
```
VmoCloneResizeTests.ResizeChild
VmoCloneResizeTests.ResizeOriginal
```
-----------------
### VmoCloneDisjointClonesTests
```
VmoCloneDisjointClonesTests.DisjointCloneEarlyClose
VmoCloneDisjointClonesTests.DisjointCloneLateClose
```


# TEMP 
## FAILED 
```
[  FAILED  ] MemoryMappingTest.AddressSpaceLimitsTest (8 ms)
[  FAILED  ] MemoryMappingTest.MmapProtTest (1 ms)
[  FAILED  ] MemoryMappingTest.MprotectTest (4 ms)

[  FAILED  ] JobGetInfoTest.InfoJobProcessesNullAvailSucceeds (3 ms)
[  FAILED  ] JobGetInfoTest.InfoJobProcessesNullActualSucceeds (3 ms)
[  FAILED  ] JobGetInfoTest.InfoJobProcessesNullActualAndAvailSucceeds (2 ms)
[  FAILED  ] JobGetInfoTest.InfoJobProcessesInvalidBufferPointerFails (1 ms)
[  FAILED  ] JobGetInfoTest.InfoJobProcessesBadActualgIsInvalidArg (2 ms)
[  FAILED  ] JobGetInfoTest.InfoJobProcessesBadAvailIsInvalidArg (2 ms)
[  FAILED  ] JobGetInfoTest.InfoJobChildrenNullAvailSucceeds (2 ms)
[  FAILED  ] JobGetInfoTest.InfoJobChildrenNullActualSucceeds (3 ms)
[  FAILED  ] JobGetInfoTest.InfoJobChildrenNullActualAndAvailSucceeds (2 ms)
[  FAILED  ] JobGetInfoTest.InfoJobChildrenInvalidBufferPointerFails (2 ms)
[  FAILED  ] JobGetInfoTest.InfoJobChildrenBadActualgIsInvalidArg (2 ms)
[  FAILED  ] JobGetInfoTest.InfoJobChildrenBadAvailIsInvalidArg (2 ms)
[  FAILED  ] JobGetInfoTest.InfoHandleBasicZeroSizedBufferFails (1 ms)

[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsUnstartedSuceeds (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsSmokeTest (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleStats (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTable (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableInsufficientRights (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableEmpty (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableSelf (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableInvalidHandleFails (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableNullAvailSuceeds (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableNullActualAvailSuceeds (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableInvalidBufferPointerFails (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsOnSelfFails (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsInvalidHandleFails (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsNullAvailSucceeds (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsNullActualSucceeds (7 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsNullActualAndAvailSucceeds (8 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsInvalidBufferPointerFails (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsBadActualgIsInvalidArg (4 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsBadAvailIsInvalidArg (4 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsZeroSizedBufferIsOk (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsSmallBufferIsOk (5 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsPartiallyUnmappedBufferIsInvalidArgs (5 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsRequiresInspectRights (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosSmokeTest (7 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosInvalidHandleFails (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosNullAvailSucceeds (7 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosNullActualSucceeds (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosNullActualAndAvailSucceeds (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosInvalidBufferPointerFails (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosBadActualgIsInvalidArg (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosBadAvailIsInvalidArg (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosZeroSizedBufferIsOk (1 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosSmallBufferIsOk (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosPartiallyUnmappedBufferIsInvalidArgs (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosRequiresInspectRights (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosJobHandleIsBadHandle (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosThreadHandleIsBadHandle (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoHandleBasicZeroSizedFails (1 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessZeroSizedBufferFails (1 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsNullAvailSucceeds (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsNullActualSucceeds (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsNullActualAndAvailSucceeds (3 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsInvalidBufferPointerFails (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsBadActualgIsInvalidArg (2 ms)
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsBadAvailIsInvalidArg (3 ms)

[  FAILED  ] TaskGetInfoTest.InfoTaskStatsZeroSizedBufferIsTooSmall (1 ms)
[  FAILED  ] TaskGetInfoTest.InfoTaskRuntimeInvalidHandle (4 ms)

[  FAILED  ] ThreadGetInfoTest.InfoHandleBasicZeroSizedBufferFails (1 ms)
[  FAILED  ] ThreadGetInfoTest.InfoHandleCountZeroSizedBufferFails (1 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadZeroSizedBufferFails (1 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsOnSelfSuceeds (2 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsInvalidHandleFails (2 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsNullAvailSucceeds (3 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsNullActualSucceeds (4 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsNullActualAndAvailSucceeds (3 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsInvalidBufferPointerFails (2 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsBadActualgIsInvalidArg (2 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsBadAvailIsInvalidArg (3 ms)
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsZeroSizedBufferFails (2 ms)

[  FAILED  ] VmarGetInfoTest.InfoHandleBasicZeroSizedBufferFails (1 ms)
[  FAILED  ] VmarGetInfoTest.InfoVmarZeroSizedBufferFails (0 ms)

[  FAILED  ] Pager.SinglePageTest_vmar (1 ms)
[  FAILED  ] Pager.SinglePageTest_vmo (1 ms)
[  FAILED  ] Pager.UncommittedSinglePageTest_vmar (2 ms)
[  FAILED  ] Pager.UncommittedSinglePageTest_vmo (1 ms)
[  FAILED  ] Pager.PresupplyTest_vmar (1 ms)
[  FAILED  ] Pager.PresupplyTest_vmo (1 ms)
[  FAILED  ] Pager.EarlySupplyTest_vmar (1 ms)
[  FAILED  ] Pager.EarlySupplyTest_vmo (1 ms)
[  FAILED  ] Pager.SequentialMultipageTest_vmar (1 ms)
[  FAILED  ] Pager.SequentialMultipageTest_vmo (1 ms)
[  FAILED  ] Pager.ConcurrentMultipageAccessTest_vmar (2 ms)
[  FAILED  ] Pager.ConcurrentMultipageAccessTest_vmo (1 ms)
[  FAILED  ] Pager.ConcurrentOverlappingAccessTest_vmar (1 ms)
[  FAILED  ] Pager.ConcurrentOverlappingAccessTest_vmo (0 ms)
[  FAILED  ] Pager.BulkSingleSupplyTest_vmar (1 ms)
[  FAILED  ] Pager.BulkSingleSupplyTest_vmo (1 ms)
[  FAILED  ] Pager.BulkOddLengthSupplyTest_vmar (2 ms)
[  FAILED  ] Pager.BulkOddLengthSupplyTest_vmo (1 ms)
[  FAILED  ] Pager.BulkOddOffsetSupplyTest_vmar (1 ms)
[  FAILED  ] Pager.BulkOddOffsetSupplyTest_vmo (1 ms)
[  FAILED  ] Pager.OverlapSupplyTest_vmar (1 ms)
[  FAILED  ] Pager.OverlapSupplyTest_vmo (1 ms)
[  FAILED  ] Pager.ManyRequestTest_vmar (1 ms)
[  FAILED  ] Pager.ManyRequestTest_vmo (1 ms)
[  FAILED  ] Pager.SuccessiveVmoTest (4 ms)
[  FAILED  ] Pager.MultipleConcurrentVmoTest (1 ms)
[  FAILED  ] Pager.VmarUnmapTest (1 ms)
[  FAILED  ] Pager.VmarRemapTest (1 ms)
[  FAILED  ] Pager.VmarMapRangeTest (2 ms)
[  FAILED  ] Pager.ReadResizeTest_vmar (2 ms)
[  FAILED  ] Pager.ReadResizeTest_vmo (1 ms)
[  FAILED  ] Pager.SuspendReadTest_vmar (1 ms)
[  FAILED  ] Pager.SuspendReadTest_vmo (1 ms)
[  FAILED  ] Pager.VmoInfoPagerTest (1 ms)
[  FAILED  ] Pager.DetachPageCompleteTest (1 ms)
[  FAILED  ] Pager.ClosePageCompleteTest (2 ms)
[  FAILED  ] Pager.ReadCloseInterruptLateTest_vmar (2 ms)
[  FAILED  ] Pager.ReadCloseInterruptLateTest_vmo (1 ms)
[  FAILED  ] Pager.ReadDetachInterruptLateTest_vmar (1 ms)
[  FAILED  ] Pager.ReadDetachInterruptLateTest_vmo (1 ms)
[  FAILED  ] Pager.ReadCloseInterruptEarlyTest_vmar (1 ms)
[  FAILED  ] Pager.ReadCloseInterruptEarlyTest_vmo (0 ms)
[  FAILED  ] Pager.ReadDetachInterruptEarlyTest_vmar (1 ms)
[  FAILED  ] Pager.ReadDetachInterruptEarlyTest_vmo (1 ms)
[  FAILED  ] Pager.ClosePagerTest (1 ms)
[  FAILED  ] Pager.DetachClosePagerTest (1 ms)
[  FAILED  ] Pager.ClosePortTest (1 ms)
[  FAILED  ] Pager.CloneReadFromCloneTest_vmar (1 ms)
[  FAILED  ] Pager.CloneReadFromCloneTest_vmo (0 ms)
[  FAILED  ] Pager.CloneReadFromParentTest_vmar (1 ms)
[  FAILED  ] Pager.CloneReadFromParentTest_vmo (1 ms)
[  FAILED  ] Pager.CloneSimultaneousReadTest_vmar (2 ms)
[  FAILED  ] Pager.CloneSimultaneousReadTest_vmo (1 ms)
[  FAILED  ] Pager.CloneSimultaneousChildReadTest_vmar (1 ms)
[  FAILED  ] Pager.CloneSimultaneousChildReadTest_vmo (1 ms)
[  FAILED  ] Pager.CloneWriteToCloneTest_vmar (1 ms)
[  FAILED  ] Pager.CloneWriteToCloneTest_vmo (1 ms)
[  FAILED  ] Pager.CloneDetachTest (1 ms)
[  FAILED  ] Pager.CloneCommitTest (2 ms)
[  FAILED  ] Pager.CloneSplitCommitTest (2 ms)
[  FAILED  ] Pager.CloneResizeCloneHazard (1 ms)
[  FAILED  ] Pager.CloneResizeParentOK (1 ms)
[  FAILED  ] Pager.CloneShrinkGrowParent (1 ms)
[  FAILED  ] Pager.SimpleCommitTest (1 ms)
[  FAILED  ] Pager.SplitCommitTest (2 ms)
[  FAILED  ] Pager.OverlapCommitTest (2 ms)
[  FAILED  ] Pager.OverlapCommitSupplyTest (1 ms)
[  FAILED  ] Pager.MultisupplyCommitTest (1 ms)
[  FAILED  ] Pager.MulticommitSupplyTest (1 ms)
[  FAILED  ] Pager.CommitRedundantSupplyTest (1 ms)
[  FAILED  ] Pager.ResizeCommitTest (1 ms)
[  FAILED  ] Pager.SuspendCommitTest (2 ms)
[  FAILED  ] Pager.InvalidPagerCreate (1 ms)
[  FAILED  ] Pager.InvalidPagerCreateVmo (3 ms)
[  FAILED  ] Pager.InvalidPagerDetachVmo (2 ms)
[  FAILED  ] Pager.InvalidPagerSupplyPages (2 ms)
[  FAILED  ] Pager.ResizeNonresizableVmo (3 ms)
[  FAILED  ] Pager.DecommitTest (2 ms)
[  FAILED  ] Pager.UncommittedSupply (2 ms)
[  FAILED  ] Pager.InvalidPagerOpRange (2 ms)
[  FAILED  ] Pager.FailSinglePage_vmar (3 ms)
[  FAILED  ] Pager.FailSinglePage_vmo (1 ms)
[  FAILED  ] Pager.FailExactRange (1 ms)
[  FAILED  ] Pager.FailMultipleCommits (1 ms)
[  FAILED  ] Pager.FailMultipleVmos (2 ms)
[  FAILED  ] Pager.FailOverlappingRange (1 ms)
[  FAILED  ] Pager.FailRedundant (1 ms)
[  FAILED  ] Pager.FailAfterDetach (1 ms)
[  FAILED  ] Pager.SupplyAfterFail (1 ms)
[  FAILED  ] Pager.FailErrorCode (1 ms)
[  FAILED  ] Pager.WritingZeroFork (1 ms)
[  FAILED  ] Pager.CleanThreadKill (1 ms)

[  FAILED  ] PortTest.EventAsyncSignalWaitSingle (3 ms)
[  FAILED  ] PortTest.CancelEventKey (2 ms)
[  FAILED  ] PortTest.CancelEventKeyAfter (1 ms)

[  FAILED  ] ProcessTest.GetRuntimeNoPermission (1 ms)
[  FAILED  ] ProcessTest.InfoReflectsProcessState (261 ms)
[  FAILED  ] ProcessTest.Suspend (14 ms)
[  FAILED  ] ProcessTest.SuspendMultipleThreads (15 ms)
[  FAILED  ] ProcessTest.SuspendBeforeCreatingThreads (35 ms)
[  FAILED  ] ProcessTest.SuspendBeforeStartingThreads (33 ms)
[  FAILED  ] ProcessTest.SuspendProcessThenThread (1 ms)
[  FAILED  ] ProcessTest.SuspendThreadThenProcess (1 ms)
[  FAILED  ] ProcessTest.SuspendThreadAndProcessBeforeStartingProcess (1 ms)
[  FAILED  ] ProcessTest.SuspendTwice (40 ms)
[  FAILED  ] ProcessTest.SuspendTwiceBeforeCreatingThreads (1 ms)
[  FAILED  ] ProcessTest.SuspendWithDyingThread (1 ms)
[  FAILED  ] ProcessTest.GetTaskRuntime (1 ms)
[  FAILED  ] ProcessTest.ProcessStartWriteThreadState (2 ms)
[  FAILED  ] ProcessTest.ForbidDestroyRootVmar (1 ms)
[  FAILED  ] ProcessTest.ProcessHwTraceContextIdProperty (249 ms)

[  FAILED  ] SocketTest.ReadIntoBadBuffer (1 ms)
[  FAILED  ] SocketTest.WriteFromBadBuffer (62 ms)

[  FAILED  ] Threads.InfoThreadStatsFails (123 ms)
[  FAILED  ] Threads.GetLastScheduledCpu (1 ms)
[  FAILED  ] Threads.GetInfoRuntime (2 ms)
[  FAILED  ] Threads.GetAffinity (1 ms)
[  FAILED  ] Threads.SuspendSingleWaitAsyncSignalDelivery (3 ms)
[  FAILED  ] Threads.SuspendRepeatingWaitAsyncSignalDelivery (1 ms)
[  FAILED  ] Threads.WritingGeneralRegisterState (68 ms)
[  FAILED  ] Threads.WritingSingleStepState (63 ms)
[  FAILED  ] Threads.WritingFpRegisterState (68 ms)
[  FAILED  ] Threads.WritingVectorRegisterState (69 ms)
[  FAILED  ] Threads.WritingVectorRegisterState_UnsupportedFieldsIgnored (68 ms)
[  FAILED  ] Threads.WriteThreadStateWithInvalidMxcsrIsInvalidArgs (69 ms)
[  FAILED  ] Threads.ThreadLocalRegisterState (68 ms)
[  FAILED  ] Threads.NoncanonicalRipAddressSyscall (61 ms)
[  FAILED  ] Threads.X86AcFlagUserCopy (61 ms)

[  FAILED  ] Vmar.MapInUppderLimitTest (1 ms)
[  FAILED  ] Vmar.AllocateUnsatisfiableTest (1 ms)
[  FAILED  ] Vmar.DestroyedVmarTest (63 ms)
[  FAILED  ] Vmar.AlignmentVmarMapTest (2 ms)
[  FAILED  ] Vmar.AlignmentVmarAllocateTest (2 ms)
[  FAILED  ] Vmar.VmarMapRangeOffsetTest (62 ms)
[  FAILED  ] Vmar.OvermappingTest (1 ms)
[  FAILED  ] Vmar.InvalidArgsTest (137 ms)
[  FAILED  ] Vmar.RightsDropTest (67 ms)
[  FAILED  ] Vmar.ProtectTest (68 ms)
[  FAILED  ] Vmar.ProtectSplitTest (3 ms)
[  FAILED  ] Vmar.ProtectMultipleTest (68 ms)
[  FAILED  ] Vmar.RangeOpCommitVmoPages (71 ms)
[  FAILED  ] Vmar.RangeOpMapRange (62 ms)
[  FAILED  ] Vmar.PartialUnmapAndRead (2 ms)
[  FAILED  ] Vmar.PartialUnmapAndWrite (2 ms)
[  FAILED  ] Vmar.PartialUnmapWithVmarOffset (64 ms)

[  FAILED  ] VmoClone2TestCase.ManyCloneMappingOffset (2 ms)
[  FAILED  ] VmoClone2TestCase.NoPhysical (0 ms)
[  FAILED  ] VmoClone2TestCase.NoSnapshotPager (1 ms)

[  FAILED  ] VmoSliceTestCase.Pin (63 ms)

[  FAILED  ] VmoTestCase.Info (2 ms)
[  FAILED  ] VmoTestCase.Rights (205 ms)
[  FAILED  ] VmoTestCase.PhysicalSlice (0 ms)
[  FAILED  ] VmoTestCase.DecommitMisaligned (1 ms)
[  FAILED  ] VmoTestCase.CompressedContiguous (63 ms)
[  FAILED  ] VmoTestCase.PinTests (139 ms)
[  FAILED  ] VmoTestCase.DecommitChildSliceTests (135 ms)

[  FAILED  ] DefaultExceptionHandlerTest.UnhandledPolicyException (122 ms)


```



## 错误 信息

```
1 ============================== MemoryMappingTest.AddressSpaceLimitsTest ==============================
[ RUN      ] MemoryMappingTest.AddressSpaceLimitsTest
../../zircon/system/utest/core/memory-mapping/memory-mapping.cc:62: Failure: Expected status is ZX_OK. vm_map
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : status
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/memory-mapping/memory-mapping.cc:69: Failure: Expected status == ZX_ERR_NO_MEMORY. vm_map
    Expected: (-4)
    Which is: -4
    Actual  : status
    Which is: -10
../../zircon/system/utest/core/memory-mapping/memory-mapping.cc:72: Failure: Expected zx_vmar_unmap(zx_vmar_root_self(), addr, page_size) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_vmar_unmap(zx_vmar_root_self(), addr, page_size)
    Which is: ZX_ERR_INVALID_ARGS(-10)
[  FAILED  ] MemoryMappingTest.AddressSpaceLimitsTest (8 ms)
============================== End ==============================


2 ============================== MemoryMappingTest.MmapProtTest ==============================
[ RUN      ] MemoryMappingTest.MmapProtTest
../../zircon/system/utest/core/memory-mapping/memory-mapping.cc:156: Failure: Expected addr != MAP_FAILED. mmap should have succeeded for PROT_NONE
    Expected: ((void*)-1)
    Which is: FF FF FF FF FF FF FF FF
    Actual  : addr
    Which is: FF FF FF FF FF FF FF FF
[  FAILED  ] MemoryMappingTest.MmapProtTest (1 ms)
============================== End ==============================


3 ============================== MemoryMappingTest.MprotectTest ==============================
[ RUN      ] MemoryMappingTest.MprotectTest
../../zircon/system/utest/core/memory-mapping/memory-mapping.cc:211: Failure: Exception was never raised. write to addr should have caused a crash
[  FAILED  ] MemoryMappingTest.MprotectTest (4 ms)
============================== End ==============================


4 ============================== JobGetInfoTest.InfoJobProcessesNullAvailSucceeds ==============================
[ RUN      ] JobGetInfoTest.InfoJobProcessesNullAvailSucceeds
../../zircon/system/utest/core/object-info/helper.h:191: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:179: Failure: Test registered fatal failures in (CheckNullAvailSuceeds<zx_koid_t>(ZX_INFO_JOB_PROCESSES, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobProcessesNullAvailSucceeds (3 ms)
============================== End ==============================


5 ============================== JobGetInfoTest.InfoJobProcessesNullActualSucceeds ==============================
[ RUN      ] JobGetInfoTest.InfoJobProcessesNullActualSucceeds
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:184: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_JOB_PROCESSES, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobProcessesNullActualSucceeds (3 ms)
============================== End ==============================


6 ============================== JobGetInfoTest.InfoJobProcessesNullActualAndAvailSucceeds ==============================
[ RUN      ] JobGetInfoTest.InfoJobProcessesNullActualAndAvailSucceeds
../../zircon/system/utest/core/object-info/helper.h:199: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:189: Failure: Test registered fatal failures in (CheckNullActualAndAvailSuceeds<zx_koid_t>(ZX_INFO_JOB_PROCESSES, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobProcessesNullActualAndAvailSucceeds (2 ms)
============================== End ==============================


7 ============================== JobGetInfoTest.InfoJobProcessesInvalidBufferPointerFails ==============================
[ RUN      ] JobGetInfoTest.InfoJobProcessesInvalidBufferPointerFails
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:194: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_JOB_PROCESSES, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobProcessesInvalidBufferPointerFails (1 ms)
============================== End ==============================


8 ============================== JobGetInfoTest.InfoJobProcessesBadActualgIsInvalidArg ==============================
[ RUN      ] JobGetInfoTest.InfoJobProcessesBadActualgIsInvalidArg
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:199: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_JOB_PROCESSES, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobProcessesBadActualgIsInvalidArg (2 ms)
============================== End ==============================


9 ============================== JobGetInfoTest.InfoJobProcessesBadAvailIsInvalidArg ==============================
[ RUN      ] JobGetInfoTest.InfoJobProcessesBadAvailIsInvalidArg
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:204: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_JOB_PROCESSES, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobProcessesBadAvailIsInvalidArg (2 ms)
============================== End ==============================


10 ============================== JobGetInfoTest.InfoJobChildrenNullAvailSucceeds ==============================
[ RUN      ] JobGetInfoTest.InfoJobChildrenNullAvailSucceeds
../../zircon/system/utest/core/object-info/helper.h:191: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:251: Failure: Test registered fatal failures in (CheckNullAvailSuceeds<zx_koid_t>(ZX_INFO_JOB_CHILDREN, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobChildrenNullAvailSucceeds (2 ms)
============================== End ==============================


11 ============================== JobGetInfoTest.InfoJobChildrenNullActualSucceeds ==============================
[ RUN      ] JobGetInfoTest.InfoJobChildrenNullActualSucceeds
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:256: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_JOB_CHILDREN, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobChildrenNullActualSucceeds (3 ms)
============================== End ==============================


12 ============================== JobGetInfoTest.InfoJobChildrenNullActualAndAvailSucceeds ==============================
[ RUN      ] JobGetInfoTest.InfoJobChildrenNullActualAndAvailSucceeds
../../zircon/system/utest/core/object-info/helper.h:199: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:261: Failure: Test registered fatal failures in (CheckNullActualAndAvailSuceeds<zx_koid_t>(ZX_INFO_JOB_CHILDREN, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobChildrenNullActualAndAvailSucceeds (2 ms)
============================== End ==============================


13 ============================== JobGetInfoTest.InfoJobChildrenInvalidBufferPointerFails ==============================
[ RUN      ] JobGetInfoTest.InfoJobChildrenInvalidBufferPointerFails
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:266: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_JOB_CHILDREN, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobChildrenInvalidBufferPointerFails (2 ms)
============================== End ==============================


14 ============================== JobGetInfoTest.InfoJobChildrenBadActualgIsInvalidArg ==============================
[ RUN      ] JobGetInfoTest.InfoJobChildrenBadActualgIsInvalidArg
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:271: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_JOB_CHILDREN, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobChildrenBadActualgIsInvalidArg (2 ms)
============================== End ==============================


15 ============================== JobGetInfoTest.InfoJobChildrenBadAvailIsInvalidArg ==============================
[ RUN      ] JobGetInfoTest.InfoJobChildrenBadAvailIsInvalidArg
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/job-object-info-test.cc:276: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_JOB_CHILDREN, 1, GetHandleProvider())). 
[  FAILED  ] JobGetInfoTest.InfoJobChildrenBadAvailIsInvalidArg (2 ms)
============================== End ==============================


16 ============================== JobGetInfoTest.InfoHandleBasicZeroSizedBufferFails ==============================
[ RUN      ] JobGetInfoTest.InfoHandleBasicZeroSizedBufferFails
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] JobGetInfoTest.InfoHandleBasicZeroSizedBufferFails (1 ms)
============================== End ==============================


17 ============================== ProcessGetInfoTest.InfoProcessMapsUnstartedSuceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsUnstartedSuceeds
[13.214546083s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/process-object-info-test.cc:221: Failure: Expected process.get_info(ZX_INFO_PROCESS_MAPS, &maps, 0, &actual, &avail) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : process.get_info(((zx_object_info_topic_t) 13u), &maps, 0, &actual, &avail)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsUnstartedSuceeds (2 ms)
============================== End ==============================


18 ============================== ProcessGetInfoTest.InfoProcessMapsSmokeTest ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsSmokeTest
[13.217190855s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/process-object-info-test.cc:237: Failure: Expected process.get_info(ZX_INFO_PROCESS_MAPS, static_cast<void*>(maps.get()), entry_count * sizeof(zx_info_maps_t), &actual, &avail) is Z
X_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : process.get_info(((zx_object_info_topic_t) 13u), static_cast<void*>(maps.get()), entry_count * sizeof(zx_info_maps_t), &actual, &avail)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsSmokeTest (2 ms)
============================== End ==============================


19 ============================== ProcessGetInfoTest.InfoProcessHandleStats ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessHandleStats
[13.219996009s ERROR 0 0:0] not supported info topic: ProcessHandleStats
../../zircon/system/utest/core/object-info/process-object-info-test.cc:349: Failure: Expected zx::process::self()->get_info(ZX_INFO_PROCESS_HANDLE_STATS, &info, sizeof(info), nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx::process::self()->get_info(((zx_object_info_topic_t) 21u), &info, sizeof(info), nullptr, nullptr)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleStats (2 ms)
============================== End ==============================


20 ============================== ProcessGetInfoTest.InfoProcessHandleTable ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessHandleTable
../../zircon/system/utest/core/object-info/process-object-info-test.cc:380: Failure: Expected process.get_info(ZX_INFO_HANDLE_TABLE, &handle_info, sizeof(handle_info), &actual, &avail) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : process.get_info(((zx_object_info_topic_t) 27u), &handle_info, sizeof(handle_info), &actual, &avail)
    Which is: ZX_ERR_INVALID_ARGS(-10)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTable (2 ms)
============================== End ==============================


21 ============================== ProcessGetInfoTest.InfoProcessHandleTableInsufficientRights ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessHandleTableInsufficientRights
../../zircon/system/utest/core/object-info/process-object-info-test.cc:407: Failure: Expected ZX_ERR_ACCESS_DENIED == selfie.get_info(ZX_INFO_HANDLE_TABLE, nullptr, 0, nullptr, &avail). 
    Expected: selfie.get_info(((zx_object_info_topic_t) 27u), nullptr, 0, nullptr, &avail)
    Which is: -10
    Actual  : (-30)
    Which is: -30
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableInsufficientRights (3 ms)
============================== End ==============================


22 ============================== ProcessGetInfoTest.InfoProcessHandleTableEmpty ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessHandleTableEmpty
../../zircon/system/utest/core/object-info/process-object-info-test.cc:420: Failure: Expected process.get_info(ZX_INFO_HANDLE_TABLE, &handle_info, sizeof(handle_info), &actual, &avail) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : process.get_info(((zx_object_info_topic_t) 27u), &handle_info, sizeof(handle_info), &actual, &avail)
    Which is: ZX_ERR_INVALID_ARGS(-10)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableEmpty (2 ms)
============================== End ==============================


23 ============================== ProcessGetInfoTest.InfoProcessHandleTableSelf ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessHandleTableSelf
../../zircon/system/utest/core/object-info/process-object-info-test.cc:430: Failure: Expected zx::process::self()->get_info(ZX_INFO_HANDLE_TABLE, nullptr, 0, nullptr, &avail) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx::process::self()->get_info(((zx_object_info_topic_t) 27u), nullptr, 0, nullptr, &avail)
    Which is: ZX_ERR_INVALID_ARGS(-10)
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableSelf (2 ms)
============================== End ==============================


24 ============================== ProcessGetInfoTest.InfoProcessHandleTableInvalidHandleFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessHandleTableInvalidHandleFails
../../zircon/system/utest/core/object-info/helper.h:54: Failure: Expected ZX_ERR_BAD_HANDLE == handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail). 
    Expected: handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: -10
    Actual  : (-11)
    Which is: -11
../../zircon/system/utest/core/object-info/process-object-info-test.cc:468: Failure: Test registered fatal failures in (CheckInvalidHandleFails<zx_info_handle_extended_t>( ZX_INFO_HANDLE_TABLE, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableInvalidHandleFails (3 ms)
============================== End ==============================


25 ============================== ProcessGetInfoTest.InfoProcessHandleTableNullAvailSuceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessHandleTableNullAvailSuceeds
../../zircon/system/utest/core/object-info/helper.h:191: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:473: Failure: Test registered fatal failures in (CheckNullAvailSuceeds<zx_info_handle_extended_t>( ZX_INFO_HANDLE_TABLE, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableNullAvailSuceeds (3 ms)
============================== End ==============================


26 ============================== ProcessGetInfoTest.InfoProcessHandleTableNullActualAvailSuceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessHandleTableNullActualAvailSuceeds
../../zircon/system/utest/core/object-info/helper.h:199: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:478: Failure: Test registered fatal failures in (CheckNullActualAndAvailSuceeds<zx_info_handle_extended_t>( ZX_INFO_HANDLE_TABLE, 1, GetHandleProvider())
). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableNullActualAvailSuceeds (3 ms)
============================== End ==============================


27 ============================== ProcessGetInfoTest.InfoProcessHandleTableInvalidBufferPointerFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessHandleTableInvalidBufferPointerFails
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:483: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_handle_extended_t>( ZX_INFO_HANDLE_TABLE, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessHandleTableInvalidBufferPointerFails (2 ms)
============================== End ==============================


28 ============================== ProcessGetInfoTest.InfoProcessMapsOnSelfFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsOnSelfFails
[13.250764034s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:41: Failure: Expected self.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : self.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:488: Failure: Test registered fatal failures in (CheckSelfInfoSuceeds<zx_info_maps_t>(ZX_INFO_PROCESS_MAPS, 1, process_provider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsOnSelfFails (3 ms)
============================== End ==============================


29 ============================== ProcessGetInfoTest.InfoProcessMapsInvalidHandleFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsInvalidHandleFails
[13.254577726s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:54: Failure: Expected ZX_ERR_BAD_HANDLE == handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail). 
    Expected: handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: -2
    Actual  : (-11)
    Which is: -11
../../zircon/system/utest/core/object-info/process-object-info-test.cc:493: Failure: Test registered fatal failures in (CheckInvalidHandleFails<zx_info_maps_t>(ZX_INFO_PROCESS_MAPS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsInvalidHandleFails (3 ms)
============================== End ==============================


30 ============================== ProcessGetInfoTest.InfoProcessMapsNullAvailSucceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsNullAvailSucceeds
[13.258295483s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:191: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:498: Failure: Test registered fatal failures in (CheckNullAvailSuceeds<zx_info_maps_t>(ZX_INFO_PROCESS_MAPS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsNullAvailSucceeds (3 ms)
============================== End ==============================


31 ============================== ProcessGetInfoTest.InfoProcessMapsNullActualSucceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsNullActualSucceeds
[13.262283246s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:503: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_maps_t>(ZX_INFO_PROCESS_MAPS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsNullActualSucceeds (7 ms)
============================== End ==============================


32 ============================== ProcessGetInfoTest.InfoProcessMapsNullActualAndAvailSucceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsNullActualAndAvailSucceeds
[13.270050467s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:199: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:508: Failure: Test registered fatal failures in (CheckNullActualAndAvailSuceeds<zx_info_maps_t>(ZX_INFO_PROCESS_MAPS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsNullActualAndAvailSucceeds (8 ms)
============================== End ==============================


33 ============================== ProcessGetInfoTest.InfoProcessMapsInvalidBufferPointerFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsInvalidBufferPointerFails
[13.279992654s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:513: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_maps_t>(ZX_INFO_PROCESS_MAPS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsInvalidBufferPointerFails (3 ms)
============================== End ==============================


34 ============================== ProcessGetInfoTest.InfoProcessMapsBadActualgIsInvalidArg ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsBadActualgIsInvalidArg
[13.283894481s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:518: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_maps_t>(ZX_INFO_PROCESS_MAPS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsBadActualgIsInvalidArg (4 ms)
============================== End ==============================


35 ============================== ProcessGetInfoTest.InfoProcessMapsBadAvailIsInvalidArg ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsBadAvailIsInvalidArg
[13.288877468s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:523: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_maps_t>(ZX_INFO_PROCESS_MAPS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsBadAvailIsInvalidArg (4 ms)
============================== End ==============================


36 ============================== ProcessGetInfoTest.InfoProcessMapsZeroSizedBufferIsOk ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsZeroSizedBufferIsOk
[13.293340598s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:138: Failure: Expected handle.get_info(topic, &entry, 0, &actual, &avail) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, &entry, 0, &actual, &avail)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/helper.h:139: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsZeroSizedBufferIsOk (2 ms)
============================== End ==============================


37 ============================== ProcessGetInfoTest.InfoProcessMapsSmallBufferIsOk ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsSmallBufferIsOk
[13.296296198s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:168: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/helper.h:170: Failure: Expected actual == 1u. 
    Expected: 1u
    Which is: 1
    Actual  : actual
    Which is: 12297829382473034410
../../zircon/system/utest/core/object-info/helper.h:171: Failure: Expected avail > actual. 
    Expected: actual
    Which is: 12297829382473034410
    Actual  : avail
    Which is: 12297829382473034410
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsSmallBufferIsOk (5 ms)
============================== End ==============================


38 ============================== ProcessGetInfoTest.InfoProcessMapsPartiallyUnmappedBufferIsInvalidArgs ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsPartiallyUnmappedBufferIsInvalidArgs
[13.303338934s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:245: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * 4, &actual, &avail) is error_status. 
    Expected: error_status
    Which is: ZX_ERR_INVALID_ARGS(-10)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * 4, &actual, &avail)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsPartiallyUnmappedBufferIsInvalidArgs (5 ms)
============================== End ==============================


39 ============================== ProcessGetInfoTest.InfoProcessMapsRequiresInspectRights ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessMapsRequiresInspectRights
[13.307678501s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/object-info/helper.h:105: Failure: Expected ZX_ERR_ACCESS_DENIED == unpriviledged_handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail). 
    Expected: unpriviledged_handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: -2
    Actual  : (-30)
    Which is: -30
[  FAILED  ] ProcessGetInfoTest.InfoProcessMapsRequiresInspectRights (2 ms)
============================== End ==============================


40 ============================== ProcessGetInfoTest.InfoProcessVmosSmokeTest ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosSmokeTest
[13.311928266s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/process-object-info-test.cc:641: Failure: Expected saw_vmo == static_cast<uint32_t>(1ull << test_info.num_vmos) - 1. 
    Expected: static_cast<uint32_t>(1ull << test_info.num_vmos) - 1
    Which is: 3
    Actual  : saw_vmo
    Which is: 0
[13.315532251s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/process-object-info-test.cc:651: Failure: Expected actual_2 < available_2. 
    Expected: available_2
    Which is: 0
    Actual  : actual_2
    Which is: 0
../../zircon/system/utest/core/object-info/process-object-info-test.cc:658: Failure: Expected actual_2 > 3u. 
    Expected: 3u
    Which is: 3
    Actual  : actual_2
    Which is: 0
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosSmokeTest (7 ms)
============================== End ==============================


41 ============================== ProcessGetInfoTest.InfoProcessVmosInvalidHandleFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosInvalidHandleFails
[13.320259461s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:54: Failure: Expected ZX_ERR_BAD_HANDLE == handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail). 
    Expected: handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: 0
    Actual  : (-11)
    Which is: -11
../../zircon/system/utest/core/object-info/process-object-info-test.cc:686: Failure: Test registered fatal failures in (CheckInvalidHandleFails<zx_info_vmo_t>(ZX_INFO_PROCESS_VMOS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosInvalidHandleFails (2 ms)
============================== End ==============================


42 ============================== ProcessGetInfoTest.InfoProcessVmosNullAvailSucceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosNullAvailSucceeds
[13.323433573s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:191: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:691: Failure: Test registered fatal failures in (CheckNullAvailSuceeds<zx_info_vmo_t>(ZX_INFO_PROCESS_VMOS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosNullAvailSucceeds (7 ms)
============================== End ==============================


43 ============================== ProcessGetInfoTest.InfoProcessVmosNullActualSucceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosNullActualSucceeds
[13.33089779s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:696: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_vmo_t>(ZX_INFO_PROCESS_VMOS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosNullActualSucceeds (2 ms)
============================== End ==============================


44 ============================== ProcessGetInfoTest.InfoProcessVmosNullActualAndAvailSucceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosNullActualAndAvailSucceeds
[13.333971035s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:199: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:701: Failure: Test registered fatal failures in ( CheckNullActualAndAvailSuceeds<zx_info_vmo_t>(ZX_INFO_PROCESS_VMOS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosNullActualAndAvailSucceeds (3 ms)
============================== End ==============================


45 ============================== ProcessGetInfoTest.InfoProcessVmosInvalidBufferPointerFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosInvalidBufferPointerFails
[13.337624253s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:706: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_vmo_t>(ZX_INFO_PROCESS_VMOS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosInvalidBufferPointerFails (3 ms)
============================== End ==============================


46 ============================== ProcessGetInfoTest.InfoProcessVmosBadActualgIsInvalidArg ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosBadActualgIsInvalidArg
[13.341855633s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:711: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_vmo_t>(ZX_INFO_PROCESS_VMOS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosBadActualgIsInvalidArg (2 ms)
============================== End ==============================


47 ============================== ProcessGetInfoTest.InfoProcessVmosBadAvailIsInvalidArg ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosBadAvailIsInvalidArg
[13.3451639s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:716: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_vmo_t>(ZX_INFO_PROCESS_VMOS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosBadAvailIsInvalidArg (2 ms)
============================== End ==============================


48 ============================== ProcessGetInfoTest.InfoProcessVmosZeroSizedBufferIsOk ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosZeroSizedBufferIsOk
[13.348475147s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:140: Failure: Expected avail > 0u. 
    Expected: 0u
    Which is: 0
    Actual  : avail
    Which is: 0
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosZeroSizedBufferIsOk (1 ms)
============================== End ==============================


49 ============================== ProcessGetInfoTest.InfoProcessVmosSmallBufferIsOk ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosSmallBufferIsOk
[13.351499532s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:170: Failure: Expected actual == 1u. 
    Expected: 1u
    Which is: 1
    Actual  : actual
    Which is: 0
../../zircon/system/utest/core/object-info/helper.h:171: Failure: Expected avail > actual. 
    Expected: actual
    Which is: 0
    Actual  : avail
    Which is: 0
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosSmallBufferIsOk (3 ms)
============================== End ==============================


50 ============================== ProcessGetInfoTest.InfoProcessVmosPartiallyUnmappedBufferIsInvalidArgs ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosPartiallyUnmappedBufferIsInvalidArgs
[13.355097436s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:245: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * 4, &actual, &avail) is error_status. 
    Expected: error_status
    Which is: ZX_ERR_INVALID_ARGS(-10)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * 4, &actual, &avail)
    Which is: ZX_OK(0)
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosPartiallyUnmappedBufferIsInvalidArgs (3 ms)
============================== End ==============================


51 ============================== ProcessGetInfoTest.InfoProcessVmosRequiresInspectRights ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosRequiresInspectRights
[13.35869607s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:105: Failure: Expected ZX_ERR_ACCESS_DENIED == unpriviledged_handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail). 
    Expected: unpriviledged_handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: 0
    Actual  : (-30)
    Which is: -30
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosRequiresInspectRights (2 ms)
============================== End ==============================


52 ============================== ProcessGetInfoTest.InfoProcessVmosJobHandleIsBadHandle ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosJobHandleIsBadHandle
[13.360879673s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:66: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail) is not ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:743: Failure: Test registered fatal failures in CheckWrongHandleTypeFails<zx_info_vmo_t>(ZX_INFO_PROCESS_VMOS, 32, job_provider). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosJobHandleIsBadHandle (2 ms)
============================== End ==============================


53 ============================== ProcessGetInfoTest.InfoProcessVmosThreadHandleIsBadHandle ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessVmosThreadHandleIsBadHandle
[13.364152513s ERROR 0 0:0] A dummy implementation for utest Bti.NoDelayedUnpin, it does not check the reture value
../../zircon/system/utest/core/object-info/helper.h:66: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail) is not ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:748: Failure: Test registered fatal failures in CheckWrongHandleTypeFails<zx_info_vmo_t>(ZX_INFO_PROCESS_VMOS, 32, thread_provider). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessVmosThreadHandleIsBadHandle (3 ms)
============================== End ==============================


54 ============================== ProcessGetInfoTest.InfoHandleBasicZeroSizedFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoHandleBasicZeroSizedFails
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] ProcessGetInfoTest.InfoHandleBasicZeroSizedFails (1 ms)
============================== End ==============================


55 ============================== ProcessGetInfoTest.InfoProcessZeroSizedBufferFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessZeroSizedBufferFails
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] ProcessGetInfoTest.InfoProcessZeroSizedBufferFails (1 ms)
============================== End ==============================


56 ============================== ProcessGetInfoTest.InfoProcessThreadsNullAvailSucceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessThreadsNullAvailSucceeds
../../zircon/system/utest/core/object-info/helper.h:191: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:869: Failure: Test registered fatal failures in (CheckNullAvailSuceeds<zx_koid_t>(ZX_INFO_PROCESS_THREADS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsNullAvailSucceeds (2 ms)
============================== End ==============================


57 ============================== ProcessGetInfoTest.InfoProcessThreadsNullActualSucceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessThreadsNullActualSucceeds
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:874: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_PROCESS_THREADS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsNullActualSucceeds (3 ms)
============================== End ==============================


58 ============================== ProcessGetInfoTest.InfoProcessThreadsNullActualAndAvailSucceeds ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessThreadsNullActualAndAvailSucceeds
../../zircon/system/utest/core/object-info/helper.h:199: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:879: Failure: Test registered fatal failures in (CheckNullActualAndAvailSuceeds<zx_koid_t>(ZX_INFO_PROCESS_THREADS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsNullActualAndAvailSucceeds (3 ms)
============================== End ==============================


59 ============================== ProcessGetInfoTest.InfoProcessThreadsInvalidBufferPointerFails ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessThreadsInvalidBufferPointerFails
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:884: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_PROCESS_THREADS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsInvalidBufferPointerFails (2 ms)
============================== End ==============================


60 ============================== ProcessGetInfoTest.InfoProcessThreadsBadActualgIsInvalidArg ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessThreadsBadActualgIsInvalidArg
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:889: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_PROCESS_THREADS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsBadActualgIsInvalidArg (2 ms)
============================== End ==============================


61 ============================== ProcessGetInfoTest.InfoProcessThreadsBadAvailIsInvalidArg ==============================
[ RUN      ] ProcessGetInfoTest.InfoProcessThreadsBadAvailIsInvalidArg
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/object-info/process-object-info-test.cc:894: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_koid_t>(ZX_INFO_PROCESS_THREADS, 1, GetHandleProvider())). 
[  FAILED  ] ProcessGetInfoTest.InfoProcessThreadsBadAvailIsInvalidArg (3 ms)
============================== End ==============================


62 ============================== TaskGetInfoTest.InfoTaskStatsZeroSizedBufferIsTooSmall ==============================
[ RUN      ] TaskGetInfoTest.InfoTaskStatsZeroSizedBufferIsTooSmall
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] TaskGetInfoTest.InfoTaskStatsZeroSizedBufferIsTooSmall (1 ms)
============================== End ==============================


63 ============================== TaskGetInfoTest.InfoTaskRuntimeInvalidHandle ==============================
[ RUN      ] TaskGetInfoTest.InfoTaskRuntimeInvalidHandle
../../zircon/system/utest/core/object-info/helper.h:54: Failure: Expected ZX_ERR_BAD_HANDLE == handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail). 
    Expected: handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: -10
    Actual  : (-11)
    Which is: -11
../../zircon/system/utest/core/object-info/task-object-info-test.cc:124: Failure: Test registered fatal failures in CheckInvalidHandleFails<zx_info_task_runtime_t>(ZX_INFO_TASK_RUNTIME, 1, thread_provider). 
[  FAILED  ] TaskGetInfoTest.InfoTaskRuntimeInvalidHandle (4 ms)
============================== End ==============================


64 ============================== ThreadGetInfoTest.InfoHandleBasicZeroSizedBufferFails ==============================
[ RUN      ] ThreadGetInfoTest.InfoHandleBasicZeroSizedBufferFails
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] ThreadGetInfoTest.InfoHandleBasicZeroSizedBufferFails (1 ms)
============================== End ==============================


65 ============================== ThreadGetInfoTest.InfoHandleCountZeroSizedBufferFails ==============================
[ RUN      ] ThreadGetInfoTest.InfoHandleCountZeroSizedBufferFails
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] ThreadGetInfoTest.InfoHandleCountZeroSizedBufferFails (1 ms)
============================== End ==============================


66 ============================== ThreadGetInfoTest.InfoThreadZeroSizedBufferFails ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadZeroSizedBufferFails
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] ThreadGetInfoTest.InfoThreadZeroSizedBufferFails (1 ms)
============================== End ==============================


67 ============================== ThreadGetInfoTest.InfoThreadStatsOnSelfSuceeds ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadStatsOnSelfSuceeds
[13.457990969s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/object-info/helper.h:41: Failure: Expected self.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : self.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/thread-object-info-test.cc:180: Failure: Test registered fatal failures in (CheckSelfInfoSuceeds<zx_info_thread_stats_t>(ZX_INFO_THREAD_STATS, 1, thread_provider())). 
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsOnSelfSuceeds (2 ms)
============================== End ==============================


68 ============================== ThreadGetInfoTest.InfoThreadStatsInvalidHandleFails ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadStatsInvalidHandleFails
[13.460960124s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/object-info/helper.h:54: Failure: Expected ZX_ERR_BAD_HANDLE == handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail). 
    Expected: handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &actual, &avail)
    Which is: -2
    Actual  : (-11)
    Which is: -11
../../zircon/system/utest/core/object-info/thread-object-info-test.cc:185: Failure: Test registered fatal failures in (CheckInvalidHandleFails<zx_info_thread_stats_t>(ZX_INFO_THREAD_STATS, 1, thread_provider)). 
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsInvalidHandleFails (2 ms)
============================== End ==============================


69 ============================== ThreadGetInfoTest.InfoThreadStatsNullAvailSucceeds ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadStatsNullAvailSucceeds
[13.46388288s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/object-info/helper.h:191: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, &tmp, nullptr)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/thread-object-info-test.cc:190: Failure: Test registered fatal failures in (CheckNullAvailSuceeds<zx_info_thread_stats_t>(ZX_INFO_THREAD_STATS, 1, thread_provider)). 
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsNullAvailSucceeds (3 ms)
============================== End ==============================


70 ============================== ThreadGetInfoTest.InfoThreadStatsNullActualSucceeds ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadStatsNullActualSucceeds
[13.467785937s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/thread-object-info-test.cc:195: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_thread_stats_t>(ZX_INFO_THREAD_STATS, 1, thread_provider)). 
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsNullActualSucceeds (4 ms)
============================== End ==============================


71 ============================== ThreadGetInfoTest.InfoThreadStatsNullActualAndAvailSucceeds ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadStatsNullActualAndAvailSucceeds
[13.472026935s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/object-info/helper.h:199: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, nullptr)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/thread-object-info-test.cc:200: Failure: Test registered fatal failures in (CheckNullActualAndAvailSuceeds<zx_info_thread_stats_t>( ZX_INFO_THREAD_STATS, 1, thread_provider)). 
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsNullActualAndAvailSucceeds (3 ms)
============================== End ==============================


72 ============================== ThreadGetInfoTest.InfoThreadStatsInvalidBufferPointerFails ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadStatsInvalidBufferPointerFails
[13.475472068s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/thread-object-info-test.cc:205: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_thread_stats_t>(ZX_INFO_THREAD_STATS, 1, thread_provider)). 
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsInvalidBufferPointerFails (2 ms)
============================== End ==============================


73 ============================== ThreadGetInfoTest.InfoThreadStatsBadActualgIsInvalidArg ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadStatsBadActualgIsInvalidArg
[13.478126329s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/thread-object-info-test.cc:210: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_thread_stats_t>(ZX_INFO_THREAD_STATS, 1, thread_provider)). 
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsBadActualgIsInvalidArg (2 ms)
============================== End ==============================


74 ============================== ThreadGetInfoTest.InfoThreadStatsBadAvailIsInvalidArg ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadStatsBadAvailIsInvalidArg
[13.481763753s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/object-info/helper.h:181: Failure: Expected handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : handle.get_info(topic, entries, sizeof(EntryType) * entry_count, nullptr, &tmp)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
../../zircon/system/utest/core/object-info/thread-object-info-test.cc:215: Failure: Test registered fatal failures in (CheckNullActualSuceeds<zx_info_thread_stats_t>(ZX_INFO_THREAD_STATS, 1, thread_provider)). 
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsBadAvailIsInvalidArg (3 ms)
============================== End ==============================


75 ============================== ThreadGetInfoTest.InfoThreadStatsZeroSizedBufferFails ==============================
[ RUN      ] ThreadGetInfoTest.InfoThreadStatsZeroSizedBufferFails
[13.485030093s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/object-info/helper.h:121: Failure: Expected ZX_ERR_BUFFER_TOO_SMALL == handle.get_info(topic, &entry, 0, &actual, &avail). 
    Expected: handle.get_info(topic, &entry, 0, &actual, &avail)
    Which is: -2
    Actual  : (-15)
    Which is: -15
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] ThreadGetInfoTest.InfoThreadStatsZeroSizedBufferFails (2 ms)
============================== End ==============================


76 ============================== VmarGetInfoTest.InfoHandleBasicZeroSizedBufferFails ==============================
[ RUN      ] VmarGetInfoTest.InfoHandleBasicZeroSizedBufferFails
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] VmarGetInfoTest.InfoHandleBasicZeroSizedBufferFails (1 ms)
============================== End ==============================


77 ============================== VmarGetInfoTest.InfoVmarZeroSizedBufferFails ==============================
[ RUN      ] VmarGetInfoTest.InfoVmarZeroSizedBufferFails
../../zircon/system/utest/core/object-info/helper.h:122: Failure: Expected actual == 0u. 
    Expected: 0u
    Which is: 0
    Actual  : actual
    Which is: 12297829382473034410
[  FAILED  ] VmarGetInfoTest.InfoVmarZeroSizedBufferFails (0 ms)
============================== End ==============================


78 ============================== Pager.SinglePageTest_vmar ==============================
[ RUN      ] Pager.SinglePageTest_vmar
[13.53928307s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:50: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SinglePageTest_vmar (1 ms)
============================== End ==============================


79 ============================== Pager.SinglePageTest_vmo ==============================
[ RUN      ] Pager.SinglePageTest_vmo
[13.541132019s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:50: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SinglePageTest_vmo (1 ms)
============================== End ==============================


80 ============================== Pager.UncommittedSinglePageTest_vmar ==============================
[ RUN      ] Pager.UncommittedSinglePageTest_vmar
[13.543782295s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:70: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.UncommittedSinglePageTest_vmar (2 ms)
============================== End ==============================


81 ============================== Pager.UncommittedSinglePageTest_vmo ==============================
[ RUN      ] Pager.UncommittedSinglePageTest_vmo
[13.546144694s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:70: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.UncommittedSinglePageTest_vmo (1 ms)
============================== End ==============================


82 ============================== Pager.PresupplyTest_vmar ==============================
[ RUN      ] Pager.PresupplyTest_vmar
[13.548027007s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:96: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.PresupplyTest_vmar (1 ms)
============================== End ==============================


83 ============================== Pager.PresupplyTest_vmo ==============================
[ RUN      ] Pager.PresupplyTest_vmo
[13.549360083s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:96: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.PresupplyTest_vmo (1 ms)
============================== End ==============================


84 ============================== Pager.EarlySupplyTest_vmar ==============================
[ RUN      ] Pager.EarlySupplyTest_vmar
[13.550765372s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:117: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.EarlySupplyTest_vmar (1 ms)
============================== End ==============================


85 ============================== Pager.EarlySupplyTest_vmo ==============================
[ RUN      ] Pager.EarlySupplyTest_vmo
[13.552433607s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:117: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.EarlySupplyTest_vmo (1 ms)
============================== End ==============================


86 ============================== Pager.SequentialMultipageTest_vmar ==============================
[ RUN      ] Pager.SequentialMultipageTest_vmar
[13.553784736s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:144: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SequentialMultipageTest_vmar (1 ms)
============================== End ==============================


87 ============================== Pager.SequentialMultipageTest_vmo ==============================
[ RUN      ] Pager.SequentialMultipageTest_vmo
[13.556006543s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:144: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SequentialMultipageTest_vmo (1 ms)
============================== End ==============================


88 ============================== Pager.ConcurrentMultipageAccessTest_vmar ==============================
[ RUN      ] Pager.ConcurrentMultipageAccessTest_vmar
[13.558693871s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:166: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ConcurrentMultipageAccessTest_vmar (2 ms)
============================== End ==============================


89 ============================== Pager.ConcurrentMultipageAccessTest_vmo ==============================
[ RUN      ] Pager.ConcurrentMultipageAccessTest_vmo
[13.560734871s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:166: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ConcurrentMultipageAccessTest_vmo (1 ms)
============================== End ==============================


90 ============================== Pager.ConcurrentOverlappingAccessTest_vmar ==============================
[ RUN      ] Pager.ConcurrentOverlappingAccessTest_vmar
[13.562146802s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:189: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ConcurrentOverlappingAccessTest_vmar (1 ms)
============================== End ==============================


91 ============================== Pager.ConcurrentOverlappingAccessTest_vmo ==============================
[ RUN      ] Pager.ConcurrentOverlappingAccessTest_vmo
[13.563514675s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:189: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ConcurrentOverlappingAccessTest_vmo (0 ms)
============================== End ==============================


92 ============================== Pager.BulkSingleSupplyTest_vmar ==============================
[ RUN      ] Pager.BulkSingleSupplyTest_vmar
[13.564630924s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:219: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.BulkSingleSupplyTest_vmar (1 ms)
============================== End ==============================


93 ============================== Pager.BulkSingleSupplyTest_vmo ==============================
[ RUN      ] Pager.BulkSingleSupplyTest_vmo
[13.566241559s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:219: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.BulkSingleSupplyTest_vmo (1 ms)
============================== End ==============================


94 ============================== Pager.BulkOddLengthSupplyTest_vmar ==============================
[ RUN      ] Pager.BulkOddLengthSupplyTest_vmar
[13.567926612s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:244: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.BulkOddLengthSupplyTest_vmar (2 ms)
============================== End ==============================


95 ============================== Pager.BulkOddLengthSupplyTest_vmo ==============================
[ RUN      ] Pager.BulkOddLengthSupplyTest_vmo
[13.570248736s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:244: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.BulkOddLengthSupplyTest_vmo (1 ms)
============================== End ==============================


96 ============================== Pager.BulkOddOffsetSupplyTest_vmar ==============================
[ RUN      ] Pager.BulkOddOffsetSupplyTest_vmar
[13.572150537s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:244: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.BulkOddOffsetSupplyTest_vmar (1 ms)
============================== End ==============================


97 ============================== Pager.BulkOddOffsetSupplyTest_vmo ==============================
[ RUN      ] Pager.BulkOddOffsetSupplyTest_vmo
[13.573965179s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:244: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.BulkOddOffsetSupplyTest_vmo (1 ms)
============================== End ==============================


98 ============================== Pager.OverlapSupplyTest_vmar ==============================
[ RUN      ] Pager.OverlapSupplyTest_vmar
[13.575355721s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:293: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.OverlapSupplyTest_vmar (1 ms)
============================== End ==============================


99 ============================== Pager.OverlapSupplyTest_vmo ==============================
[ RUN      ] Pager.OverlapSupplyTest_vmo
[13.576943726s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:293: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.OverlapSupplyTest_vmo (1 ms)
============================== End ==============================


100 ============================== Pager.ManyRequestTest_vmar ==============================
[ RUN      ] Pager.ManyRequestTest_vmar
[13.578284384s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:323: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ManyRequestTest_vmar (1 ms)
============================== End ==============================


101 ============================== Pager.ManyRequestTest_vmo ==============================
[ RUN      ] Pager.ManyRequestTest_vmo
[13.579839368s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:323: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ManyRequestTest_vmo (1 ms)
============================== End ==============================


102 ============================== Pager.SuccessiveVmoTest ==============================
[ RUN      ] Pager.SuccessiveVmoTest
[13.581995633s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:348: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SuccessiveVmoTest (4 ms)
============================== End ==============================


103 ============================== Pager.MultipleConcurrentVmoTest ==============================
[ RUN      ] Pager.MultipleConcurrentVmoTest
[13.586981331s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:373: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.MultipleConcurrentVmoTest (1 ms)
============================== End ==============================


104 ============================== Pager.VmarUnmapTest ==============================
[ RUN      ] Pager.VmarUnmapTest
[13.58911556s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:401: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.VmarUnmapTest (1 ms)
============================== End ==============================


105 ============================== Pager.VmarRemapTest ==============================
[ RUN      ] Pager.VmarRemapTest
[13.590755031s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:421: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.VmarRemapTest (1 ms)
============================== End ==============================


106 ============================== Pager.VmarMapRangeTest ==============================
[ RUN      ] Pager.VmarMapRangeTest
[13.5926024s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:459: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.VmarMapRangeTest (2 ms)
============================== End ==============================


107 ============================== Pager.ReadResizeTest_vmar ==============================
[ RUN      ] Pager.ReadResizeTest_vmar
[13.595307783s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:508: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadResizeTest_vmar (2 ms)
============================== End ==============================


108 ============================== Pager.ReadResizeTest_vmo ==============================
[ RUN      ] Pager.ReadResizeTest_vmo
[13.597875918s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:508: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadResizeTest_vmo (1 ms)
============================== End ==============================


109 ============================== Pager.SuspendReadTest_vmar ==============================
[ RUN      ] Pager.SuspendReadTest_vmar
[13.599265583s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:532: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SuspendReadTest_vmar (1 ms)
============================== End ==============================


110 ============================== Pager.SuspendReadTest_vmo ==============================
[ RUN      ] Pager.SuspendReadTest_vmo
[13.600643027s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:532: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SuspendReadTest_vmo (1 ms)
============================== End ==============================


111 ============================== Pager.VmoInfoPagerTest ==============================
[ RUN      ] Pager.VmoInfoPagerTest
[13.60195992s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:559: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.VmoInfoPagerTest (1 ms)
============================== End ==============================


112 ============================== Pager.DetachPageCompleteTest ==============================
[ RUN      ] Pager.DetachPageCompleteTest
[13.603649155s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:580: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.DetachPageCompleteTest (1 ms)
============================== End ==============================


113 ============================== Pager.ClosePageCompleteTest ==============================
[ RUN      ] Pager.ClosePageCompleteTest
[13.60543441s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:594: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ClosePageCompleteTest (2 ms)
============================== End ==============================


114 ============================== Pager.ReadCloseInterruptLateTest_vmar ==============================
[ RUN      ] Pager.ReadCloseInterruptLateTest_vmar
[13.608012848s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:609: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadCloseInterruptLateTest_vmar (2 ms)
============================== End ==============================


115 ============================== Pager.ReadCloseInterruptLateTest_vmo ==============================
[ RUN      ] Pager.ReadCloseInterruptLateTest_vmo
[13.610320369s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:609: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadCloseInterruptLateTest_vmo (1 ms)
============================== End ==============================


116 ============================== Pager.ReadDetachInterruptLateTest_vmar ==============================
[ RUN      ] Pager.ReadDetachInterruptLateTest_vmar
[13.611638148s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:609: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadDetachInterruptLateTest_vmar (1 ms)
============================== End ==============================


117 ============================== Pager.ReadDetachInterruptLateTest_vmo ==============================
[ RUN      ] Pager.ReadDetachInterruptLateTest_vmo
[13.612870093s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:609: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadDetachInterruptLateTest_vmo (1 ms)
============================== End ==============================


118 ============================== Pager.ReadCloseInterruptEarlyTest_vmar ==============================
[ RUN      ] Pager.ReadCloseInterruptEarlyTest_vmar
[13.614218887s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:645: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadCloseInterruptEarlyTest_vmar (1 ms)
============================== End ==============================


119 ============================== Pager.ReadCloseInterruptEarlyTest_vmo ==============================
[ RUN      ] Pager.ReadCloseInterruptEarlyTest_vmo
[13.6157532s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:645: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadCloseInterruptEarlyTest_vmo (0 ms)
============================== End ==============================


120 ============================== Pager.ReadDetachInterruptEarlyTest_vmar ==============================
[ RUN      ] Pager.ReadDetachInterruptEarlyTest_vmar
[13.616890702s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:645: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadDetachInterruptEarlyTest_vmar (1 ms)
============================== End ==============================


121 ============================== Pager.ReadDetachInterruptEarlyTest_vmo ==============================
[ RUN      ] Pager.ReadDetachInterruptEarlyTest_vmo
[13.61839839s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:645: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ReadDetachInterruptEarlyTest_vmo (1 ms)
============================== End ==============================


122 ============================== Pager.ClosePagerTest ==============================
[ RUN      ] Pager.ClosePagerTest
[13.620404223s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:681: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ClosePagerTest (1 ms)
============================== End ==============================


123 ============================== Pager.DetachClosePagerTest ==============================
[ RUN      ] Pager.DetachClosePagerTest
[13.622415673s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:702: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.DetachClosePagerTest (1 ms)
============================== End ==============================


124 ============================== Pager.ClosePortTest ==============================
[ RUN      ] Pager.ClosePortTest
[13.624049715s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:717: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ClosePortTest (1 ms)
============================== End ==============================


125 ============================== Pager.CloneReadFromCloneTest_vmar ==============================
[ RUN      ] Pager.CloneReadFromCloneTest_vmar
[13.625535417s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:740: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneReadFromCloneTest_vmar (1 ms)
============================== End ==============================


126 ============================== Pager.CloneReadFromCloneTest_vmo ==============================
[ RUN      ] Pager.CloneReadFromCloneTest_vmo
[13.627082205s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:740: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneReadFromCloneTest_vmo (0 ms)
============================== End ==============================


127 ============================== Pager.CloneReadFromParentTest_vmar ==============================
[ RUN      ] Pager.CloneReadFromParentTest_vmar
[13.628178965s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:765: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneReadFromParentTest_vmar (1 ms)
============================== End ==============================


128 ============================== Pager.CloneReadFromParentTest_vmo ==============================
[ RUN      ] Pager.CloneReadFromParentTest_vmo
[13.629594135s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:765: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneReadFromParentTest_vmo (1 ms)
============================== End ==============================


129 ============================== Pager.CloneSimultaneousReadTest_vmar ==============================
[ RUN      ] Pager.CloneSimultaneousReadTest_vmar
[13.631177158s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:797: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneSimultaneousReadTest_vmar (2 ms)
============================== End ==============================


130 ============================== Pager.CloneSimultaneousReadTest_vmo ==============================
[ RUN      ] Pager.CloneSimultaneousReadTest_vmo
[13.633906147s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:797: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneSimultaneousReadTest_vmo (1 ms)
============================== End ==============================


131 ============================== Pager.CloneSimultaneousChildReadTest_vmar ==============================
[ RUN      ] Pager.CloneSimultaneousChildReadTest_vmar
[13.636397414s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:830: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneSimultaneousChildReadTest_vmar (1 ms)
============================== End ==============================


132 ============================== Pager.CloneSimultaneousChildReadTest_vmo ==============================
[ RUN      ] Pager.CloneSimultaneousChildReadTest_vmo
[13.638233816s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:830: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneSimultaneousChildReadTest_vmo (1 ms)
============================== End ==============================


133 ============================== Pager.CloneWriteToCloneTest_vmar ==============================
[ RUN      ] Pager.CloneWriteToCloneTest_vmar
[13.639754338s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:867: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneWriteToCloneTest_vmar (1 ms)
============================== End ==============================


134 ============================== Pager.CloneWriteToCloneTest_vmo ==============================
[ RUN      ] Pager.CloneWriteToCloneTest_vmo
[13.641243057s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:867: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneWriteToCloneTest_vmo (1 ms)
============================== End ==============================


135 ============================== Pager.CloneDetachTest ==============================
[ RUN      ] Pager.CloneDetachTest
[13.642640978s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:898: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneDetachTest (1 ms)
============================== End ==============================


136 ============================== Pager.CloneCommitTest ==============================
[ RUN      ] Pager.CloneCommitTest
[13.644451761s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:925: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneCommitTest (2 ms)
============================== End ==============================


137 ============================== Pager.CloneSplitCommitTest ==============================
[ RUN      ] Pager.CloneSplitCommitTest
[13.646901155s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:949: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneSplitCommitTest (2 ms)
============================== End ==============================


138 ============================== Pager.CloneResizeCloneHazard ==============================
[ RUN      ] Pager.CloneResizeCloneHazard
[13.649924236s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:979: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneResizeCloneHazard (1 ms)
============================== End ==============================


139 ============================== Pager.CloneResizeParentOK ==============================
[ RUN      ] Pager.CloneResizeParentOK
[13.651746438s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1009: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneResizeParentOK (1 ms)
============================== End ==============================


140 ============================== Pager.CloneShrinkGrowParent ==============================
[ RUN      ] Pager.CloneShrinkGrowParent
[13.653607748s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1054: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CloneShrinkGrowParent (1 ms)
============================== End ==============================


141 ============================== Pager.SimpleCommitTest ==============================
[ RUN      ] Pager.SimpleCommitTest
[13.655435437s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1104: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SimpleCommitTest (1 ms)
============================== End ==============================


142 ============================== Pager.SplitCommitTest ==============================
[ RUN      ] Pager.SplitCommitTest
[13.657711201s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1125: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SplitCommitTest (2 ms)
============================== End ==============================


143 ============================== Pager.OverlapCommitTest ==============================
[ RUN      ] Pager.OverlapCommitTest
[13.66007801s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1150: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.OverlapCommitTest (2 ms)
============================== End ==============================


144 ============================== Pager.OverlapCommitSupplyTest ==============================
[ RUN      ] Pager.OverlapCommitSupplyTest
[13.662490256s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1178: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.OverlapCommitSupplyTest (1 ms)
============================== End ==============================


145 ============================== Pager.MultisupplyCommitTest ==============================
[ RUN      ] Pager.MultisupplyCommitTest
[13.66464778s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1221: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.MultisupplyCommitTest (1 ms)
============================== End ==============================


146 ============================== Pager.MulticommitSupplyTest ==============================
[ RUN      ] Pager.MulticommitSupplyTest
[13.666642316s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1244: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.MulticommitSupplyTest (1 ms)
============================== End ==============================


147 ============================== Pager.CommitRedundantSupplyTest ==============================
[ RUN      ] Pager.CommitRedundantSupplyTest
[13.668294073s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1272: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CommitRedundantSupplyTest (1 ms)
============================== End ==============================


148 ============================== Pager.ResizeCommitTest ==============================
[ RUN      ] Pager.ResizeCommitTest
[13.67050721s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1295: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.ResizeCommitTest (1 ms)
============================== End ==============================


149 ============================== Pager.SuspendCommitTest ==============================
[ RUN      ] Pager.SuspendCommitTest
[13.67238042s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1329: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SuspendCommitTest (2 ms)
============================== End ==============================


150 ============================== Pager.InvalidPagerCreate ==============================
[ RUN      ] Pager.InvalidPagerCreate
[13.674791389s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/pager/pager.cc:1357: Failure: Expected ZX_ERR_INVALID_ARGS == zx_pager_create(1, &handle). 
    Expected: zx_pager_create(1, &handle)
    Which is: -2
    Actual  : (-10)
    Which is: -10
[  FAILED  ] Pager.InvalidPagerCreate (1 ms)
============================== End ==============================


151 ============================== Pager.InvalidPagerCreateVmo ==============================
[ RUN      ] Pager.InvalidPagerCreateVmo
[13.676758335s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/pager/pager.cc:1363: Failure: Expected ZX_OK == zx::pager::create(0, &pager). 
    Expected: zx::pager::create(0, &pager)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Pager.InvalidPagerCreateVmo (3 ms)
============================== End ==============================


152 ============================== Pager.InvalidPagerDetachVmo ==============================
[ RUN      ] Pager.InvalidPagerDetachVmo
[13.680738157s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/pager/pager.cc:1403: Failure: Expected ZX_OK == zx::pager::create(0, &pager). 
    Expected: zx::pager::create(0, &pager)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Pager.InvalidPagerDetachVmo (2 ms)
============================== End ==============================


153 ============================== Pager.InvalidPagerSupplyPages ==============================
[ RUN      ] Pager.InvalidPagerSupplyPages
[13.683617601s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/pager/pager.cc:1435: Failure: Expected ZX_OK == zx::pager::create(0, &pager). 
    Expected: zx::pager::create(0, &pager)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Pager.InvalidPagerSupplyPages (2 ms)
============================== End ==============================


154 ============================== Pager.ResizeNonresizableVmo ==============================
[ RUN      ] Pager.ResizeNonresizableVmo
[13.686885961s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/pager/pager.cc:1598: Failure: Expected ZX_OK == zx::pager::create(0, &pager). 
    Expected: zx::pager::create(0, &pager)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Pager.ResizeNonresizableVmo (3 ms)
============================== End ==============================


155 ============================== Pager.DecommitTest ==============================
[ RUN      ] Pager.DecommitTest
[13.6902721s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/pager/pager.cc:1613: Failure: Expected ZX_OK == zx::pager::create(0, &pager). 
    Expected: zx::pager::create(0, &pager)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Pager.DecommitTest (2 ms)
============================== End ==============================


156 ============================== Pager.UncommittedSupply ==============================
[ RUN      ] Pager.UncommittedSupply
[13.693407327s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/pager/pager.cc:1633: Failure: Expected ZX_OK == zx::pager::create(0, &pager). 
    Expected: zx::pager::create(0, &pager)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Pager.UncommittedSupply (2 ms)
============================== End ==============================


157 ============================== Pager.InvalidPagerOpRange ==============================
[ RUN      ] Pager.InvalidPagerOpRange
[13.696380123s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/pager/pager.cc:1660: Failure: Expected ZX_OK == zx::pager::create(0, &pager). 
    Expected: zx::pager::create(0, &pager)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Pager.InvalidPagerOpRange (2 ms)
============================== End ==============================


158 ============================== Pager.FailSinglePage_vmar ==============================
[ RUN      ] Pager.FailSinglePage_vmar
[13.699339469s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1731: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.FailSinglePage_vmar (3 ms)
============================== End ==============================


159 ============================== Pager.FailSinglePage_vmo ==============================
[ RUN      ] Pager.FailSinglePage_vmo
[13.702083719s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1731: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.FailSinglePage_vmo (1 ms)
============================== End ==============================


160 ============================== Pager.FailExactRange ==============================
[ RUN      ] Pager.FailExactRange
[13.703345408s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1759: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.FailExactRange (1 ms)
============================== End ==============================


161 ============================== Pager.FailMultipleCommits ==============================
[ RUN      ] Pager.FailMultipleCommits
[13.705196143s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1783: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.FailMultipleCommits (1 ms)
============================== End ==============================


162 ============================== Pager.FailMultipleVmos ==============================
[ RUN      ] Pager.FailMultipleVmos
[13.707224161s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1837: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.FailMultipleVmos (2 ms)
============================== End ==============================


163 ============================== Pager.FailOverlappingRange ==============================
[ RUN      ] Pager.FailOverlappingRange
[13.709537966s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1880: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.FailOverlappingRange (1 ms)
============================== End ==============================


164 ============================== Pager.FailRedundant ==============================
[ RUN      ] Pager.FailRedundant
[13.711602012s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1919: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.FailRedundant (1 ms)
============================== End ==============================


165 ============================== Pager.FailAfterDetach ==============================
[ RUN      ] Pager.FailAfterDetach
[13.713212136s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1946: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.FailAfterDetach (1 ms)
============================== End ==============================


166 ============================== Pager.SupplyAfterFail ==============================
[ RUN      ] Pager.SupplyAfterFail
[13.714671587s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:1974: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.SupplyAfterFail (1 ms)
============================== End ==============================


167 ============================== Pager.FailErrorCode ==============================
[ RUN      ] Pager.FailErrorCode
[13.716381117s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:2013: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.FailErrorCode (1 ms)
============================== End ==============================


168 ============================== Pager.WritingZeroFork ==============================
[ RUN      ] Pager.WritingZeroFork
[13.717898803s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/pager/pager.cc:2076: Failure: Expected ZX_OK == zx::pager::create(0, &pager). 
    Expected: zx::pager::create(0, &pager)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Pager.WritingZeroFork (1 ms)
============================== End ==============================


169 ============================== Pager.CleanThreadKill ==============================
[ RUN      ] Pager.CleanThreadKill
[13.719354591s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
pager create failed with ZX_ERR_NOT_SUPPORTED
../../zircon/system/utest/core/pager/pager.cc:2120: Failure: Expected pager.Init() is true. 
    Expected: true
    Which is: 01
    Actual  : pager.Init()
    Which is: 00
[  FAILED  ] Pager.CleanThreadKill (1 ms)
============================== End ==============================


170 ============================== PortTest.EventAsyncSignalWaitSingle ==============================
[ RUN      ] PortTest.EventAsyncSignalWaitSingle
../../zircon/system/utest/core/port/ports.cc:204: Failure: Expected 20u == key_sum. 
    Expected: key_sum
    Which is: 10
    Actual  : 20u
    Which is: 20
[  FAILED  ] PortTest.EventAsyncSignalWaitSingle (3 ms)
============================== End ==============================


171 ============================== PortTest.CancelEventKey ==============================
[ RUN      ] PortTest.CancelEventKey
[13.948879809s ERROR 0 0:0] Skip PORT_CANCEL
[13.949157953s ERROR 0 0:0] Skip PORT_CANCEL
../../zircon/system/utest/core/port/ports.cc:359: Failure: Expected ZX_ERR_NOT_FOUND == port.cancel(event, 128u). 
    Expected: port.cancel(event, 128u)
    Which is: 0
    Actual  : (-25)
    Which is: -25
../../zircon/system/utest/core/port/ports.cc:361: Failure: Expected 2 == wait_count. 
    Expected: wait_count
    Which is: 4
    Actual  : 2
../../zircon/system/utest/core/port/ports.cc:362: Failure: Expected keys[0] + keys[2] == key_sum. 
    Expected: key_sum
    Which is: 161
    Actual  : keys[0] + keys[2]
    Which is: 135
[  FAILED  ] PortTest.CancelEventKey (2 ms)
============================== End ==============================


172 ============================== PortTest.CancelEventKeyAfter ==============================
[ RUN      ] PortTest.CancelEventKeyAfter
[13.951149284s ERROR 0 0:0] Skip PORT_CANCEL
[13.951286506s ERROR 0 0:0] Skip PORT_CANCEL
../../zircon/system/utest/core/port/ports.cc:403: Failure: Expected 1 == wait_count. 
    Expected: wait_count
    Which is: 3
    Actual  : 1
../../zircon/system/utest/core/port/ports.cc:404: Failure: Expected keys[0] == key_sum. 
    Expected: key_sum
    Which is: 134
    Actual  : keys[0]
    Which is: 128
[  FAILED  ] PortTest.CancelEventKeyAfter (1 ms)
============================== End ==============================


173 ============================== ProcessTest.GetRuntimeNoPermission ==============================
[ RUN      ] ProcessTest.GetRuntimeNoPermission
../../zircon/system/utest/core/process/process.cc:79: Failure: Expected proc.get_info(ZX_INFO_TASK_RUNTIME, &info, sizeof(info), nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : proc.get_info(((zx_object_info_topic_t) 30u), &info, sizeof(info), nullptr, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
[  FAILED  ] ProcessTest.GetRuntimeNoPermission (1 ms)
============================== End ==============================


174 ============================== ProcessTest.InfoReflectsProcessState ==============================
[ RUN      ] ProcessTest.InfoReflectsProcessState
../../zircon/system/utest/core/process/process.cc:343: Failure: Expected ZX_TASK_RETCODE_SYSCALL_KILL == info.return_code. process retcode invalid
    Expected: info.return_code
    Which is: -1028
    Actual  : ((int64_t) -1024)
    Which is: -1024
[  FAILED  ] ProcessTest.InfoReflectsProcessState (261 ms)
============================== End ==============================


175 ============================== ProcessTest.Suspend ==============================
[ RUN      ] ProcessTest.Suspend
../../zircon/system/utest/core/process/process.cc:424: Failure: Expected zx_task_suspend(test_process.process(), &suspend_token) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &suspend_token)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.Suspend (14 ms)
============================== End ==============================


176 ============================== ProcessTest.SuspendMultipleThreads ==============================
[ RUN      ] ProcessTest.SuspendMultipleThreads
../../zircon/system/utest/core/process/process.cc:447: Failure: Expected zx_task_suspend(test_process.process(), &suspend_token) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &suspend_token)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.SuspendMultipleThreads (15 ms)
============================== End ==============================


177 ============================== ProcessTest.SuspendBeforeCreatingThreads ==============================
[ RUN      ] ProcessTest.SuspendBeforeCreatingThreads
../../zircon/system/utest/core/process/process.cc:465: Failure: Expected zx_task_suspend(test_process.process(), &suspend_token) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &suspend_token)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.SuspendBeforeCreatingThreads (35 ms)
============================== End ==============================


178 ============================== ProcessTest.SuspendBeforeStartingThreads ==============================
[ RUN      ] ProcessTest.SuspendBeforeStartingThreads
../../zircon/system/utest/core/process/process.cc:483: Failure: Expected zx_task_suspend(test_process.process(), &suspend_token) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &suspend_token)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.SuspendBeforeStartingThreads (33 ms)
============================== End ==============================


179 ============================== ProcessTest.SuspendProcessThenThread ==============================
[ RUN      ] ProcessTest.SuspendProcessThenThread
../../zircon/system/utest/core/process/process.cc:501: Failure: Expected zx_task_suspend(test_process.process(), &process_suspend_token) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &process_suspend_token)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.SuspendProcessThenThread (1 ms)
============================== End ==============================


180 ============================== ProcessTest.SuspendThreadThenProcess ==============================
[ RUN      ] ProcessTest.SuspendThreadThenProcess
../../zircon/system/utest/core/process/process.cc:529: Failure: Expected zx_task_suspend(test_process.process(), &process_suspend_token) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &process_suspend_token)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.SuspendThreadThenProcess (1 ms)
============================== End ==============================


181 ============================== ProcessTest.SuspendThreadAndProcessBeforeStartingProcess ==============================
[ RUN      ] ProcessTest.SuspendThreadAndProcessBeforeStartingProcess
../../zircon/system/utest/core/process/process.cc:546: Failure: Expected zx_task_suspend(test_process.process(), &process_suspend_token) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &process_suspend_token)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.SuspendThreadAndProcessBeforeStartingProcess (1 ms)
============================== End ==============================


182 ============================== ProcessTest.SuspendTwice ==============================
[ RUN      ] ProcessTest.SuspendTwice
../../zircon/system/utest/core/process/process.cc:572: Failure: Expected zx_task_suspend(test_process.process(), &suspend_tokens[0]) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &suspend_tokens[0])
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.SuspendTwice (40 ms)
============================== End ==============================


183 ============================== ProcessTest.SuspendTwiceBeforeCreatingThreads ==============================
[ RUN      ] ProcessTest.SuspendTwiceBeforeCreatingThreads
../../zircon/system/utest/core/process/process.cc:590: Failure: Expected zx_task_suspend(test_process.process(), &suspend_tokens[0]) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &suspend_tokens[0])
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.SuspendTwiceBeforeCreatingThreads (1 ms)
============================== End ==============================


184 ============================== ProcessTest.SuspendWithDyingThread ==============================
[ RUN      ] ProcessTest.SuspendWithDyingThread
../../zircon/system/utest/core/process/process.cc:626: Failure: Expected zx_task_suspend(test_process.process(), &suspend_token) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_task_suspend(test_process.process(), &suspend_token)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.SuspendWithDyingThread (1 ms)
============================== End ==============================


185 ============================== ProcessTest.GetTaskRuntime ==============================
[ RUN      ] ProcessTest.GetTaskRuntime
../../zircon/system/utest/core/process/process.cc:645: Failure: Expected zx_object_get_info(test_process.process(), ZX_INFO_TASK_RUNTIME, &info, sizeof(info), nullptr, nullptr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_object_get_info(test_process.process(), ((zx_object_info_topic_t) 30u), &info, sizeof(info), nullptr, nullptr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
[  FAILED  ] ProcessTest.GetTaskRuntime (1 ms)
============================== End ==============================


186 ============================== ProcessTest.ProcessStartWriteThreadState ==============================
[ RUN      ] ProcessTest.ProcessStartWriteThreadState
[16.41683593s ERROR 0 0:0] syscall unimplemented: THREAD_READ_STATE
../../zircon/system/utest/core/process/process.cc:814: Failure: Expected zx_thread_read_state(thread, ZX_THREAD_STATE_GENERAL_REGS, &regs, sizeof(regs)) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_thread_read_state(thread, ((uint32_t)0), &regs, sizeof(regs))
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.ProcessStartWriteThreadState (2 ms)
============================== End ==============================


187 ============================== ProcessTest.ForbidDestroyRootVmar ==============================
[ RUN      ] ProcessTest.ForbidDestroyRootVmar
[16.418742865s ERROR 0 0:0] not supported info topic: ProcessMaps
../../zircon/system/utest/core/process/process.cc:903: Failure: Expected process.get_info(ZX_INFO_PROCESS_MAPS, &map, sizeof(map), &actual, &avail) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : process.get_info(((zx_object_info_topic_t) 13u), &map, sizeof(map), &actual, &avail)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] ProcessTest.ForbidDestroyRootVmar (1 ms)
============================== End ==============================


188 ============================== ProcessTest.ProcessHwTraceContextIdProperty ==============================
[ RUN      ] ProcessTest.ProcessHwTraceContextIdProperty
../../zircon/system/utest/core/process/process.cc:920: Failure: Expected ZX_ERR_BUFFER_TOO_SMALL == status. unexpected status: -10
    Expected: status
    Which is: -10
    Actual  : (-15)
    Which is: -15
Note: debugging syscalls are enabled
../../zircon/system/utest/core/process/process.cc:932: Failure: Expected ZX_OK == status. process created: zx_object_get_property failed: -10
    Expected: status
    Which is: -10
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/process/process.cc:934: Failure: Expected 0 != prop_aspace. process created
    Expected: prop_aspace
    Which is: 0
    Actual  : 0
../../zircon/system/utest/core/process/process.cc:932: Failure: Expected ZX_OK == status. process live: zx_object_get_property failed: -10
    Expected: status
    Which is: -10
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/process/process.cc:934: Failure: Expected 0 != prop_aspace. process live
    Expected: prop_aspace
    Which is: 0
    Actual  : 0
../../zircon/system/utest/core/process/process.cc:932: Failure: Expected ZX_OK == status. process dead: zx_object_get_property failed: -10
    Expected: status
    Which is: -10
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/process/process.cc:934: Failure: Expected 0 != prop_aspace. process dead
    Expected: prop_aspace
    Which is: 0
    Actual  : 0
[  FAILED  ] ProcessTest.ProcessHwTraceContextIdProperty (249 ms)
============================== End ==============================


189 ============================== SocketTest.ReadIntoBadBuffer ==============================
[ RUN      ] SocketTest.ReadIntoBadBuffer
../../zircon/system/utest/core/socket/socket.cc:715: Failure: Expected zx::vmar::root_self()->map(0, vmo, 0, kSize, 0, &addr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx::vmar::root_self()->map(0, vmo, 0, kSize, 0, &addr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
[  FAILED  ] SocketTest.ReadIntoBadBuffer (1 ms)
============================== End ==============================


190 ============================== SocketTest.WriteFromBadBuffer ==============================
[ RUN      ] SocketTest.WriteFromBadBuffer
../../zircon/system/utest/core/socket/socket.cc:750: Failure: Expected zx::vmar::root_self()->map(0, vmo, 0, kSize, 0, &addr) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx::vmar::root_self()->map(0, vmo, 0, kSize, 0, &addr)
    Which is: ZX_ERR_INVALID_ARGS(-10)
[  FAILED  ] SocketTest.WriteFromBadBuffer (62 ms)
============================== End ==============================


191 ============================== Threads.InfoThreadStatsFails ==============================
[ RUN      ] Threads.InfoThreadStatsFails
[36.190141181s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/threads/threads.cc:362: Failure: Expected ZX_ERR_BAD_STATE == zx_object_get_info(thandle, ZX_INFO_THREAD_STATS, &info, sizeof(info), NULL, NULL). THREAD_STATS shouldn't work after a thread exit
s
    Expected: zx_object_get_info(thandle, ((zx_object_info_topic_t) 15u), &info, sizeof(info), __null, __null)
    Which is: -2
    Actual  : (-20)
    Which is: -20
[  FAILED  ] Threads.InfoThreadStatsFails (123 ms)
============================== End ==============================


192 ============================== Threads.GetLastScheduledCpu ==============================
[ RUN      ] Threads.GetLastScheduledCpu
[36.191838227s ERROR 0 0:0] not supported info topic: ThreadStats
../../zircon/system/utest/core/threads/threads.cc:385: Failure: Expected ZX_OK == zx_object_get_info(thread_h, ZX_INFO_THREAD_STATS, &info, sizeof(info), nullptr, nullptr). 
    Expected: zx_object_get_info(thread_h, ((zx_object_info_topic_t) 15u), &info, sizeof(info), nullptr, nullptr)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.GetLastScheduledCpu (1 ms)
============================== End ==============================


193 ============================== Threads.GetInfoRuntime ==============================
[ RUN      ] Threads.GetInfoRuntime
../../zircon/system/utest/core/threads/threads.cc:439: Failure: Expected ZX_OK == thread_h.get_info(ZX_INFO_TASK_RUNTIME, &info, sizeof(info), nullptr, nullptr). 
    Expected: thread_h.get_info(((zx_object_info_topic_t) 30u), &info, sizeof(info), nullptr, nullptr)
    Which is: -10
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.GetInfoRuntime (2 ms)
============================== End ==============================


194 ============================== Threads.GetAffinity ==============================
[ RUN      ] Threads.GetAffinity
../../zircon/system/utest/core/threads/threads.cc:501: Failure: Expected num_cpus > 0. 
    Expected: 0
    Actual  : num_cpus
    Which is: 0
[  FAILED  ] Threads.GetAffinity (1 ms)
============================== End ==============================


195 ============================== Threads.SuspendSingleWaitAsyncSignalDelivery ==============================
[ RUN      ] Threads.SuspendSingleWaitAsyncSignalDelivery
[37.76179245s ERROR 0 0:0] Skip PORT_CANCEL
../../zircon/system/utest/core/threads/threads.cc:964: Failure: Expected ZX_THREAD_RUNNING == packet.signal.observed & run_susp_mask. 
    Expected: packet.signal.observed & run_susp_mask
    Which is: 32
    Actual  : ((zx_signals_t)1u << 4)
    Which is: 16
[  FAILED  ] Threads.SuspendSingleWaitAsyncSignalDelivery (3 ms)
============================== End ==============================


196 ============================== Threads.SuspendRepeatingWaitAsyncSignalDelivery ==============================
[ RUN      ] Threads.SuspendRepeatingWaitAsyncSignalDelivery
[37.765314112s ERROR 0 0:0] Skip PORT_CANCEL
../../zircon/system/utest/core/threads/threads.cc:964: Failure: Expected ZX_THREAD_RUNNING == packet.signal.observed & run_susp_mask. 
    Expected: packet.signal.observed & run_susp_mask
    Which is: 32
    Actual  : ((zx_signals_t)1u << 4)
    Which is: 16
[  FAILED  ] Threads.SuspendRepeatingWaitAsyncSignalDelivery (1 ms)
============================== End ==============================


197 ============================== Threads.WritingGeneralRegisterState ==============================
[ RUN      ] Threads.WritingGeneralRegisterState
../../zircon/system/utest/core/threads/threads.cc:1190: Failure: Expected ZX_OK == zx_thread_write_state(setup.thread_handle(), ZX_THREAD_STATE_GENERAL_REGS, &regs_to_set, sizeof(regs_to_set)). 
    Expected: zx_thread_write_state(setup.thread_handle(), ((uint32_t)0), &regs_to_set, sizeof(regs_to_set))
    Which is: -20
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.WritingGeneralRegisterState (68 ms)
============================== End ==============================


198 ============================== Threads.WritingSingleStepState ==============================
[ RUN      ] Threads.WritingSingleStepState
../../zircon/system/utest/core/threads/threads.cc:1211: Failure: Expected ZX_OK == zx_thread_write_state(setup.thread_handle(), ZX_THREAD_STATE_SINGLE_STEP, &single_step, sizeof(single_step)). 
    Expected: zx_thread_write_state(setup.thread_handle(), ((uint32_t)5), &single_step, sizeof(single_step))
    Which is: -20
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.WritingSingleStepState (63 ms)
============================== End ==============================


199 ============================== Threads.WritingFpRegisterState ==============================
[ RUN      ] Threads.WritingFpRegisterState
../../zircon/system/utest/core/threads/threads.cc:1253: Failure: Expected ZX_OK == status. 
    Expected: status
    Which is: -20
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.WritingFpRegisterState (68 ms)
============================== End ==============================


200 ============================== Threads.WritingVectorRegisterState ==============================
[ RUN      ] Threads.WritingVectorRegisterState
../../zircon/system/utest/core/threads/threads.cc:1275: Failure: Expected ZX_OK == zx_thread_write_state(setup.thread_handle(), ZX_THREAD_STATE_VECTOR_REGS, &regs_to_set, sizeof(regs_to_set)). 
    Expected: zx_thread_write_state(setup.thread_handle(), ((uint32_t)2), &regs_to_set, sizeof(regs_to_set))
    Which is: -20
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.WritingVectorRegisterState (69 ms)
============================== End ==============================


201 ============================== Threads.WritingVectorRegisterState_UnsupportedFieldsIgnored ==============================
[ RUN      ] Threads.WritingVectorRegisterState_UnsupportedFieldsIgnored
../../zircon/system/utest/core/threads/threads.cc:1306: Failure: Expected ZX_OK == zx_thread_write_state(setup.thread_handle(), ZX_THREAD_STATE_VECTOR_REGS, &regs, sizeof(regs)). 
    Expected: zx_thread_write_state(setup.thread_handle(), ((uint32_t)2), &regs, sizeof(regs))
    Which is: -20
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.WritingVectorRegisterState_UnsupportedFieldsIgnored (68 ms)
============================== End ==============================


202 ============================== Threads.WriteThreadStateWithInvalidMxcsrIsInvalidArgs ==============================
[ RUN      ] Threads.WriteThreadStateWithInvalidMxcsrIsInvalidArgs
[38.174451664s ERROR 0 0:0] syscall unimplemented: THREAD_READ_STATE
../../zircon/system/utest/core/threads/threads.cc:1327: Failure: Expected zx_thread_read_state(setup.thread_handle(), ZX_THREAD_STATE_VECTOR_REGS, &start_values, sizeof(start_values)) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx_thread_read_state(setup.thread_handle(), ((uint32_t)2), &start_values, sizeof(start_values))
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] Threads.WriteThreadStateWithInvalidMxcsrIsInvalidArgs (69 ms)
============================== End ==============================


203 ============================== Threads.ThreadLocalRegisterState ==============================
[ RUN      ] Threads.ThreadLocalRegisterState
../../zircon/system/utest/core/threads/threads.cc:1364: Failure: Expected ZX_OK == zx_thread_write_state(setup.thread_handle(), ZX_THREAD_STATE_GENERAL_REGS, &regs, sizeof(regs)). 
    Expected: zx_thread_write_state(setup.thread_handle(), ((uint32_t)0), &regs, sizeof(regs))
    Which is: -20
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.ThreadLocalRegisterState (68 ms)
============================== End ==============================


204 ============================== Threads.NoncanonicalRipAddressSyscall ==============================
[ RUN      ] Threads.NoncanonicalRipAddressSyscall
[38.30477006s ERROR 0 0:0] syscall unimplemented: THREAD_READ_STATE
../../zircon/system/utest/core/threads/threads.cc:1416: Failure: Expected ZX_OK == zx_thread_read_state(thread_handle, ZX_THREAD_STATE_GENERAL_REGS, &regs, sizeof(regs)). 
    Expected: zx_thread_read_state(thread_handle, ((uint32_t)0), &regs, sizeof(regs))
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.NoncanonicalRipAddressSyscall (61 ms)
============================== End ==============================


205 ============================== Threads.X86AcFlagUserCopy ==============================
[ RUN      ] Threads.X86AcFlagUserCopy
[38.366245918s ERROR 0 0:0] syscall unimplemented: THREAD_READ_STATE
../../zircon/system/utest/core/threads/threads.cc:1741: Failure: Expected ZX_OK == thread.read_state(ZX_THREAD_STATE_GENERAL_REGS, &regs, sizeof(regs)). 
    Expected: thread.read_state(((uint32_t)0), &regs, sizeof(regs))
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Threads.X86AcFlagUserCopy (61 ms)
============================== End ==============================


206 ============================== Vmar.MapInUppderLimitTest ==============================
[ RUN      ] Vmar.MapInUppderLimitTest
../../zircon/system/utest/core/vmar/vmar.cc:188: Failure: Expected ZX_OK == zx_vmar_map(parent_region, ZX_VM_PERM_READ | ZX_VM_PERM_WRITE | ZX_VM_OFFSET_IS_UPPER_LIMIT, upper_limit, vmo, 0, map_size, &map_addr). 
    Expected: zx_vmar_map(parent_region, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 1)) | ((zx_vm_option_t)(1u << 13)), upper_limit, vmo, 0, map_size, &map_addr)
    Which is: -10
    Actual  : (0)
    Which is: 0
[  FAILED  ] Vmar.MapInUppderLimitTest (1 ms)
============================== End ==============================


207 ============================== Vmar.AllocateUnsatisfiableTest ==============================
[ RUN      ] Vmar.AllocateUnsatisfiableTest
../../zircon/system/utest/core/vmar/vmar.cc:263: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_allocate(region1, ZX_VM_CAN_MAP_READ | ZX_VM_CAN_MAP_WRITE, 0, region1_size + PAGE_SIZE, &region2, &region2_addr). 
    Expected: zx_vmar_allocate(region1, ((zx_vm_option_t)(1u << 7)) | ((zx_vm_option_t)(1u << 8)), 0, region1_size + 4096, &region2, &region2_addr)
    Which is: -4
    Actual  : (-10)
    Which is: -10
[  FAILED  ] Vmar.AllocateUnsatisfiableTest (1 ms)
============================== End ==============================


208 ============================== Vmar.DestroyedVmarTest ==============================
[ RUN      ] Vmar.DestroyedVmarTest
../../zircon/system/utest/core/vmar/vmar.cc:322: Failure: Expected 1U == len. 
    Expected: len
    Which is: 12297829379609722881
    Actual  : 1U
    Which is: 1
../../zircon/system/utest/core/vmar/vmar.cc:326: Failure: Expected 1U == len. 
    Expected: len
    Which is: 12297829379609722881
    Actual  : 1U
    Which is: 1
[  FAILED  ] Vmar.DestroyedVmarTest (63 ms)
============================== End ==============================


209 ============================== Vmar.AlignmentVmarMapTest ==============================
[ RUN      ] Vmar.AlignmentVmarMapTest
../../zircon/system/utest/core/vmar/vmar.cc:510: Failure: Expected ZX_OK == zx_vmar_map(vmar, ZX_VM_PERM_READ | ZX_VM_PERM_WRITE | ZX_VM_ALIGN_64KB | ZX_VM_SPECIFIC, 64 * 1024, vmo, 0, size, &dummy). 
    Expected: zx_vmar_map(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 1)) | ((zx_vm_option_t)(16u << 24)) | ((zx_vm_option_t)(1u << 4)), 64 * 1024, vmo, 0, size, &dummy)
    Which is: -10
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:511: Failure: Expected ZX_OK == zx_vmar_unmap(vmar, dummy, 64 * 1024). 
    Expected: zx_vmar_unmap(vmar, dummy, 64 * 1024)
    Which is: -10
    Actual  : (0)
    Which is: 0
[  FAILED  ] Vmar.AlignmentVmarMapTest (2 ms)
============================== End ==============================


210 ============================== Vmar.AlignmentVmarAllocateTest ==============================
[ RUN      ] Vmar.AlignmentVmarAllocateTest
../../zircon/system/utest/core/vmar/vmar.cc:563: Failure: Expected ZX_OK == zx_vmar_allocate( vmar, ZX_VM_CAN_MAP_READ | ZX_VM_CAN_MAP_WRITE | ZX_VM_ALIGN_64KB | ZX_VM_SPECIFIC, 64 * 1024, size, &dummy_h, &dummy_a). 
    Expected: zx_vmar_allocate( vmar, ((zx_vm_option_t)(1u << 7)) | ((zx_vm_option_t)(1u << 8)) | ((zx_vm_option_t)(16u << 24)) | ((zx_vm_option_t)(1u << 4)), 64 * 1024, size, &dummy_h, &dummy_a)
    Which is: -10
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:564: Failure: Expected ZX_OK == zx_vmar_destroy(dummy_h). 
    Expected: zx_vmar_destroy(dummy_h)
    Which is: -11
    Actual  : (0)
    Which is: 0
[  FAILED  ] Vmar.AlignmentVmarAllocateTest (2 ms)
============================== End ==============================


211 ============================== Vmar.VmarMapRangeOffsetTest ==============================
[ RUN      ] Vmar.VmarMapRangeOffsetTest
../../zircon/system/utest/core/vmar/vmar.cc:608: Failure: Expected ZX_OK == vmar.map(0, vmo, 0x2000, 0x1000, ZX_VM_MAP_RANGE, &mapping). 
    Expected: vmar.map(0, vmo, 0x2000, 0x1000, ((zx_vm_option_t)(1u << 10)), &mapping)
    Which is: -10
    Actual  : (0)
    Which is: 0
[  FAILED  ] Vmar.VmarMapRangeOffsetTest (62 ms)
============================== End ==============================


212 ============================== Vmar.OvermappingTest ==============================
[ RUN      ] Vmar.OvermappingTest
../../zircon/system/utest/core/vmar/vmar.cc:635: Failure: Expected ZX_OK == zx_vmar_map(region[0], ZX_VM_PERM_READ | ZX_VM_PERM_WRITE | ZX_VM_SPECIFIC, PAGE_SIZE, vmo, 0, 2 * PAGE_SIZE, &map_addr[0]). 
    Expected: zx_vmar_map(region[0], ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 1)) | ((zx_vm_option_t)(1u << 4)), 4096, vmo, 0, 2 * 4096, &map_addr[0])
    Which is: -10
    Actual  : (0)
    Which is: 0
[  FAILED  ] Vmar.OvermappingTest (1 ms)
============================== End ==============================


213 ============================== Vmar.InvalidArgsTest ==============================
[ RUN      ] Vmar.InvalidArgsTest
../../zircon/system/utest/core/vmar/vmar.cc:759: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_map(vmar, ZX_VM_PERM_READ | ZX_VM_SPECIFIC_OVERWRITE | ZX_VM_MAP_RANGE, PAGE_SIZE, vmo, 0, 4 * PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 5)) | ((zx_vm_option_t)(1u << 10)), 4096, vmo, 0, 4 * 4096, &map_addr)
    Which is: 0
    Actual  : (-10)
    Which is: -10
../../zircon/system/utest/core/vmar/vmar.cc:777: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_allocate(vmar, ZX_VM_CAN_MAP_READ | ZX_VM_CAN_MAP_WRITE, 0, PAGE_SIZE - 1, &region, &region_addr). 
    Expected: zx_vmar_allocate(vmar, ((zx_vm_option_t)(1u << 7)) | ((zx_vm_option_t)(1u << 8)), 0, 4096 - 1, &region, &region_addr)
    Which is: 0
    Actual  : (-10)
    Which is: -10
../../zircon/system/utest/core/vmar/vmar.cc:802: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_protect(vmar, ZX_VM_PERM_READ, map_addr + 1, PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, ((zx_vm_option_t)(1u << 0)), map_addr + 1, 4096)
    Which is: -25
    Actual  : (-10)
    Which is: -10
../../zircon/system/utest/core/vmar/vmar.cc:811: Failure: Expected ZX_OK == zx_vmar_map(vmar, ZX_VM_PERM_READ | ZX_VM_PERM_WRITE, 0, vmo, UINT64_MAX + 1 - 2 * PAGE_SIZE, PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 1)), 0, vmo, 18446744073709551615UL + 1 - 2 * 4096, 4096, &map_addr)
    Which is: -10
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:819: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_map(vmar, ZX_VM_PERM_READ | ZX_VM_PERM_WRITE, 0, vmo, 0, 0, &map_addr). 
    Expected: zx_vmar_map(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 1)), 0, vmo, 0, 0, &map_addr)
    Which is: 0
    Actual  : (-10)
    Which is: -10
../../zircon/system/utest/core/vmar/vmar.cc:834: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_map(vmar, ZX_VM_PERM_READ | ZX_VM_PERM_WRITE, 0, vmo, 0, bad_size, &map_addr). 
    Expected: zx_vmar_map(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 1)), 0, vmo, 0, bad_size, &map_addr)
    Which is: 0
    Actual  : (-10)
    Which is: -10
../../zircon/system/utest/core/vmar/vmar.cc:836: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_map(vmar, ZX_VM_PERM_READ | ZX_VM_MAP_RANGE, 0, vmo, 0, bad_size, &map_addr). 
    Expected: zx_vmar_map(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 10)), 0, vmo, 0, bad_size, &map_addr)
    Which is: 0
    Actual  : (-10)
    Which is: -10
../../zircon/system/utest/core/vmar/vmar.cc:840: Failure: Expected ZX_OK == zx_vmar_map(vmar, ZX_VM_PERM_READ | ZX_VM_PERM_WRITE | ZX_VM_SPECIFIC, PAGE_SIZE, vmo, 0, 4 * PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 1)) | ((zx_vm_option_t)(1u << 4)), 4096, vmo, 0, 4 * 4096, &map_addr)
    Which is: -10
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:851: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_allocate(vmar, ZX_VM_PERM_READ | ZX_VM_CAN_MAP_READ | ZX_VM_CAN_MAP_WRITE, 0, 4 * PAGE_SIZE, &region, &region_addr). 
    Expected: zx_vmar_allocate(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 7)) | ((zx_vm_option_t)(1u << 8)), 0, 4 * 4096, &region, &region_addr)
    Which is: 0
    Actual  : (-10)
    Which is: -10
../../zircon/system/utest/core/vmar/vmar.cc:857: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_map(vmar, ZX_VM_PERM_READ | ZX_VM_PERM_WRITE | ZX_VM_CAN_MAP_EXECUTE, 0, vmo, 0, 4 * PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 1)) | ((zx_vm_option_t)(1u << 9)), 0, vmo, 0, 4 * 4096, &map_addr)
    Which is: 0
    Actual  : (-10)
    Which is: -10
../../zircon/system/utest/core/vmar/vmar.cc:865: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_protect(vmar, ZX_VM_PERM_READ | ZX_VM_CAN_MAP_WRITE, map_addr, 4 * PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 8)), map_addr, 4 * 4096)
    Which is: 0
    Actual  : (-10)
    Which is: -10
[  FAILED  ] Vmar.InvalidArgsTest (137 ms)
============================== End ==============================


214 ============================== Vmar.RightsDropTest ==============================
[ RUN      ] Vmar.RightsDropTest
../../zircon/system/utest/core/vmar/vmar.cc:974: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_map(new_h, kRwxMapPerm, 0, vmo, 0, PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(new_h, kRwxMapPerm, 0, vmo, 0, 4096, &map_addr)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:980: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(new_h, kRwxMapPerm, map_addr, PAGE_SIZE). 
    Expected: zx_vmar_protect(new_h, kRwxMapPerm, map_addr, 4096)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:974: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_map(new_h, kRwxMapPerm, 0, vmo, 0, PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(new_h, kRwxMapPerm, 0, vmo, 0, 4096, &map_addr)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:980: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(new_h, kRwxMapPerm, map_addr, PAGE_SIZE). 
    Expected: zx_vmar_protect(new_h, kRwxMapPerm, map_addr, 4096)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:974: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_map(new_h, kRwxMapPerm, 0, vmo, 0, PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(new_h, kRwxMapPerm, 0, vmo, 0, 4096, &map_addr)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:980: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(new_h, kRwxMapPerm, map_addr, PAGE_SIZE). 
    Expected: zx_vmar_protect(new_h, kRwxMapPerm, map_addr, 4096)
    Which is: 0
    Actual  : (-30)
    Which is: -30
[  FAILED  ] Vmar.RightsDropTest (67 ms)
============================== End ==============================


215 ============================== Vmar.ProtectTest ==============================
[ RUN      ] Vmar.ProtectTest
../../zircon/system/utest/core/vmar/vmar.cc:1025: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_map(vmar, kRwxMapPerm, 0, new_h, 0, PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(vmar, kRwxMapPerm, 0, new_h, 0, 4096, &map_addr)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:1032: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(vmar, kRwxMapPerm, map_addr, PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, kRwxMapPerm, map_addr, 4096)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:1037: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(vmar, kRwxMapPerm, map_addr, PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, kRwxMapPerm, map_addr, 4096)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:1025: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_map(vmar, kRwxMapPerm, 0, new_h, 0, PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(vmar, kRwxMapPerm, 0, new_h, 0, 4096, &map_addr)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:1032: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(vmar, kRwxMapPerm, map_addr, PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, kRwxMapPerm, map_addr, 4096)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:1037: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(vmar, kRwxMapPerm, map_addr, PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, kRwxMapPerm, map_addr, 4096)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:1025: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_map(vmar, kRwxMapPerm, 0, new_h, 0, PAGE_SIZE, &map_addr). 
    Expected: zx_vmar_map(vmar, kRwxMapPerm, 0, new_h, 0, 4096, &map_addr)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:1032: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(vmar, kRwxMapPerm, map_addr, PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, kRwxMapPerm, map_addr, 4096)
    Which is: 0
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:1037: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(vmar, kRwxMapPerm, map_addr, PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, kRwxMapPerm, map_addr, 4096)
    Which is: 0
    Actual  : (-30)
    Which is: -30
[  FAILED  ] Vmar.ProtectTest (68 ms)
============================== End ==============================


216 ============================== Vmar.ProtectSplitTest ==============================
[ RUN      ] Vmar.ProtectSplitTest
../../zircon/system/utest/core/vmar/vmar.cc:1483: Failure: Expected ZX_OK == zx_vmar_protect(vmar, ZX_VM_PERM_READ, mapping_addr, 2 * PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, ((zx_vm_option_t)(1u << 0)), mapping_addr, 2 * 4096)
    Which is: -25
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:1495: Failure: Expected ZX_OK == zx_vmar_protect(vmar, ZX_VM_PERM_READ, mapping_addr + 2 * PAGE_SIZE, 2 * PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, ((zx_vm_option_t)(1u << 0)), mapping_addr + 2 * 4096, 2 * 4096)
    Which is: -25
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:1506: Failure: Expected ZX_OK == zx_vmar_protect(vmar, ZX_VM_PERM_READ, mapping_addr + PAGE_SIZE, 2 * PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, ((zx_vm_option_t)(1u << 0)), mapping_addr + 4096, 2 * 4096)
    Which is: -25
    Actual  : (0)
    Which is: 0
[  FAILED  ] Vmar.ProtectSplitTest (3 ms)
============================== End ==============================


217 ============================== Vmar.ProtectMultipleTest ==============================
[ RUN      ] Vmar.ProtectMultipleTest
../../zircon/system/utest/core/vmar/vmar.cc:1548: Failure: Expected ZX_OK == zx_vmar_protect(vmar, ZX_VM_PERM_READ, mapping_addr[0] + PAGE_SIZE, 3 * mapping_size - 2 * PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, ((zx_vm_option_t)(1u << 0)), mapping_addr[0] + 4096, 3 * mapping_size - 2 * 4096)
    Which is: -25
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:1567: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_protect(vmar, ZX_VM_PERM_READ | ZX_VM_PERM_WRITE, mapping_addr[0] + PAGE_SIZE, 3 * mapping_size - 2 * PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, ((zx_vm_option_t)(1u << 0)) | ((zx_vm_option_t)(1u << 1)), mapping_addr[0] + 4096, 3 * mapping_size - 2 * 4096)
    Which is: -25
    Actual  : (-30)
    Which is: -30
../../zircon/system/utest/core/vmar/vmar.cc:1602: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_protect(vmar, ZX_VM_PERM_READ, mapping_addr[0] + PAGE_SIZE, 3 * mapping_size - 2 * PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, ((zx_vm_option_t)(1u << 0)), mapping_addr[0] + 4096, 3 * mapping_size - 2 * 4096)
    Which is: -25
    Actual  : (-10)
    Which is: -10
../../zircon/system/utest/core/vmar/vmar.cc:1627: Failure: Expected ZX_ERR_INVALID_ARGS == zx_vmar_protect(vmar, ZX_VM_PERM_READ, mapping_addr[0] + PAGE_SIZE, 3 * mapping_size - 2 * PAGE_SIZE). 
    Expected: zx_vmar_protect(vmar, ((zx_vm_option_t)(1u << 0)), mapping_addr[0] + 4096, 3 * mapping_size - 2 * 4096)
    Which is: -25
    Actual  : (-10)
    Which is: -10
[  FAILED  ] Vmar.ProtectMultipleTest (68 ms)
============================== End ==============================


218 ============================== Vmar.RangeOpCommitVmoPages ==============================
[ RUN      ] Vmar.RangeOpCommitVmoPages
[38.983422547s ERROR 0 0:0] syscall unimplemented: VMAR_OP_RANGE
../../zircon/system/utest/core/vmar/vmar.cc:1750: Failure: Expected ZX_OK == zx_vmar_op_range(vmar, ZX_VMO_OP_DECOMMIT, vmar_base, PAGE_SIZE, nullptr, 0u). 
    Expected: zx_vmar_op_range(vmar, ((uint32_t)2u), vmar_base, 4096, nullptr, 0u)
    Which is: -2
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:1751: Failure: Expected 0u == target[0].load(). 
    Expected: target[0].load()
    Which is: 05
    Actual  : 0u
    Which is: 0
[38.984946768s ERROR 0 0:0] syscall unimplemented: VMAR_OP_RANGE
../../zircon/system/utest/core/vmar/vmar.cc:1755: Failure: Expected ZX_OK == zx_vmar_op_range(vmar, ZX_VMO_OP_DECOMMIT, vmar_base + PAGE_SIZE, PAGE_SIZE, nullptr, 0u). 
    Expected: zx_vmar_op_range(vmar, ((uint32_t)2u), vmar_base + 4096, 4096, nullptr, 0u)
    Which is: -2
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:1756: Failure: Expected 0u == target[PAGE_SIZE].load(). 
    Expected: target[4096].load()
    Which is: 07
    Actual  : 0u
    Which is: 0
[38.986387645s ERROR 0 0:0] syscall unimplemented: VMAR_OP_RANGE
../../zircon/system/utest/core/vmar/vmar.cc:1764: Failure: Expected ZX_OK == zx_vmar_op_range(vmar, ZX_VMO_OP_DECOMMIT, vmar_base + PAGE_SIZE, PAGE_SIZE * 2, nullptr, 0u). 
    Expected: zx_vmar_op_range(vmar, ((uint32_t)2u), vmar_base + 4096, 4096 * 2, nullptr, 0u)
    Which is: -2
    Actual  : (0)
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:1765: Failure: Expected 0u == target[PAGE_SIZE].load(). 
    Expected: target[4096].load()
    Which is: 05
    Actual  : 0u
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:1766: Failure: Expected 0u == target[PAGE_SIZE * 2].load(). 
    Expected: target[4096 * 2].load()
    Which is: 06
    Actual  : 0u
    Which is: 0
../../zircon/system/utest/core/vmar/vmar.cc:1767: Failure: Expected 0u == target[PAGE_SIZE * 4].load(). 
    Expected: target[4096 * 4].load()
    Which is: 05
    Actual  : 0u
    Which is: 0
[39.050466955s ERROR 0 0:0] syscall unimplemented: VMAR_OP_RANGE
../../zircon/system/utest/core/vmar/vmar.cc:1772: Failure: Expected ZX_ERR_BAD_STATE == zx_vmar_op_range(vmar, ZX_VMO_OP_DECOMMIT, vmar_base + PAGE_SIZE, PAGE_SIZE * 3, nullptr, 0u). 
    Expected: zx_vmar_op_range(vmar, ((uint32_t)2u), vmar_base + 4096, 4096 * 3, nullptr, 0u)
    Which is: -2
    Actual  : (-20)
    Which is: -20
[39.051644795s ERROR 0 0:0] syscall unimplemented: VMAR_OP_RANGE
../../zircon/system/utest/core/vmar/vmar.cc:1778: Failure: Expected ZX_OK == zx_vmar_op_range(vmar, ZX_VMO_OP_DECOMMIT, vmar_base + (PAGE_SIZE * 4), PAGE_SIZE, nullptr, 0u). 
    Expected: zx_vmar_op_range(vmar, ((uint32_t)2u), vmar_base + (4096 * 4), 4096, nullptr, 0u)
    Which is: -2
    Actual  : (0)
    Which is: 0
[39.052750857s ERROR 0 0:0] syscall unimplemented: VMAR_OP_RANGE
../../zircon/system/utest/core/vmar/vmar.cc:1790: Failure: Expected ZX_ERR_ACCESS_DENIED == zx_vmar_op_range(zx_vmar_root_self(), ZX_VMO_OP_DECOMMIT, readonly_mapping_addr, PAGE_SIZE, nullptr, 0u). 
    Expected: zx_vmar_op_range(zx_vmar_root_self(), ((uint32_t)2u), readonly_mapping_addr, 4096, nullptr, 0u)
    Which is: -2
    Actual  : (-30)
    Which is: -30
[  FAILED  ] Vmar.RangeOpCommitVmoPages (71 ms)
============================== End ==============================


219 ============================== Vmar.RangeOpMapRange ==============================
[ RUN      ] Vmar.RangeOpMapRange
[39.055218846s ERROR 0 0:0] syscall unimplemented: VMAR_OP_RANGE
../../zircon/system/utest/core/vmar/vmar.cc:1821: Failure: Expected ZX_OK == zx_vmar_op_range(vmar, ZX_VMAR_OP_MAP_RANGE, map_base, vmo_size, nullptr, 0). 
    Expected: zx_vmar_op_range(vmar, ((uint32_t)3u), map_base, vmo_size, nullptr, 0)
    Which is: -2
    Actual  : (0)
    Which is: 0
[  FAILED  ] Vmar.RangeOpMapRange (62 ms)
============================== End ==============================


220 ============================== Vmar.PartialUnmapAndRead ==============================
[ RUN      ] Vmar.PartialUnmapAndRead
../../zircon/system/utest/core/vmar/vmar.cc:1914: Failure: Expected PAGE_SIZE == actual_read. 
    Expected: actual_read
    Which is: 12297829379609726976
    Actual  : 4096
../../zircon/system/utest/core/vmar/vmar.cc:1925: Failure: Expected PAGE_SIZE == actual_read. 
    Expected: actual_read
    Which is: 12297829379609731072
    Actual  : 4096
../../zircon/system/utest/core/vmar/vmar.cc:1931: Failure: Expected 1 == actual_read. 
    Expected: actual_read
    Which is: 12297829379609722882
    Actual  : 1
[  FAILED  ] Vmar.PartialUnmapAndRead (2 ms)
============================== End ==============================


221 ============================== Vmar.PartialUnmapAndWrite ==============================
[ RUN      ] Vmar.PartialUnmapAndWrite
../../zircon/system/utest/core/vmar/vmar.cc:1961: Failure: Expected PAGE_SIZE == actual_written. 
    Expected: actual_written
    Which is: 12297829379609726976
    Actual  : 4096
../../zircon/system/utest/core/vmar/vmar.cc:1972: Failure: Expected PAGE_SIZE == actual_written. 
    Expected: actual_written
    Which is: 12297829379609731072
    Actual  : 4096
../../zircon/system/utest/core/vmar/vmar.cc:1978: Failure: Expected 1 == actual_written. 
    Expected: actual_written
    Which is: 12297829379609722882
    Actual  : 1
[  FAILED  ] Vmar.PartialUnmapAndWrite (2 ms)
============================== End ==============================


222 ============================== Vmar.PartialUnmapWithVmarOffset ==============================
[ RUN      ] Vmar.PartialUnmapWithVmarOffset
../../zircon/system/utest/core/vmar/vmar.cc:2005: Failure: Expected kVmoSize - kOffset == actual. 
    Expected: actual
    Which is: 12297829379609759744
    Actual  : kVmoSize - kOffset
    Which is: 36864
../../zircon/system/utest/core/vmar/vmar.cc:2010: Failure: Expected kVmoSize - kOffset == actual. 
    Expected: actual
    Which is: 12297829379609759744
    Actual  : kVmoSize - kOffset
    Which is: 36864
../../zircon/system/utest/core/vmar/vmar.cc:2032: Failure: Expected 1 == actual. 
    Expected: actual
    Which is: 12297829379609722882
    Actual  : 1
../../zircon/system/utest/core/vmar/vmar.cc:2036: Failure: Expected 1 == actual. 
    Expected: actual
    Which is: 12297829379609722882
    Actual  : 1
[  FAILED  ] Vmar.PartialUnmapWithVmarOffset (64 ms)
============================== End ==============================


223 ============================== VmoClone2TestCase.ManyCloneMappingOffset ==============================
[ RUN      ] VmoClone2TestCase.ManyCloneMappingOffset
../../zircon/system/utest/core/vmo/vmo-clone2.cc:1242: Failure: Expected (i != 2) * ZX_PAGE_SIZE == VmoCommittedBytes(vmos[i]). 
    Expected: VmoCommittedBytes(vmos[i])
    Which is: 4096
    Actual  : (i != 2) * ((uintptr_t)(1u << ((uint32_t)12u)))
    Which is: 0
[  FAILED  ] VmoClone2TestCase.ManyCloneMappingOffset (2 ms)
============================== End ==============================


224 ============================== VmoClone2TestCase.NoPhysical ==============================
[ RUN      ] VmoClone2TestCase.NoPhysical
../../zircon/system/utest/core/vmo/helpers.cc:39: Failure: Expected reserved_ram_info non null pointer. 
    Expected: nullptr
    Which is: 00 00 00 00 00 00 00 00
    Actual  : reserved_ram_info
    Which is: <nullptr>
[  FAILED  ] VmoClone2TestCase.NoPhysical (0 ms)
============================== End ==============================


225 ============================== VmoClone2TestCase.NoSnapshotPager ==============================
[ RUN      ] VmoClone2TestCase.NoSnapshotPager
[40.775013283s ERROR 0 0:0] syscall unimplemented: PAGER_CREATE
../../zircon/system/utest/core/vmo/vmo-clone2.cc:1494: Failure: Expected zx::pager::create(0, &pager) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : zx::pager::create(0, &pager)
    Which is: ZX_ERR_NOT_SUPPORTED(-2)
[  FAILED  ] VmoClone2TestCase.NoSnapshotPager (1 ms)
============================== End ==============================


226 ============================== VmoSliceTestCase.Pin ==============================
[ RUN      ] VmoSliceTestCase.Pin
../../zircon/system/utest/core/vmo/vmo-slice.cc:427: Failure: Expected bti.pin(ZX_BTI_PERM_READ, slice_vmo, 0, PAGE_SIZE, &paddr, 1, &pmt) is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), slice_vmo, 0, 4096, &paddr, 1, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
[  FAILED  ] VmoSliceTestCase.Pin (63 ms)
============================== End ==============================


227 ============================== VmoTestCase.Info ==============================
[ RUN      ] VmoTestCase.Info
../../zircon/system/utest/core/vmo/vmo.cc:477: Failure: Expected 1 == actual. 
    Expected: actual
    Which is: 12297829382473034410
    Actual  : 1
../../zircon/system/utest/core/vmo/vmo.cc:478: Failure: Expected 1 == avail. 
    Expected: avail
    Which is: 12297829382473034410
    Actual  : 1
[  FAILED  ] VmoTestCase.Info (2 ms)
============================== End ==============================


228 ============================== VmoTestCase.Rights ==============================
[ RUN      ] VmoTestCase.Rights
../../zircon/system/utest/core/vmo/vmo.cc:593: Failure: Expected r is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:596: Failure: Expected r is ZX_OK. unmap
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -10
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:593: Failure: Expected r is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:596: Failure: Expected r is ZX_OK. unmap
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -10
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:593: Failure: Expected r is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:596: Failure: Expected r is ZX_OK. unmap
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -10
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:593: Failure: Expected r is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:596: Failure: Expected r is ZX_OK. unmap
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -10
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:593: Failure: Expected r is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:596: Failure: Expected r is ZX_OK. unmap
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -10
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -30
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:593: Failure: Expected r is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:596: Failure: Expected r is ZX_OK. unmap
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : r
    Which is: ZX_ERR_INVALID_ARGS(-10)
../../zircon/system/utest/core/vmo/vmo.cc:598: Failure: Expected r == fail_err_code. 
    Expected: fail_err_code
    Which is: -10
    Actual  : r
    Which is: 0
../../zircon/system/utest/core/vmo/vmo.cc:831: Failure: Expected status == ZX_ERR_WRONG_TYPE. vmo_read wrong type
    Expected: (-12)
    Which is: -12
    Actual  : status
    Which is: -30
[  FAILED  ] VmoTestCase.Rights (205 ms)
============================== End ==============================


229 ============================== VmoTestCase.PhysicalSlice ==============================
[ RUN      ] VmoTestCase.PhysicalSlice
../../zircon/system/utest/core/vmo/helpers.cc:39: Failure: Expected reserved_ram_info non null pointer. 
    Expected: nullptr
    Which is: 00 00 00 00 00 00 00 00
    Actual  : reserved_ram_info
    Which is: <nullptr>
[  FAILED  ] VmoTestCase.PhysicalSlice (0 ms)
============================== End ==============================


230 ============================== VmoTestCase.DecommitMisaligned ==============================
[ RUN      ] VmoTestCase.DecommitMisaligned
../../zircon/system/utest/core/vmo/vmo.cc:1235: Failure: Expected status is ZX_OK. committing memory
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : status
    Which is: ZX_ERR_INVALID_ARGS(-10)
[  FAILED  ] VmoTestCase.DecommitMisaligned (1 ms)
============================== End ==============================


231 ============================== VmoTestCase.CompressedContiguous ==============================
[ RUN      ] VmoTestCase.CompressedContiguous
[42.625975208s  WARN 0 0:0] bti.pin addrs_count = 1, but encoded_addrs.len = 2
../../zircon/system/utest/core/vmo/helpers.h:71: Failure: Expected info.pmo_count == 0. 
    Expected: 0
    Actual  : info.pmo_count
    Which is: 1
../../zircon/system/utest/core/vmo/helpers.h:72: Failure: Expected info.quarantine_count == 0. 
    Expected: 0
    Actual  : info.quarantine_count
    Which is: 1
[  FAILED  ] VmoTestCase.CompressedContiguous (63 ms)
============================== End ==============================


232 ============================== VmoTestCase.PinTests ==============================
[ RUN      ] VmoTestCase.PinTests
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x0 size 0x4000 in VMO (offset 0x1000 si
ze 0x4000 spe 0x1000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x1000 size 0x3000 in VMO (offset 0x1000
 size 0x4000 spe 0x1000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x2000 size 0x2000 in VMO (offset 0x1000
 size 0x4000 spe 0x1000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x3000 size 0x1000 in VMO (offset 0x1000
 size 0x4000 spe 0x1000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x0 size 0x2000 in VMO (offset 0x1000 si
ze 0x2000 spe 0x2000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x1000 size 0x1000 in VMO (offset 0x1000
 size 0x2000 spe 0x2000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x0 size 0x4000 in VMO (offset 0x1000 si
ze 0x4000 spe 0x1000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x1000 size 0x3000 in VMO (offset 0x1000
 size 0x4000 spe 0x1000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x2000 size 0x2000 in VMO (offset 0x1000
 size 0x4000 spe 0x1000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x3000 size 0x1000 in VMO (offset 0x1000
 size 0x4000 spe 0x1000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x0 size 0x2000 in VMO (offset 0x1000 si
ze 0x2000 spe 0x2000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/vmo.cc:1451: Failure: Expected bti.pin(ZX_BTI_PERM_READ, level.vmo, start, size, paddrs, expected_addrs, &pmt) is expected_status. Op was pin offset 0x1000 size 0x1000 in VMO (offset 0x1000
 size 0x2000 spe 0x2000)
    Expected: expected_status
    Which is: ZX_OK(0)
    Actual  : bti.pin(((uint32_t)1u << 0), level.vmo, start, size, paddrs, expected_addrs, &pmt)
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
../../zircon/system/utest/core/vmo/helpers.cc:39: Failure: Expected reserved_ram_info non null pointer. 
    Expected: nullptr
    Which is: 00 00 00 00 00 00 00 00
    Actual  : reserved_ram_info
    Which is: <nullptr>
../../zircon/system/utest/core/vmo/vmo.cc:1411: Failure: Expected res.error_value() is ZX_OK. 
    Expected: ZX_OK
    Which is: ZX_OK(0)
    Actual  : res.error_value()
    Which is: ZX_ERR_NO_RESOURCES(-3)
[  FAILED  ] VmoTestCase.PinTests (139 ms)
============================== End ==============================


233 ============================== VmoTestCase.DecommitChildSliceTests ==============================
[ RUN      ] VmoTestCase.DecommitChildSliceTests
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x7000 size 0x1000 in VMO (offset 0x0 size 0x6000 s
pe 0x0)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x5000 size 0x1000 in VMO (offset 0x1000 size 0x400
0 spe 0x1000)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x5000 size 0x2000 in VMO (offset 0x1000 size 0x400
0 spe 0x1000)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x6000 size 0x1000 in VMO (offset 0x1000 size 0x400
0 spe 0x1000)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x3000 size 0x1000 in VMO (offset 0x1000 size 0x200
0 spe 0x2000)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x3000 size 0x2000 in VMO (offset 0x1000 size 0x200
0 spe 0x2000)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x3000 size 0x3000 in VMO (offset 0x1000 size 0x200
0 spe 0x2000)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x4000 size 0x1000 in VMO (offset 0x1000 size 0x200
0 spe 0x2000)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x4000 size 0x2000 in VMO (offset 0x1000 size 0x200
0 spe 0x2000)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
../../zircon/system/utest/core/vmo/vmo.cc:1532: Failure: Expected level.vmo.op_range(ZX_VMO_OP_DECOMMIT, start, size, nullptr, 0) is expected_status. Decommit op was offset 0x5000 size 0x1000 in VMO (offset 0x1000 size 0x200
0 spe 0x2000)
    Expected: expected_status
    Which is: ZX_ERR_OUT_OF_RANGE(-14)
    Actual  : level.vmo.op_range(((uint32_t)2u), start, size, nullptr, 0)
    Which is: ZX_OK(0)
[  FAILED  ] VmoTestCase.DecommitChildSliceTests (135 ms)
============================== End ==============================


234 ============================== DefaultExceptionHandlerTest.UnhandledPolicyException ==============================
[ RUN      ] DefaultExceptionHandlerTest.UnhandledPolicyException
../../zircon/system/utest/core/default-exception-handler/default-exception-handler.cc:53: Failure: Expected mini_process_cmd(control.get(), minip_cmd, handle.reset_and_get_address()) is ZX_ERR_PEER_CLOSED. 
    Expected: (-24)
    Which is: ZX_ERR_PEER_CLOSED(-24)
    Actual  : mini_process_cmd(control.get(), minip_cmd, handle.reset_and_get_address())
    Which is: ZX_OK(0)
../../zircon/system/utest/core/default-exception-handler/default-exception-handler.cc:106: Failure: Test registered failures in RunMiniProcessTestHelper(job, MINIP_CMD_CREATE_EVENT, &exit_code). 
[  FAILED  ] DefaultExceptionHandlerTest.UnhandledPolicyException (122 ms)
============================== End ==============================
```
