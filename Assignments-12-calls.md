# Stage 11: Calls

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [llvm/lib/Target/AArch64/AArch64ISelLowering.cpp](https://github.com/llvm/llvm-project/blob/a2171756dd5d690faf30bafe63810d1dc6cdb342/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp)
- [llvm/lib/Target/AArch64/AArch64RegisterInfo.cpp](https://github.com/llvm/llvm-project/blob/a2171756dd5d690faf30bafe63810d1dc6cdb342/llvm/lib/Target/AArch64/AArch64RegisterInfo.cpp)

</details>
Make functions call each other, including recursion and stack arguments.

## Purpose and Scope

`LowerCall`, `ToyISD::CALL`, `CALL` instruction (`isCall`, `Defs = [LR]`), call-frame pseudos, `getCallPreservedMask`.

## Read First

- [Calling conventions](Bringup-06-calling-conventions)
- [LowerCall](Calling-Conventions-05-lower-call)
- [Callconv custom backend](Calling-Conventions-09-custom-backend)
- [Frame: callee saves](Frame-Lowering-05-callee-saves)

## Tasks

1. Implement `LowerCall` following the Toy version on the [callconv custom backend page](Calling-Conventions-09-custom-backend).
2. `ADJCALLSTACKDOWN/UP` registered in the `ToyInstrInfo` constructor; `eliminateCallFramePseudoInstr`.
3. Save `lr` and used callee-saved registers in the prologue (default spill path).

## Tests

Recursive `fib(n)`, a call with six arguments, a call whose result is used after another call. Check `lr` is saved only in non-leaf functions.

## Done When

- [ ] Recursion correct
- [ ] Stack arguments at the right offsets
- [ ] Values live across calls are in callee-saved registers

## Stretch

Sibling calls ([tail calls](Calling-Conventions-08-tail-calls)) and varargs ([special arguments](Calling-Conventions-07-special-args)).

Next: stage 12. All Toy code and expected output on this page are **illustrative, not LLVM source and not tool output**; your exact output may differ.
