# Bring-up Checklist and Common Failures

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [llvm/lib/CodeGen/RegAllocBase.cpp](https://github.com/llvm/llvm-project/blob/a2171756dd5d690faf30bafe63810d1dc6cdb342/llvm/lib/CodeGen/RegAllocBase.cpp)
- [llvm/include/llvm/CodeGen/TargetInstrInfo.h](https://github.com/llvm/llvm-project/blob/a2171756dd5d690faf30bafe63810d1dc6cdb342/llvm/include/llvm/CodeGen/TargetInstrInfo.h)
- [llvm/include/llvm/CodeGen/TargetRegisterInfo.h](https://github.com/llvm/llvm-project/blob/a2171756dd5d690faf30bafe63810d1dc6cdb342/llvm/include/llvm/CodeGen/TargetRegisterInfo.h)
- [llvm/lib/CodeGen/RegisterClassInfo.cpp](https://github.com/llvm/llvm-project/blob/a2171756dd5d690faf30bafe63810d1dc6cdb342/llvm/lib/CodeGen/RegisterClassInfo.cpp)

</details>
This page puts the previous four pages in order: what to write first, how to test each step, and what each common failure means.

## Purpose and Scope

A step-by-step plan for a new backend, followed by a table of symptoms and their usual causes.

## Order of Work

### Stage 1: Registers exist

- [ ] `<Target>RegisterInfo.td`: every register, sub-register indices, `CoveredBySubRegs` where true ([9.1](#tablegen-registers)).
- [ ] One `RegisterClass` per operand constraint; non-allocatable classes marked `isAllocatable = 0`.
- [ ] `<Target>CallingConv.td`: a `CalleeSavedRegs` for each calling convention.
- [ ] `<Target>RegisterInfo` derived from `<Target>GenRegisterInfo`, with `getReservedRegs`, `getCalleeSavedRegs`, `getCallPreservedMask`, `getFrameRegister` ([9.2](#tri-hooks)).
- [ ] Call lowering attaches the register mask to every call.

**Test:** `llc -O0 -stop-before=regallocfast` on simple functions. Every virtual register should have one of your classes, and calls should carry your mask name.

### Stage 2: -O0 works (Fast allocator)

- [ ] `copyPhysReg` for every class pair that can appear in a `COPY` ([9.3](#tii-hooks)).
- [ ] `storeRegToStackSlot`, `loadRegFromStackSlot` for every allocatable class, with a `MachineMemOperand`.
- [ ] `eliminateFrameIndex`, with frame lowering that assigns slot offsets.

**Test:** `llc -O0 -verify-machineinstrs` on functions with branches. Fast spills every value that crosses a block boundary, so this exercises spill and reload code immediately ([Fast](#regalloc-fast)).

### Stage 3: -O2 works (Greedy)

- [ ] `isLoadFromStackSlot`, `isStoreToStackSlot`.
- [ ] `isReMaterializable = 1` on constant materialisation instructions.
- [ ] Tied operands declared with `Constraints = "$dst = $src"`, early-clobbers with `@earlyclobber` ([two-address](#phi-two-address)).
- [ ] `requiresRegisterScavenging` / `requiresFrameIndexScavenging` and an emergency slot if frame offsets can exceed your immediate range ([9.2](#tri-hooks)).

**Test:** `llc -O2 -verify-machineinstrs`, plus `-stress-regalloc=4` (or a small number) to force spills in small functions ([framework](#framework)). Also try `-regalloc=basic` and `-regalloc=pbqp`: they use the same hooks in different ways and find different bugs.

### Stage 4: Quality

- [ ] Allocation order: scratch registers first, argument registers late ([9.1](#tablegen-registers)).
- [ ] `getRegAllocationHints` for pairs or short encodings.
- [ ] `getLargestLegalSuperClass` if your classes form a lattice.
- [ ] `isCopyInstrImpl` if target moves survive instruction selection.
- [ ] `foldMemoryOperandImpl` on CISC-style ISAs.
- [ ] `AllocationPriority` for hard-to-place classes (tuples).
- [ ] Consider `enableSubRegLiveness()` once sub-register lane masks are correct.

**Test:** compare spill counts with `-pass-remarks-missed=regalloc` ([Tooling](#tooling)) before and after each change.

## Symptoms and Causes

| Symptom | Usual cause | Where to look |
| --- | --- | --- |
| `Target didn't implement TargetInstrInfo::copyPhysReg!` | `copyPhysReg` not overridden | [9.3](#tii-hooks) |
| `Target didn't implement TargetInstrInfo::storeRegToStackSlot!` (or `loadRegFromStackSlot`) | Spill hooks missing; first appears when something spills | [9.3](#tii-hooks) |
| Your own `llvm_unreachable` / assertion in copy or spill code | A register class not handled (often a pair or a cross-class copy) | `copyPhysReg`, spill hooks |
| `error: ran out of registers during register allocation` | A class with too few allocatable registers for an instruction's operands at once; reserved registers removed too many; tied/early-clobber constraints impossible to satisfy together | `getReservedRegs`, class membership, operand constraints ([framework](#framework)) |
| `error: inline assembly requires more registers than available` | An inline asm statement needs more registers of a class than are free | The asm constraints; reserved set |
| Values corrupted across calls | Missing or wrong call register mask; callee-saved list does not match what callees really preserve | `getCallPreservedMask`, `CalleeSavedRegs` |
| Stack pointer or frame pointer overwritten | Not reserved, or a super-register of it not reserved | `getReservedRegs` with `markSuperRegs` |
| Everything spills around every call | Call mask is null (default) or empty | `getCallPreservedMask` |
| `-verify-machineinstrs` reports liveness errors after your pass | Your pass between `LiveIntervals` and the rewriter did not update them | [Keeping liveness up to date](#liveness) |
| Crash in `eliminateFrameIndex` on large frames | Offset does not fit; no scratch register | Scavenger hooks, emergency slot |
| Many needless copies remain | Copies are target moves the allocator does not recognise; classes too narrow to coalesce | `isCopyInstrImpl`, class lattice, `shouldCoalesce` ([coalescer](#coalescer)) |
| Constants spilled to the stack | Constant moves not rematerialisable | `isReMaterializable`, `isReMaterializableImpl` |
| Bug disappears with `-regalloc=basic` | Interaction with Greedy's eviction or splitting; often a hint or super-class hook returning something unsafe | `getRegAllocationHints`, `getLargestLegalSuperClass` |

**Sources:** [llvm/lib/CodeGen/RegAllocBase.cpp:216-258](https://github.com/llvm/llvm-project/blob/a2171756dd5d690faf30bafe63810d1dc6cdb342/llvm/lib/CodeGen/RegAllocBase.cpp#L216-L258), [llvm/include/llvm/CodeGen/TargetInstrInfo.h:1087-1226](https://github.com/llvm/llvm-project/blob/a2171756dd5d690faf30bafe63810d1dc6cdb342/llvm/include/llvm/CodeGen/TargetInstrInfo.h#L1087-L1226), [llvm/include/llvm/CodeGen/TargetRegisterInfo.h:360-364](https://github.com/llvm/llvm-project/blob/a2171756dd5d690faf30bafe63810d1dc6cdb342/llvm/include/llvm/CodeGen/TargetRegisterInfo.h#L360-L364)

## Writing Tests

- **IR to assembly:** `; RUN: llc -mtriple=toy -O2 < %s | FileCheck %s`, regenerated with `llvm/utils/update_llc_test_checks.py`.
- **One pass on MIR:** stop before the pass with `-stop-before=greedy -o t.mir`, reduce `t.mir` by hand, then `; RUN: llc -mtriple=toy -run-pass=greedy -verify-machineinstrs %s -o - | FileCheck %s`, regenerated with `llvm/utils/update_mir_test_checks.py`.
- **Pressure tests:** functions with more simultaneously live values than registers, values live across calls, and loops containing calls.