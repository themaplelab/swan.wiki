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
      "0x7ff22cd64bb0"
    CALL
      FUNCTION_EXPR
        "out.source() -> Swift.String"
      "do"
  ASSIGN
    VAR
      "out.sourced : Swift.String"
    VAR
      "0x7ff22cd64bb0"
  ASSIGN
    VAR
      "0x7ff22cd64a90"
    VAR
      "out.sourced : Swift.String"
  ASSIGN
    VAR
      "0x7ff22cd64df0"
    CALL
      FUNCTION_EXPR
        "out.sink(sunk: Swift.String) -> ()"
      "do"
      VAR
        "0x7ff22cd64a90"
  ASSIGN
    VAR
      "0x7ff22cd64d30"
    OBJECT_LITERAL
      "STRUCT"
      "_value"
      "0"
  RETURN
    VAR
      "0x7ff22cd64d30"
```
**out.source() -> Swift.String**
```
100555887:BLOCK
  LABEL_STMT
    "0"
  ASSIGN
    VAR
      "0x7ff22cd61620"
    "I'm bad"
  RETURN
    VAR
      "0x7ff22cd61620"
```
**out.sink(sunk: Swift.String) -> ()**
```
717356484:BLOCK
  LABEL_STMT
    "0"
  ASSIGN
    VAR
      "0x7ff22cd63e10"
    OBJECT_LITERAL
      "TUPLE"
      "0"
      VAR
        "0x7ff22cd63e10_value/pointer"
      "1"
      OBJECT_REF
        THIS
        "0"
  ASSIGN
    VAR
      "0x7ff22cd64250"
    VAR
      "0x7ff23080c028"
  ASSIGN
    OBJECT_REF
      "0x7ff22cd63e10"
      "1"
    VAR
      "0x7ff22cd64250"
  ASSIGN
    VAR
      "0x7ff22cd648d0"
    OBJECT_REF
      "0x7ff22cd63e10"
      "0"
  ASSIGN
    VAR
      "0x7ff22cd63560"
    OBJECT_LITERAL
      "TUPLE"
  RETURN
    VAR
      "0x7ff22cd63560"

```
WALA IR:
```
<Code body of function LtestTaint.swift>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..2]
    -> BB1
    -> BB2
BB2[3..7]
    -> BB2
    -> BB3
BB3[8..9]
    -> BB4
    -> BB5
BB4[10..11]
    -> BB5
BB5[-1..-2]
Instructions:
BB0
BB1
0   v2 = new <JavaScriptLoader,LArray>@0      [2=[arguments]]
1   v14 = new <JavaScriptLoader,LtestTaint.swift/out.source() -> Swift.String>@1
2   v13 = invoke v14@2 exception:v16          [13=[0x7ff22cd64bb0, out.sourced : Swift.String, 0x7ff22cd64a90]]
BB2
6   v18 = new <JavaScriptLoader,LtestTaint.swift/out.sink(sunk: Swift.String) -> ()>@6
7   v17 = invoke v18@7 v13 exception:v20      [17=[0x7ff22cd64df0]13=[0x7ff22cd64bb0, out.sourced : Swift.String, 0x7ff22cd64a90]]
BB3
9   fieldref v21:#STRUCT.v22:#_value = v3:#0 = v3:#0 [21=[0x7ff22cd64d30]]
BB4
11   return v21:#STRUCT                       [21=[0x7ff22cd64d30]]
BB5
```
```
<Code body of function LtestTaint.swift/out.source() -> Swift.String>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..2]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
0   v1 = new <JavaScriptLoader,LArray>@0     testTaint.swift@[1:1]->[3:1] [1=[arguments]]
2   return v9:#I'm bad                       testTaint.swift@[1:1]->[3:1] [9=[0x7ff22cd61620]]
BB2
```
```
<Code body of function LtestTaint.swift/out.sink(sunk: Swift.String) -> ()>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..1]
    -> BB2
    -> BB7
BB2[2..4]
    -> BB3
    -> BB7
BB3[5..5]
    -> BB4
    -> BB7
BB4[6..8]
    -> BB5
    -> BB7
BB5[9..11]
    -> BB6
    -> BB7
BB6[12..14]
    -> BB7
BB7[-1..-2]
Instructions:
BB0
BB1
0   v2 = new <JavaScriptLoader,LArray>@0     testTaint.swift@[5:1]->[7:1] [2=[arguments]]
1   fieldref v20:#TUPLE.v21:#0 = v7 = v7     testTaint.swift@[5:1]->[7:1] [20=[0x7ff22cd63560]7=[0x7ff22cd63e10_value/pointer]]
BB2
3   v6 = prototype_values(v1)                testTaint.swift@[5:1]->[7:1] [1=[0x7ff23080c028, 0x7ff22cd64250]]
4   v23 = getfield < JavaScriptLoader, LRoot, 0, <JavaScriptLoader,LRoot> > v6testTaint.swift@[5:1]->[7:1]
BB3
5   fieldref v20:#TUPLE.v22:#1 = v23 = v23   testTaint.swift@[5:1]->[7:1] [20=[0x7ff22cd63560]]
BB4
8   fieldref v25:#0x7ff22cd63e10.v26:#1 = v1 = v1testTaint.swift@[5:1]->[7:1] [1=[0x7ff23080c028, 0x7ff22cd64250]]
BB5
10   v11 = prototype_values(v25:#0x7ff22cd63e10)testTaint.swift@[5:1]->[7:1]
11   v27 = fieldref v11.v3:#0                testTaint.swift@[5:1]->[7:1] [27=[0x7ff22cd648d0]]
BB6
14   return v20:#TUPLE                       testTaint.swift@[5:1]->[7:1] [20=[0x7ff22cd63560]]
BB7
```
