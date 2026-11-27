# Matcher Interpreter and Folding

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp)
- [llvm/include/llvm/CodeGen/SelectionDAGISel.h](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/include/llvm/CodeGen/SelectionDAGISel.h)
- [llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp)
- [llvm/lib/Target/AArch64/AArch64InstrFormats.td](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/Target/AArch64/AArch64InstrFormats.td)

</details>
The generated matcher table is bytecode for a small state machine implemented by `SelectionDAGISel::SelectCodeCommon`. It matches a tree rooted at the current node, records operands, and when the match completes creates machine nodes and replaces the original.

## Purpose and Scope

This page explains the interpreter's state, the bytecode groups, what happens when matching fails, and the rules that decide whether a pattern may swallow an operand node. It ends with a worked example. Pattern syntax is on [TableGen Pattern Language](#pattern-language).

## Interpreter State and Control Flow

State kept by `SelectCodeCommon`: a `NodeStack` (where we are in the tree being matched), `RecordedNodes` (operands captured so far), `MatchScopes` (backtracking points), `MatchedMemRefs`, and the current input chain and glue. It starts at the root with only the opcode switch, using an `OpcodeOffset` table so the first lookup is direct.

```mermaid
flowchart TD
  S["Start at the root node<br/>jump via OpcodeOffset"] --> SW["SwitchOpcode and SwitchType<br/>choose the candidate patterns"]
  SW --> CH["Check steps<br/>CheckType, CheckInteger, CheckPredicate,<br/>CheckPatternPredicate, CheckComplexPat"]
  CH --> OK{"Check passed?"}
  OK -- no --> BT["Pop to the latest OPC_Scope<br/>try the next alternative"]
  BT --> SW
  OK -- yes --> MV["MoveChild, RecordChild, MoveParent<br/>walk and capture operands"]
  MV --> MORE{"More of the pattern?"}
  MORE -- yes --> CH
  MORE -- no --> EM["Emit steps<br/>EmitInteger, EmitRegister, EmitNode, MorphNodeTo"]
  EM --> CM["CompleteMatch<br/>ReplaceUses of the original node"]
  BT --> FAIL{"No alternatives left?"}
  FAIL -- yes --> ERR["Cannot select error"]
```

**Sources:** [llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp:3354-3443](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp#L3354-L3443), [llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp:3447-3503](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp#L3447-L3503)

## Bytecode Groups

The opcodes are the `BuiltinOpcodes` enum in `SelectionDAGISel.h`.

| Group | Opcodes | Purpose |
| --- | --- | --- |
| Branching | `OPC_SwitchOpcode`, `OPC_SwitchType`, `OPC_Scope` | Choose among alternatives; `OPC_Scope` marks where to resume if a check fails |
| Walking the tree | `OPC_MoveChild`, `OPC_MoveSibling`, `OPC_MoveParent` | Descend into an operand, step to the next, come back up |
| Checks | `OPC_CheckOpcode`, `OPC_CheckType`, `OPC_CheckInteger`, `OPC_CheckSame`, `OPC_CheckPredicate`, `OPC_CheckPatternPredicate`, `OPC_CheckComplexPat`, `OPC_CheckFoldableChainNode` | Test node kind, type, constant value, equality of two operands, a `PatFrag` predicate, a subtarget feature, call a `ComplexPattern` function, and check that folding is allowed |
| Capture and emit | `OPC_RecordChild0..7`, `OPC_RecordNode`, `OPC_EmitInteger`, `OPC_EmitRegister`, `OPC_EmitConvertToTarget`, `OPC_EmitNodeXForm`, `OPC_EmitMergeInputChains`, `OPC_EmitNode`, `OPC_MorphNodeTo`, `OPC_CompleteMatch` | Remember operands, build immediates and registers, create the machine node, rewire chains, and finish by replacing the original node's uses |

**Sources:** [llvm/include/llvm/CodeGen/SelectionDAGISel.h:146-354](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/include/llvm/CodeGen/SelectionDAGISel.h#L146-L354)

## When Matching Fails

If all alternatives fail, selection stops with the familiar `LLVM ERROR: Cannot select: tN: ...`. That error means the legalizer let a node through that no pattern covers. It is always a missing `Custom` or `Expand` registration, or a missing pattern for a legal operation. See [Tooling, Debugging and Extending](#tooling).

## Folding Rules

A pattern that spans several nodes, for example `add x, (shl y, 3)`, absorbs the inner node. That is allowed only if:

- the inner node has exactly one use. `IsProfitableToFold` returns `N.hasOneUse()`, and returns `false` at `-O0`, because otherwise the inner value must be computed anyway and folding would duplicate work;
- it is legal to fold. `IsLegalToFold` checks that absorbing the node cannot create a cycle with another path from the root to it, and that chain and glue ordering stays valid, so a load is only merged if no store or call sits between it and the root;
- for a `ComplexPattern`, the C++ function agrees. For example `SelectAddrModeXRO` refuses an `add` whose result is also used by a non-memory instruction, because the add has to be kept alive anyway.

When a fold is refused the longer pattern fails and a shorter one matches instead. This is how `add x, (shl y, 3)` degrades to `UBFM` plus `ADDWrr` when the `shl` is shared.

**Sources:** [llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp:2420-2425](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp#L2420-L2425), [llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp:2429-2495](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp#L2429-L2495), [llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp:1490-1507](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp#L1490-L1507)

## Worked Example: `x + (y << 3)` Becomes One Instruction

DAG at selection time (after legalization and the last combine):

```text
t5: i32 = shl t3, Constant:i64<3>
t6: i32 = add t2, t5
```

The walk reaches `t6` first (root-first). The matcher switches on `ISD::ADD` and `i32`, then tries candidates in priority order. The `ADDWrs` candidate has the shape `(add GPR32:$Rn, (arith_shifted_reg32 ...))`. `OPC_CheckComplexPat` calls `SelectArithShiftedRegister` on `t5`; that calls `SelectShiftedRegister`, which sees a `shl` by a constant, sets `Reg = t3` and `Shift = TargetConstant(LSL, 3)`, and checks `isWorthFoldingALU`. All checks pass, `OPC_EmitNode` creates `ADDWrs t2, t3, TargetConstant<3>` and `OPC_CompleteMatch` replaces `t6`. `t5` is now unused and is skipped later in the sweep.

The real MIR is `%2:gpr32 = ADDWrs %0, %1, 3` and the assembly `add w0, w0, w1, lsl #3`. The immediate `3` is the encoded shifter operand (type LSL, amount 3).

**Sources:** [llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp:1023-1045](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/Target/AArch64/AArch64ISelDAGToDAG.cpp#L1023-L1045), [llvm/lib/Target/AArch64/AArch64InstrFormats.td:1286-1305](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/Target/AArch64/AArch64InstrFormats.td#L1286-L1305), [llvm/lib/Target/AArch64/AArch64InstrFormats.td:3118-3121](https://github.com/llvm/llvm-project/blob/7a941dfb2877a0b8cf30323fefa85ad019e0b0f5/llvm/lib/Target/AArch64/AArch64InstrFormats.td#L3118-L3121)
