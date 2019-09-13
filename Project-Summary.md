## Goals

**Primary:** Be able to run **sound** taint analysis on Swift applications. 

**Secondary:** Be able to run SWAN on iOS apps.

## Current functionality

- Partial support for SIL instructions (88/166 complete)
- Pointer elimination
- Built-in function summarization
- Function and block inlining
- Single file support
- Correct WALA IR output for simple test cases
- Source and sinks are found, but no path in between is identified.

## Current general issues

- Dynamic dispatch
  - Methods that take a pointer or otherwise non-primitive type cannot be inlined, and therefore the best we can do is pass by value. We cannot change the underlying value, only read it.
- Function references which should be inlined but are never called are problematic because WALA will look for a `CAstEntity` that represents that function expression.
- Types
  - JS only supports "Any" type. So even though we keep track of types and map them, we lose that information on the WALA IR side because JS will complain if you given it a different type.
  - There is a lot of "assignment folding" and value copying, which might mess up types. This needs to be carefully checked that type information is not lost or overlooked.
- No easy way to handle closures, so we treat them as regular function calls.
- `partial_apply`'s behaviour is strange and needs to be translated.
- We can use a compiler shim to capture the frontend arguments going to `swiftc`, which we can then use in the `performFrontend()` call, but it seems to compile all of the files (modules) in one go. This doesn't fit the current architecture as the WALA translator architecture expects to translate a single module (file) at a time. Also, some of the captured arguments make the `performFrontend()` fail. One possible workaround to this is to do the whole compilation call _each_ time, and then only process the `SILModule` that represents the current module. This is not ideal.

## Blockers

**What**: Taint analysis - source and sink identified, but not path in between (`testTaint.swift`)  
**Why**: Cannot write other simple taint analysis tests.  
**Resolve**: Talk with Julian.

**What**: `partial_apply` is strange - used in a thunk in `scopedFunctions-test.swift` if `x` is printed, but only one argument is given out of 3 and it doesn't act like a "regular" partial application/curry.  
**Why**: `partial_apply` is a common instruction that hinders the translation of other test cases.  
**Resolve**: research this instruction further

**What**: `test31-stringClasses.swift` results in a `has no body!` error for one of the functions, which is 
strange because it was working before.  
**Why**: This issue will probably come up in other test cases and is completely unexpected.  
**Resolve**: Talk with Julian.

## Nice to haves

- Automatic test case verification. A direct string comparison of the WALA IR output is probably the quickest way to do this. Once the IR is verified, it shouldn't really change even if the CAst does due to WALA's optimizations. It would ensure that changing the functionality of an instruction doesn't break the translation of previous test cases.
- SwiftBench. (our own version of DroidBench)
- Recorded use cases of each instruction. Often times the SIL.rst documentation is not enough to translate the instruction. For instance, where the operands come from, or how the result is used.

## What isn't blocked

- `SWITCH` alternative (we can't use that node for our purposes)
- figuring out a way to concatenate casts (without `ASSIGN`) while preserving types
- comb over current translation for type breaks 
- catalogue use cases of instructions (`out.sil` should still generate even if there is a failure on the Java side)
- document the rest of the translated instructions

