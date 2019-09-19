### testTaint.swift

Swift:
```
func source() -> String {
    return "I'm bad";
}

func sink(sunk: String) {
    print(sunk);
}

let sourced = source();
sink(sunk: sourced);
```
SIL:
```
sil_stage raw

import Builtin
import Swift
import SwiftShims

func source() -> String

func sink(sunk: String)

@_hasStorage @_hasInitialValue let sourced: String { get }

// sourced
sil_global hidden [let] @$s3out7sourcedSSvp : $String

// main
sil [ossa] @main : $@convention(c) (Int32, UnsafeMutablePointer<Optional<UnsafeMutablePointer<Int8>>>) -> Int32 {
bb0(%0 : $Int32, %1 : $UnsafeMutablePointer<Optional<UnsafeMutablePointer<Int8>>>):
  alloc_global @$s3out7sourcedSSvp                // id: %2
  %3 = global_addr @$s3out7sourcedSSvp : $*String // users: %7, %6
  // function_ref source()
  %4 = function_ref @$s3out6sourceSSyF : $@convention(thin) () -> @owned String // user: %5
  %5 = apply %4() : $@convention(thin) () -> @owned String // user: %6
  store %5 to [init] %3 : $*String                // id: %6
  %7 = load_borrow %3 : $*String                  // users: %10, %9
  // function_ref sink(sunk:)
  %8 = function_ref @$s3out4sink4sunkySS_tF : $@convention(thin) (@guaranteed String) -> () // user: %9
  %9 = apply %8(%7) : $@convention(thin) (@guaranteed String) -> ()
  end_borrow %7 : $String                         // id: %10
  %11 = integer_literal $Builtin.Int32, 0         // user: %12
  %12 = struct $Int32 (%11 : $Builtin.Int32)      // user: %13
  return %12 : $Int32                             // id: %13
} // end sil function 'main'

// source()
sil hidden [ossa] @$s3out6sourceSSyF : $@convention(thin) () -> @owned String {
bb0:
  %0 = string_literal utf8 "I'm bad"              // user: %5
  %1 = integer_literal $Builtin.Word, 7           // user: %5
  %2 = integer_literal $Builtin.Int1, -1          // user: %5
  %3 = metatype $@thin String.Type                // user: %5
  // function_ref String.init(_builtinStringLiteral:utf8CodeUnitCount:isASCII:)
  %4 = function_ref @$sSS21_builtinStringLiteral17utf8CodeUnitCount7isASCIISSBp_BwBi1_tcfC : $@convention(method) (Builtin.RawPointer, Builtin.Word, Builtin.Int1, @thin String.Type) -> @owned String // user: %5
  %5 = apply %4(%0, %1, %2, %3) : $@convention(method) (Builtin.RawPointer, Builtin.Word, Builtin.Int1, @thin String.Type) -> @owned String // user: %6
  return %5 : $String                             // id: %6
} // end sil function '$s3out6sourceSSyF'

// String.init(_builtinStringLiteral:utf8CodeUnitCount:isASCII:)
sil [serialized] [always_inline] [readonly] [_semantics "string.makeUTF8"] @$sSS21_builtinStringLiteral17utf8CodeUnitCount7isASCIISSBp_BwBi1_tcfC : $@convention(method) (Builtin.RawPointer, Builtin.Word, Builtin.Int1, @thin String.Type) -> @owned String

// sink(sunk:)
sil hidden [ossa] @$s3out4sink4sunkySS_tF : $@convention(thin) (@guaranteed String) -> () {
// %0                                             // users: %8, %1
bb0(%0 : @guaranteed $String):
  debug_value %0 : $String, let, name "sunk", argno 1 // id: %1
  %2 = integer_literal $Builtin.Word, 1           // user: %4
  // function_ref _allocateUninitializedArray<A>(_:)
  %3 = function_ref @$ss27_allocateUninitializedArrayySayxG_BptBwlF : $@convention(thin) <τ_0_0> (Builtin.Word) -> (@owned Array<τ_0_0>, Builtin.RawPointer) // user: %4
  %4 = apply %3<Any>(%2) : $@convention(thin) <τ_0_0> (Builtin.Word) -> (@owned Array<τ_0_0>, Builtin.RawPointer) // user: %5
  (%5, %6) = destructure_tuple %4 : $(Array<Any>, Builtin.RawPointer) // users: %19, %16, %7
  %7 = pointer_to_address %6 : $Builtin.RawPointer to [strict] $*Any // user: %9
  %8 = copy_value %0 : $String                    // user: %10
  %9 = init_existential_addr %7 : $*Any, $String  // user: %10
  store %8 to [init] %9 : $*String                // id: %10
  // function_ref default argument 1 of print(_:separator:terminator:)
  %11 = function_ref @$ss5print_9separator10terminatoryypd_S2StFfA0_ : $@convention(thin) () -> @owned String // user: %12
  %12 = apply %11() : $@convention(thin) () -> @owned String // users: %18, %16
  // function_ref default argument 2 of print(_:separator:terminator:)
  %13 = function_ref @$ss5print_9separator10terminatoryypd_S2StFfA1_ : $@convention(thin) () -> @owned String // user: %14
  %14 = apply %13() : $@convention(thin) () -> @owned String // users: %17, %16
  // function_ref print(_:separator:terminator:)
  %15 = function_ref @$ss5print_9separator10terminatoryypd_S2StF : $@convention(thin) (@guaranteed Array<Any>, @guaranteed String, @guaranteed String) -> () // user: %16
  %16 = apply %15(%5, %12, %14) : $@convention(thin) (@guaranteed Array<Any>, @guaranteed String, @guaranteed String) -> ()
  destroy_value %14 : $String                     // id: %17
  destroy_value %12 : $String                     // id: %18
  destroy_value %5 : $Array<Any>                  // id: %19
  %20 = tuple ()                                  // user: %21
  return %20 : $()                                // id: %21
} // end sil function '$s3out4sink4sunkySS_tF'

// _allocateUninitializedArray<A>(_:)
sil [serialized] [always_inline] [_semantics "array.uninitialized_intrinsic"] @$ss27_allocateUninitializedArrayySayxG_BptBwlF : $@convention(thin) <τ_0_0> (Builtin.Word) -> (@owned Array<τ_0_0>, Builtin.RawPointer)

// default argument 1 of print(_:separator:terminator:)
sil hidden_external [serialized] @$ss5print_9separator10terminatoryypd_S2StFfA0_ : $@convention(thin) () -> @owned String

// default argument 2 of print(_:separator:terminator:)
sil hidden_external [serialized] @$ss5print_9separator10terminatoryypd_S2StFfA1_ : $@convention(thin) () -> @owned String

// print(_:separator:terminator:)
sil @$ss5print_9separator10terminatoryypd_S2StF : $@convention(thin) (@guaranteed Array<Any>, @guaranteed String, @guaranteed String) -> ()
```


AST (`DECL_STMT`s omitted for readability):

**main**
```
611437735:BLOCK
  LABEL_STMT
    "0"
  ASSIGN
    VAR
      "out.sourced : Swift.String"
    NEW
      "$String"
  ASSIGN
    VAR
      "0x7ff3d2c46ea0"
    CALL
      FUNCTION_EXPR
        "out.source() -> Swift.String"
      "do"
      "self"
  ASSIGN
    VAR
      "out.sourced : Swift.String"
    VAR
      "0x7ff3d2c46ea0"
  ASSIGN
    VAR
      "0x7ff3d2c46d80"
    VAR
      "0x7ff3d2c46ea0"
  ASSIGN
    VAR
      "0x7ff3d2c470e0"
    CALL
      FUNCTION_EXPR
        "out.sink(sunk: Swift.String) -> ()"
      "do"
      "self"
      VAR
        "0x7ff3d2c46d80"
  RETURN
    OBJECT_LITERAL
      NEW
        "$Int32"
      "_value"
      "0"
```
**out.source() -> Swift.String**
```
100555887:BLOCK
  LABEL_STMT
    "0"
  ASSIGN
    VAR
      "0x7ff3d2f360d0"
    "I'm bad"
  RETURN
    VAR
      "0x7ff3d2f360d0"
```
**out.sink(sunk: Swift.String) -> ()**
```
717356484:BLOCK
  LABEL_STMT
    "0"
  ASSIGN
    VAR
      "0x7ff3d2c46270"
    VAR
      "0x7ff3d508f380"
  ECHO
    VAR
      "0x7ff3d2c46270"
  ASSIGN
    VAR
      "0x7ff3d2c458b0"
    OBJECT_LITERAL
      NEW
        "$()"
  RETURN
    VAR
      "0x7ff3d2c458b0"
```
WALA IR:
```
<Code body of function Lmain>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..4]
    -> BB1
    -> BB2
BB2[5..9]
    -> BB2
    -> BB3
BB3[10..12]
    -> BB4
    -> BB5
BB4[13..13]
    -> BB5
BB5[-1..-2]
Instructions:
BB0
BB1
0   v2 = new <JavaScriptLoader,LArray>@0      [2=[arguments]]
1   v13 = new <JavaScriptLoader,L$String>@1   [13=[out.sourced : Swift.String]]
3   v15 = new <JavaScriptLoader,Lmain/out.source() -> Swift.String>@3
4   v14 = invoke v15@4 v17:#self exception:v18 [14=[0x7ff3d2c46ea0, 0x7ff3d2c46d80]]
BB2
8   v20 = new <JavaScriptLoader,Lmain/out.sink(sunk: Swift.String) -> ()>@8
9   v19 = invoke v20@9 v17:#self,v14 exception:v22 [19=[0x7ff3d2c470e0]14=[0x7ff3d2c46ea0, 0x7ff3d2c46d80]]
BB3
11   v23 = new <JavaScriptLoader,L$Int32>@11 
12   fieldref v23.v24:#_value = v3:#0 = v3:#0
BB4
13   return v23                              
BB5
```
```
<Code body of function Lmain/out.source() -> Swift.String>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..2]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
0   v2 = new <JavaScriptLoader,LArray>@0     testTaint.swift@[1:1]->[3:1] [2=[arguments]]
2   return v10:#I'm bad                      testTaint.swift@[1:1]->[3:1] [10=[0x7ff3d2f360d0]]
BB2
```
```
<Code body of function Lmain/out.sink(sunk: Swift.String) -> ()>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..5]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
0   v3 = new <JavaScriptLoader,LArray>@0     testTaint.swift@[5:1]->[7:1] [3=[arguments]]
2   echo/print v2                            testTaint.swift@[5:1]->[7:1] [2=[0x7ff3d508f380, 0x7ff3d2c46270]]
3   v19 = new <JavaScriptLoader,L$()>@3      testTaint.swift@[5:1]->[7:1] [19=[0x7ff3d2c458b0]]
5   return v19                               testTaint.swift@[5:1]->[7:1] [19=[0x7ff3d2c458b0]]
BB2
```
```
FOUND SOURCE:function Lmain/out.source() -> Swift.String
FOUND SINK:<Code body of function Lmain/out.sink(sunk: Swift.String) -> ()>
[NORMAL do:[0x7ff3d2c470e0]: 19 = invoke 20@9 17,14 exception:22 Node: <Code body of function Lmain> Context: Everywhere, PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22 v14, NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[4]14 = invoke 15@4 17 exception:18]
FOUND SINK:<Code body of function Lmain/out.sink(sunk: Swift.String) -> ()>
[NORMAL do:[0x7ff3d2c470e0]: 19 = invoke 20@9 17,14 exception:22 Node: <Code body of function Lmain> Context: Everywhere, PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22 v14, NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[4]14 = invoke 15@4 17 exception:18]
*** NO TAINT ANALYSIS PATHS ***
```
### SDG
```
NORMAL fakeRootMethod:2 = new <JavaScriptLoader,Lmain>@0 Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere
 --> NORMAL fakeRootMethod:3 = invoke 2@1 exception:4 Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere
 --> PARAM_CALLER:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere[1]3 = invoke 2@1 exception:4 v2

NORMAL fakeRootMethod:3 = invoke 2@1 exception:4 Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere

PARAM_CALLER:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere[1]3 = invoke 2@1 exception:4 v2
 --> PARAM_CALLEE:Node: <Code body of function Lmain> Context: Everywhere v1

NORMAL_RET_CALLER:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere[1]3 = invoke 2@1 exception:4

METHOD_ENTRY:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere

METHOD_EXIT:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere

NORMAL do:[arguments]: 2 = new <JavaScriptLoader,LArray>@0 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[out.sourced : Swift.String]: 13 = new <JavaScriptLoader,L$String>@1 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:15 = new <JavaScriptLoader,Lmain/out.source() -> Swift.String>@3 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fabb492e030, 0x7fabb492de70]: 14 = invoke 15@4 17 exception:18 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[4]14 = invoke 15@4 17 exception:18 v15

NORMAL do:[0x7fabb492e030, 0x7fabb492de70]: 14 = invoke 15@4 17 exception:18 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[4]14 = invoke 15@4 17 exception:18 v15
 --> PARAM_CALLEE:Node: <Code body of function Lmain/out.source() -> Swift.String> Context: Everywhere v1

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[4]14 = invoke 15@4 17 exception:18 v17

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[4]14 = invoke 15@4 17 exception:18
 --> NORMAL do:[0x7fabb492e2d0]: 19 = invoke 20@9 17,14 exception:22 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22 v14

NORMAL do:20 = new <JavaScriptLoader,Lmain/out.sink(sunk: Swift.String) -> ()>@8 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fabb492e2d0]: 19 = invoke 20@9 17,14 exception:22 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22 v20

NORMAL do:[0x7fabb492e2d0]: 19 = invoke 20@9 17,14 exception:22 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22 v20
 --> PARAM_CALLEE:Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere v1

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22 v17
 --> PARAM_CALLEE:Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere v2

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22 v14

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22

NORMAL do:23 = new <JavaScriptLoader,L$Int32>@11 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:fieldref 23.24 = 3 = 3 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:return 23 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:fieldref 23.24 = 3 = 3 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:return 23 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere[1]3 = invoke 2@1 exception:4

METHOD_ENTRY:Node: <Code body of function Lmain> Context: Everywhere

METHOD_EXIT:Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[arguments]: 2 = new <JavaScriptLoader,LArray>@0 Node: <Code body of function Lmain/out.source() -> Swift.String> Context: Everywhere

NORMAL do:return 10 Node: <Code body of function Lmain/out.source() -> Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain/out.source() -> Swift.String> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain/out.source() -> Swift.String> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain/out.source() -> Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[4]14 = invoke 15@4 17 exception:18

METHOD_ENTRY:Node: <Code body of function Lmain/out.source() -> Swift.String> Context: Everywhere

METHOD_EXIT:Node: <Code body of function Lmain/out.source() -> Swift.String> Context: Everywhere

NORMAL do:[arguments]: 3 = new <JavaScriptLoader,LArray>@0 Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere

NORMAL do:echo/print 2  Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere

NORMAL do:[0x7fabb492dc20]: 19 = new <JavaScriptLoader,L$()>@3 Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere
 --> NORMAL do:return 19 Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere

NORMAL do:return 19 Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere v1

PARAM_CALLEE:Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere v2
 --> NORMAL do:echo/print 2  Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere

NORMAL_RET_CALLEE:Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22

METHOD_ENTRY:Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere

METHOD_EXIT:Node: <Code body of function Lmain/out.sink(sunk: Swift.String) -> ()> Context: Everywhere
```
### Reachable paths
```
[NORMAL do:[0x7ff3d2c470e0]: 19 = invoke 20@9 17,14 exception:22 Node: <Code body of function Lmain> Context: Everywhere, PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[9]19 = invoke 20@9 17,14 exception:22 v14, NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[4]14 = invoke 15@4 17 exception:18]
```