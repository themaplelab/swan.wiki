# SWift InteRmediate Language (SWIRL)

## Abstract

SWIRL is a linear IR designed to transform [Swift Intermediate Language](https://github.com/apple/swift/blob/main/docs/SIL.rst) (SIL) into a simplified representation for use with static analysis engines. SWIRL was specifically designed in order to bridge the gap between SIL and [Synchronized Pushdown Systems](https://karimali.ca/resources/papers/spds.pdf) (SPDS). The SIL to SWIRL translation process features the following:

- Removes/ignores low-level memory operations that have no effect on dataflow or analysis.
- Converts pointers to references. This includes resolving any dataflow semantics that are not compatible with reference based semantics through a process called *field aliasing*.
- Simplifies SIL into a minimal instruction set that preserves relevant dataflow and operations.

**Drawbacks**

- No source information for functions or function arguments. This is due to a limitation in the plain-text SIL printer of the Swift compiler.
- Field aliasing is not context sensitive and therefore doesn't work interprocedurally. This means that some dataflow may be lost (under-approximated). However, this is rare. If this does happen, usually the address of a field is grabbed and then given to another function.
- Closures are not currently supported (`partial_apply`).

SWIRL is naturally quite similar to SIL in its data structures and general design, although it is far more "static" in that it is more explicit with dataflow and types. 

## SWIRL

SWIRL is generated in two main stages that are directly inspired by SIL's two-stage process.

1. *SWIRLGen* produces *raw SWIRL*. SWIRL at this stage is translated mostly verbatim from SIL without any guarantees or semantic transformations.
2. *SWIRLPass* produces *canonical SWIRL* from raw SWIRL.

### SWIRLGen and raw SWIRL

SWIRLGen produces raw SWIRL by blindly translating SIL into SWIRL instructions. This stage doesn't verify if the functions, basic blocks, and values that SIL instructions reference exist. Every function, basic block, and instruction is translated without any significant context. Compilation from SIL into raw SWIRL is mostly trivial because SWIRL's instruction set is designed to funnel SIL instructions into it directly. The relationship between SIL and SWIRL instructions is generally many-to-one" because multiple SIL instructions can translate into a single SWIRL instruction. However, there are some cases where a SIL instruction may be translated into multiple SWIRL instructions in an effort to reduce the amount of instructions SWIRL needs. These are the main properties of raw SWIRL/SWIRLGen:

- No guarantee that referenced functions, blocks, and values exist.
- Contains raw-only instructions and instruction properties that are only valid in raw SWIRL.These are later resolved by SWIRLPass.
- Does as much translation as possible without any significant context that isn't immediately available from the SIL.
- Some instructions are similar or exactly the same as their SIL counterpart. Semantically complex instructions are resolved into simpler instructions by SWIRLPass.

#### Types

SIL types are tricky and complicated because they are a combination of ObjC, SIL, and Swift types. SWIRLGen tries to convert SIL types to SWIRL types (which are just named types) as best as possible based on the SIL documentation. SIL tends to have many implicit type conversions. For instance, many instructions modify the type of the operand to produce the result type. For now, some type conversions are placeholders because we do not know exactly what the type semantics are for some instructions. For instance, type attributes are sometimes added or removed from the result of an instruction.

To maintain type fidelity, we try to respect SIL's type semantics and conversions. However, SWIRL does not have a type cast instruction and ignores SIL's type casting instructions, so there can be implicit type conversions in SWIRL. In the future, we may add a simple instruction to make type casting explicit. Swift is a type-safe language, anyway.

#### Coroutines

While SIL does have asymmetric coroutines, preserving their dataflow is not essential. Therefore, `begin_apply` is treated as `apply`, and `abort_apply` and `end_apply` are ignored.

This dataflow can be approximated by doing the following.

- Treat `yield` instructions as returns but keep the control flow semantics (branch to both `resume` and `unwind` blocks after yielding). Note: `yield` can (rarely) have multiple operands, so returning only the first yielded value can sometimes be an under-approximation.
- Treat `unwind` instructions as returns of a new object of the function return type.

These approximations should not cause any practical dataflow issues because coroutines seem to mostly be used for deallocating the yielded value after the caller is done with it. We have yet to see any interesting dataflow that is truly "back and forth."

#### Globals

SIL has two types of globals: one that needs to be initialized inside of a static pseudo-function (called "global variable static initializer list") with the `object` instruction, and one that is just initialized with `alloc_global` at some point in the program. We can't handle the `object` instruction correctly due to missing type initialization information so we ignore the initialization functions. This is okay because the initializer list can't practically taint the object. We also ignore the `alloc_global` instruction. Instead, SWIRLGen creates a fake function called `SWAN_FAKE_MAIN` and initializes all globals there for explicitness. Then, the fake function calls the actual `main` function. 

Globals are treated as static fields of a singleton class. This is done through `singleton_read` and `singleton_write`. This was inspired by how SPDS handles globals and was done to make SWIRL globals easier to map to SPDS rules. The globals belong to an arbitrarily named class. For now, the default class is called "Globals," but this will likely change for cross-module support to avoid conflicts. Note: "class" is used here in an abstract sense - SWIRL doesn't have classes.

#### Dynamic Dispatch

SIL's dynamic dispatch lookup tables (*value* and *witness* tables) allow us to reconstruct a type hierarchy containing Swift's class/protocol relationships. We also include method/class relationships, so the graph is not limited to type relationships. We can use that graph, called a Dynamic Dispatch Graph (DDG), to find what functions `dynamic_ref` instructions resolve to. Furthermore, the resolution can be pruned in an RTA fashion during CG construction. Every function has a list of instantiated types that is created during SWIRLGen.

The DDG has different types of nodes.

- Class
- Protocol
- Method
- Index

Resolving a `dynamic_ref` instruction is a traversal problem on the DDG. Each `dynamic_ref` instruction has an index, and each index is represented by an Index node in the graph. Therefore, the index node is the starting point for each resolution. The traversal can be constrained with types (for RTA) by only looking at methods that have edges from given types.

#### Field Aliasing

SIL has instructions that take the address of a field or otherwise element under a non-primitive value. This presents a problem for a reference-based analysis. Therefore, we use a technique called *field aliasing* to alias the field of an object. Then, we look for uses of the aliases and resolve them depending on how they are used. SWIRLGen adds the `[alias ...]` property to `field_read` instructions when the SIL instruction is taking the address of a field/element. Aliases are resolved in SWIRLPass. 

If a `field_read` is an alias, then a new pointer must be created and that field value must be written to it as a default under-approximation. e.g.,

```
SIL:   %1 = some_sil_instruction %0, field_foo

SWIRL: %1 = new $`*T`
       %new = field_read [alias %1] %0, field_foo, $`T`
       pointer_write %new to %1
```

Resolving these aliases is explained in *Field Alias Resolution*.

### SWIRLPass and canonical SWIRL

SWIRLPass encompasses all translator passes that work to produce a final _canonical SWIRL_. This is the probably the most volatile part of SWIRL, currently. For instance, we may add "guarantee" passes in the future. The following passes are run on raw SWIRL to achieve canonical SWIRL.

#### Field Alias Resolution

As specified in *Field Aliasing*, field aliases are under-approximated with a generated pointer by default. However, there is a case where further transformations are required. 

If the alias is used as a `pointer_write` destination, excluding the generated `pointer_write` that succeeds `field_read` aliased instructions, change `pointer_write` to `field_write`. e.g.,

```
%1 = new $`*T`
%new = field_read [alias %1] %0, field_foo, $`T`
pointer_write %new to %1
[...]
pointer_write %2 to %1 -> field_write %2 to %0, field_foo
```

All other instructions use the generated pointer (no action required). If the value is used as a basic block argument or goes inter-procedural, dataflow on that value is likely under-approximated (depending on if its written to in any meaningful way, such as with a taint). In those cases, any write to the pointer will not result in the aliased field value itself changing. SIL causes under-approximation like this when field aliases are used as `apply` arguments, especially in Swift class [`modify`](https://github.com/apple/swift/blob/main/docs/SIL.rst#coroutine-types) functions. This may be a problematic under-approximation for false-negatives. However, nothing further can be done at the translation/IR level.

#### Simplification

This pass simplifies SWIRL down to simplify instruction semantics and provide easier translation to receiving analysis engine IRs.

**cond_br**

```
bb0:  
  cond_br %1, true bb1, false bb2
// ----- to -----
bb0:
  br_if %1, bb1
bb0_0: // new branch
  br bb2
```

**switch**

```
bb0:
  switch %0, case %1 : bb1, case %2 : bb2, ..., default bb3
// ----- to -----
bb0:
  %1_new = binary_op %0 [eq] %1, $`Builtin.Int1`
  br_if %1_new, bb1
bb0_0:
  %2_new = binary_op %0 [eq] %2, $`Builtin.Int1`
  br_if %2_new, bb2
[...]
bb0_n:
  br bb3
```

If no default exists, last `br_if` is simply a `br`.

**switch_enum**

```
bb0:
  switch_enum %0, case "#U.Case1!enumelt" : label1, \
                  case "#U.Case2!enumelt" : label2, \
                  ...
                  default labelN
// ----- to -----
bb0:
  %1 = field_read %0, type, $`Builtin.RawPointer`
  %2 = field_read %0, data, $`Any`
  %3 = literal [string] "#U.Case1!enumelt"
  %3_new = binary_op %1 [eq] %3, $`Builtin.Int1`
  br_if %3_new, label1(%2)
bb0_0:
  %4 = literal [string] "#U.Case2!enumelt"
  %4_new = binary_op %1 [eq] %4, $`Builtin.Int1`
  br_if %4_new, label2(%2)
[...]
bb0_n;
  br labelN(%2)
```

If no default exists, last `br_if` is simply a `br`. `data` is only given as basic block argument if the basic block takes a parameter.

**unwind**

```
unwind
// ----- to -----
unwind_dummy = new $`T`
return unwind_dummy
// $`T` is the function return type
```

**try_apply**

```
  try_apply %0(%1, %2, ...), normal bb1, $`A` error bb2, $`B`
bb1(%a : $`A`):
  // normal return handled here
bb2(%b : $`B`):
  // error handled here
// ----- to -----
  %a = apply %0(%1, %2, ...), $`A`
  %b = new $`B`
  br bb1
bb1(%a : $`A`):
  // ...
bb2(%b : $`B`):
  // ...
```

`try_apply` is currently under-approximated and `throw` must not be treated as a return-to-caller. Ideally, the `throw` value needs to be given to the error block, but we just create a dummy value for now. 

**switch_enum_assign**

```
bb0:
  %n = switch_enum_assign %0, case "#U.Case1!enumelt" : %1, \
                       case "#U.Case2!enumelt" : %2, \
                       default %3, $`T`
// ----- to -----
bb0:
  switch_enum %0, case "#U.Case1!enumelt" : bb0_0, \
                  case "#U.Case2!enumelt" : bb0_1, \
                  ...
                  default bb0_default            
bb0_0:
  br cont(%1)
bb0_1:
  br cont(%2)
[...]
bb0_default;
  br cont(%3)
bb0_cont:(%n : $`Any`)
  // ...
```

Convert to the equivalent `switch_enum`, as per SIL.rst [documentation](https://github.com/apple/swift/blob/main/docs/SIL.rst#select-enum). **This must be done before `switch_enum` is simplified.**

**pointer_write**

```
pointer_write %0 to %1
// ----- to -----
field_write %0 to %1, value
```

**pointer_read**

```
%0 = pointer_read %1, $`T`
// ----- to -----
%0 = field_read %1, value, $`T`
```

#### Basic Block Argument Removal

Converts basic block arguments (which are phi nodes) to simple assignments. Also removes arguments from blocks. This is why `try_apply` error block argument must be explicitly created. Lastly, canonical SWIRL has explicit function arguments, which before were implicitly the arguments of the first block.

```
  br bb1(%0, %1)
bb1(%a, %b):
  // ...
// ----- to -----
  %a = assign %0
  %b = assign %1
  br bb1
bb1:
```

#### Control Flow Graph

SWIRLPass generates a control flow graph (CFG) for each function. The CFG can be printed before each function.

#### Symbol Table Generation

A symbol table is generated for each function and then used to make sure all referenced values exist.

## Syntax

The formatting/style of the syntax is directly influenced/inspired by SIL. This may not be up to date as we are still changing instructions.

### Values and Operands

This specification isn't exact because the SWIRL printer and parser are still WIP.

```
string-literal      ::= [A-Za-z_0-9]+
swirl-type         ::= '$' '`' string-literal '`'
swirl-identifier   ::= '`' string-literal '`'
swirl-value-name   ::= string-literal
swirl-value        ::= swirl-value-name
swirl-value        ::= 'undef'
swirl-global-value ::= sil-global-value
swirl-operand      ::= swirl-value-name ':' swirl-type
swirl-argument     ::= swirl-operand

swirl-literal      := swirl-literal-type
swirl-literal-type := '"' string-literal '"'
swirl-literal-type := int
swirl-literal-type := float

swirl-field-name   := string-literal
```

`sil-type` is a string literal because SIL types are complex and we translate SIL type to a SWIRL type by using the string representation of the type. Many components are also surrounded with ` for easier parsing.

### Functions 

```
swirl-function ::= 'swirl' swan-function-attribute?
                      swirl-function-name ':' swirl-type
                      '{' swirl-basic-block+ '}'

swan-function-name  ::= '@' '`' [A-Za-z_0-9]+ '`'
```

#### Function Attributes

Subject to change.

```
function-attribute ::= '[coroutine]'
```

Function is a coroutine.

```
function-attribute ::= '[stub]'
```

Function was autogenerated, most likely due to a function reference to a non-existing function.

```
function-attribute ::= '[model]'
```

Function is a handwritten model.

```
function-attribute ::= '[model_override]'
```

Regular function overridden with model (as opposed to stub overridden with model - i.e., `[model`).


```
function-attribute ::= '[linked]'
```

Function stub was replaced with implementation (from another Module).

### Basic Blocks

```
swirl-basic-block ::= swirl-label swirl-instruction-def* swirl-terminator
swirl-label ::= swirl-value ('(' swirl-argument (',' swirl-argument* ')')? ':'

line := [0-9]+
column := [0-9]+
swirl-loc := 'loc' url-path ':' line ':' column
swirl-instruction-result ::= swirl-value-name
swirl-instruction-result ::= (' (swirl-value-name (',' swirl-value-name)*)? ')'
swirl-instruction-source-info ::= swirl-loc?
swirl-instruction-def ::= 
  (swirl-instruction-result '=')? swirl-instruction swirl-instruction-source-info
```

Basic blocks can take in arguments. These arguments are phi values because multiple blocks can branch to the same block.

### Instructions

Syntax rules:

- Any new value(s) being created and that needs to be added to the symbol table must be a result of an instruction.

- Types must only be part of an instruction when a new value is being created. This differs from SIL's specification as types are sometimes specified for convenience/completeness.

- Whether a type is a pointer is specified for completeness. This also helps justify the instruction's usage. However, `$T` does _not_ mean that `$T` is necessarily not a pointer. e.g. `new` instruction can instantiate both pointers, and non-pointers.

- Instructions must explicitly specify the result type and cannot represent a type mutation. e.g. the following is not allowed

  ```
  swirl-instruction ::= 'foo' swirl-type
  
  %1 = foo $*T
  // %1 is of type %T
  ```

  SIL does this but SWIRL does not because no further type transformations should be made after transforming SIL to canonical SWIRL. Therefore, the `pointer_read` instruction, for instance, does not have a pointer type because it represents the concrete result type.

- Most value names start with '%' because SIL generated values start with '%'. However, this is not a requirement.

-----

### Operators

**new**

```
swirl-instruction ::= 'new' swirl-type

%1 = new $`T`
// %0 is of type T
```

New value `%1` is allocated with type `T`. The result type can also be a pointer.

**assign**

```
swirl-instruction ::= 'assign' swirl-value-name ',' swirl-type

%1 = assign %0, $`T`
// %1 will be of type T
```

Assign `%0` to `%1`. The result type can also be a pointer. This instruction is meant to be used when a `COPY` is not sufficient.

**literal**

```
swirl-instruction ::= 'literal' swirl-literal-type swirl-literal ',' swirl-type

swirl-literal-type := '[int]'
swirl-literal-type := '[float]'
swirl-literal-type := '[string]'

%1 = literal [string] "foo", $`T`
// %1 will be of type T
```

Write a literal to `%1`.

**builtin_ref**

```
swirl-instruction ::= 'builtin_ref' swirl-function-name ',' swirl-type

%1 = builtin_ref @`assumeNonNegative_Int64`, $`T`
// %1 will be of type T
```

Write an unknown builtin reference to `%1`.

**dynamic_ref**

```
swirl-instruction ::= 'dynamic_ref' swirl-function-name ',' swirl-type

%1 = dynamic_ref @`A.init`, $`T`
// %1 will be of type T
```

Write a dynamic index to %1. See the *Dynamic Dispatch* section for more information.

**function_ref**

```
swirl-instruction ::= 'function_ref' swirl-function-name ',' swirl-type

%1 = function_ref @`foo`, $`T`
// %1 will be of type T
```

Write a function reference to `%1`.

**apply**

```
swirl-instruction ::= 'apply' swirl-value-name '(' (swirl-value-name (',' swirl-value-name)*)? ')' ',' swirl-type

%r = apply %0(%1, %2, ...), $`T`
// %r will be of type T
```

Apply (call) a function given a function reference and arguments.

**array_read**

```
swirl-instruction ::= 'array_read' swirl-value-name ',' swirl-type

%1 = array_read %0, $`T`
// %1 will be of type T
```

Reads an array. No index is specified because analysis doesn't use indices. Array reads are wildcard index reads, effectively. There is no `array_write` counterpart because array elements are pointers and are written to using `pointer_write`.

**singleton_read**

```
swirl-instruction ::= 'singleton_read' swirl-identifier 'from' swirl-string ',' swirl-type

%0 = singleton_read `myglobal` from Globals, $`T`
// %0 will be of type T
```

Reads a static field from a singleton class to the result. See *Globals* section.

**singleton_write**

```
swirl-instruction ::= 'singleton_write' swirl-identifier 'to' swirl-identifier 'in' swirl-string

singleton_write %0 to `myglobal` in Globals
```

Writes a value to a static field of a singleton class.

**field_read**

```
swirl-instruction ::= 'field_read' ( '[alias ' swirl-value-name ']' )? ( '[pointer]' )? swirl-value-name ',' swirl-field-name ',' swirl-type

%1 = field_read [alias %foo] %0, bar, $`Any`
// %1 will be of type Any
```

Read an object's field into `%1`. Alias can be specified for field aliasing (see *Field Aliasing* section). Result type is unknown in plain-text SIL for instructions where `field_read` is used, therefore we cannot determine a result type. `[pointer]` is a readability specifier in canonical SWIRL to indicate this `field_read` was originally a `pointer_read`.

**field_write**

```
swirl-instruction ::= 'field_write' swirl-value-name 'to' ( '[pointer]' )? swirl-value-name ',' swirl-field-name

field_write $0 to %1, foo
```

Write `%0` to object `%1`'s `foo` field. `[pointer]` is a readability specifier in canonical SWIRL to indicate this `field_write` was originally a `pointer_write`.

**unary_op**

```
swirl-instruction ::= 'unary_op' swirl-unary-op swirl-value-name ',' swirl-type

swirl-unary-op := '[arb]'
swirl-unary-op := ...

%1 = unary_op [arb] %0, $`T`
// %1 will be of type T
```

Apply a unary operation on `%0` and write the result to `%1`. TODO: Finish operators and explain them. 

**binary_op**

```
swirl-instruction ::= 'binary_op' swirl-value-name swirl-binary-op swirl-value-name ',' swirl-type

swirl-binary-op := '[arb]'
swirl-binary-op := '[eq]'

%2 = binary_op %0 [arb] %1, $`T`
// %2 will be of type T
```

Apply a binary operation on `%0` and `%1` and write the result to `%2`.

**cond_fail**

```
swirl-instruction ::= 'cond_fail' swirl-value-name

cond_fail %0
```

Conditional runtime failure same as SIL's [`cond_fail`](https://github.com/apple/swift/blob/main/docs/SIL.rst#cond-fail) instruction. Suggested semantics: No return-to-caller and no dataflow continuation if operand is true. Because this is not a terminator, this instruction can simply be ignored as an over-approximation, but dead-code elimination could cut the CFG edge to the next instruction later (Boomerang CFG is at a statement level, not block level).

**switch_enum_assign**

```
swirl-instruction ::= 'switch_enum_assign' swirl-value-name
                          (',' swirl-enum-assign-case)* \
                          (',' 'default' swirl-value-name)? \
                          ',' swirl-type
											
swirl-enum-assign-case ::= 'case' sil-decl-ref ':' swirl-value-name

%n = switch_enum_assign %0, case "#U.Case1!enumelt" : %1, \
                       case "#U.Case2!enumelt" : %2, \
                       default %3, $`T`
// %n will be of type T
```

This instruction is the same as SIL's [ `select_enum`](https://github.com/apple/swift/blob/main/docs/SIL.rst#select-enum) instruction. **Raw only.**

**pointer_read**

```
swirl-instruction ::= 'pointer_read' swirl-value-name ',' swirl-type

%1 = pointer_read %0, $`T`
// %1 will be of type T
```

Represents a pointer read. **Raw only.**

**pointer_write**

```
swirl-instruction ::= 'pointer_write' swirl-value-name 'to' swirl-value-name

pointer_write %0 to %1
```

Represents a pointer write. **Raw only.**

### Terminators

**br**

```
swirl-instruction ::= 'br' swirl-identifier \
                         ( '(' swirl-value-name (',' swirl-value-name)* ')' )?

br bb1
br bb1 (%0, %1)
```

Branch instruction. Optionally, passes values to branch if the branch takes arguments. Canonical form uses an argument-free version of this instruction.

**br_if**

```
swirl-instruction ::= 'br_if' swirl-value-name \
                         ','  swirl-identifier \
                         ( '(' swirl-value-name (',' swirl-value-name)* ')' )?

br_if %0, bb1(%a, %b, ...)
```

Branch to block if the operand is true. The operand must be of SIL type `$Builtin.Int1`, so semantically "true" means the operand is 1. Otherwise, fall through to the next block. Canonical form uses an argument-free version of this instruction. Only used by Canonical, but is valid in Raw.

**cond_br**

```
swirl-instruction ::= 'cond_br' swirl-value-name \
                         ',' 'true' swirl-identifier \
                         ( '(' swirl-value-name (',' swirl-value-name)* ')' )?
                         ',' 'false' swirl-identifier \
                         ( '(' swirl-value-name (',' swirl-value-name)* ')' )?

cond_br %0, true bb1(%a, %b, ...), false bb2(%x, %y, ...)
```

Branches based on the whether the operand is true. The operand must be of SIL type `$Builtin.Int1`, so semantically "true" means the operand is 1. **Raw only.**

**switch**

```
swirl-instruction ::= 'switch' swirl-value-name
                          (',' swirl-switch-case)* \
                          (',' 'default' swirl-identifier)

swirl-switch-case ::= 'case' swirl-value-name ':' swirl-identifier

switch %0, case %1 : bb1, case %2 : bb2, ..., default bb3
```

This instruction is the same as SIL's [`switch_value`](https://github.com/apple/swift/blob/main/docs/SIL.rst#switch-value) instruction. Destination blocks do not take in arguments. **Raw only.**

**switch_enum**

```
swirl-instruction ::= 'switch_enum' swirl-value-name
                          (',' swirl-switch-enum-case)* \
                          (',' 'default' swirl-identifier)?
											
swirl-switch-enum-case ::= 'case' sil-decl-ref ':' swirl-identifier

switch_enum %0, case "#U.Case1!enumelt" : label1, \
                case "#U.Case2!enumelt" : label2, \
                ...
                default labelN
```

This instruction is the same as SIL's [ `switch_enum`](https://github.com/apple/swift/blob/main/docs/SIL.rst#switch-enum) instruction. Destination blocks do not take in arguments. **Raw only.**

**return**

```
swirl-instruction ::= 'return' swirl-value-name

return $0
```

Regular return instruction. While SIL instructions can have multiple results, only one value can be returned.

**throw**

```
swirl-instruction ::= 'throw' swirl-value-name

throw %0
```

Regular throw instruction. Caller must have invoked the current function with SIL `try_apply` (SIL semantics).

**try_apply**

```
swirl-instruction ::= 'try_apply' swirl-value-name \
                            '(' (swirl-value-name (',' swirl-value-name)*)? ')' \
                            ',' 'normal' swirl-identifier ',' swirl-type \
                            ',' 'error' swirl-identifier ',' swirl-type

try_apply %0(%1, %2, ...), normal bb1, $`A` error bb2, $`B`
```

This instruction is similar to SIL's [ `try_apply`](https://github.com/apple/swift/blob/main/docs/SIL.rst#try-apply) instruction, but also has the normal and error block argument types. Normal block takes function result and error block takes in thrown value (`throw` inside callee). The result and error type must be inferred from the basic block arguments. **Raw only.**

**unreachable**

```
swirl-instruction ::= 'unreachable'

unreachable
```

Control flow never reaches this instruction. Must be preceded by an `apply` instruction with the return type [ `Never`](https://developer.apple.com/documentation/swift/never). The function will abort the entire program and therefore the next instruction after `apply` is never reached. Semantics: no return-to-caller and no dataflow continuation.

**yield**

```
swirl-instruction ::= 'yield' swirl-yield-values
                         ',' 'resume' swirl-identifier
                         ',' 'unwind' swirl-identifier
                         
swirl-yield-values ::= '(' (swirl-value-name (',' swirl-identifier)*)? ')'

yield (%0, ...), resume bb1, unwind bb2
```

This instruction is the same as SIL's [`yield`](https://github.com/apple/swift/blob/main/docs/SIL.rst#yield) instruction. See the *Coroutines* section for more details on semantics.

**unwind**

```
swirl-instruction ::= 'unwind'

unwind
```

This instruction is the same as SIL's [`unwind`](https://github.com/apple/swift/blob/main/docs/SIL.rst#unwind) instruction. See the *Coroutines* section for more details on semantics. **Raw only**.

### Implicit

**COPY**

Many instructions are translated as a symbol table copy. This is done when `assign` is not necessary. This reduces the number of instructions by avoiding having `assign` instructions everywhere.

For clarity of what is being copied, this documentation defines COPY as

```
swirl-instruction ::= 'COPY' swirl-value-name 'to' swirl-value-name

COPY %0 to %1
```

However, this operation is not printed and is internal.

**NOP**

Ignore the instruction.

------

SIL to raw SWIRL translation is available [here](https://github.com/themaplelab/swan/wiki/SWIRLGen:-SIL-to-SWIRL-Compilation).