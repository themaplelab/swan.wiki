## SWIRLGen: SIL to SWIRL Compilation

This page specifies how every SIL instruction is translated into raw SWIRL. Each SIL instruction is generally shown in its minimal, example form. Refer to [this](https://github.com/apple/swift/blob/master/docs/SIL.rst) for information on SIL.

**SWIRL aims to support most SIL versions.** SIL instructions are usually added or removed, but rarely altered. Therefore, supporting multiple versions of SIL should not be problematic. The instructions listed here do not necessarily exist in the latest SIL documentation. Also, the SIL documentation isn't always reliable.

**NOTE:** Type conversions are not necessarily correct. Example: SIL.rst implies that sometimes @convention is removed, (e.g. `class_method`), but this is not to be trusted until it is found to be practically consistent.

**alloc_stack** to **new**

```
SIL:   %1 = alloc_stack $T

SWIRL: %1 = new $`*T`
```

**alloc_ref** to **new**

```
SIL:   %1 = alloc_ref $T

SWIRL: %1 = new $`T`
```

**alloc_ref_dynamic** to **new**

```
SIL:   %1 = alloc_ref_dynamic %0 : $@thick T.Type, $T

SWIRL: %1 = new $`T`
```

**alloc_box** to **new**

```
SIL:   %1 = alloc_box $T

SWIRL: %1 = new $`*T`
```

Boxes are treated like pointers.

**alloc_value_buffer** to **new**

```
SIL:   %1 = alloc_value_buffer $T in %0 : $*Builtin.UnsafeValueBuffer

SWIRL: %1 = new $`*T`
```

**alloc_global** to **NOP**

See *Globals* section.

**dealloc_stack** to **NOP**

**dealloc_box** to **NOP**

**project_box** to **COPY**

```
SIL:   %1 = project_box %0 : $@box T

SWIRL: COPY %0 to %1
```

Copy the symbol since boxes are treated as pointers. Therefore, the box reference and address of the value inside the box are equivalent.

**dealloc_ref** to **NOP**

**debug_value** to ~**NOP**

Internally rename the operand to the source name. e.g.,

```
SIL:   debug_value %0 : $HoverCar, let, name "self", argno 1
```

Will rename `%0` to `self`.

**debug_value_addr** to ~**NOP**

Same as **debug_value**.

**load** to **pointer_read**

```
SIL:   %1 = load %0 : $*T

SWIRL: %1 = pointer_read %0, $`T`
```

**store** to **pointer_write**

```
SIL:   store %0 to %1 : $*T

SWIRL: pointer_write %0 to %1
```

**load_borrow** to **pointer_read**

```
SIL:   %1 = load_borrow %0 : $*T

SWIRL: %1 = pointer_read %0, $`T`
```

**begin_borrow** to **COPY**

```
SIL:   %1 = begin_borrow %0 : $T

SWIRL: COPY %0 to %1
```

**end_borrow** to **NOP**

**copy_addr** to **MANY**

``` 
SIL:   copy_addr %0 to %1 : $*T

SWIRL: %new = pointer_read %0, $`T`
       pointer_write %new to %1
```

This is a deep copy, so `COPY` cannot be used.

**destroy_addr** to **NOP**

**index_addr** to **array_read**

```
SIL:   %2 = index_addr %0 : $*T, %1 : $Builtin.Int<n>

SWIRL: %2 = array_read [alias] %0, $`*T`
```

**begin_access** to **COPY**

```
SIL:   %1 = begin_access [read] [unknown] %0 : $*T

SWIRL: COPY %0 to %1
```

**end_access** to **NOP**

**strong_retain** to **NOP**

**strong_release** to **NOP**

**copy_unowned_value** to **assign**

```
SIL:   %1 = copy_unowned_value %0 : $T

SWIRL: %1 = assign %0, $`T`
```

**unowned_retain** to **NOP**

**load_weak** to **pointer_read**

```
SIL:   %1 = load %0 : $*@sil_weak Optional<T>

SWIRL: %1 = pointer_read %0, $`Optional<T>`
```

**store_weak** to **pointer_write**

```
SIL:   store_weak %0 to %1 : $*T

SWIRL: pointer_write %0 to %1
```

**load_unowned** to **pointer_read**

```
SIL:   %1 = load %0 : $*@sil_unowned T

SWIRL: %1 = pointer_read %0, $`T`
```

**store_unowned** to **pointer_write**

```
SIL:   store_unowned %0 to %1 : $*T

SWIRL: pointer_write %0 to %1
```

**mark_dependence** to **COPY**

```
SIL:   %2 = mark_dependence %0 : $*T on %1 : $Builtin.NativeObject

SWIRL: COPY %0 to %2
```

**is_escaping_closure** to **unary_op**

```
SIL:   %1 = is_escaping_closure %0 : $@callee_guaranteed () -> ()

SWIRL: %1 = unary_op [arb] %0, $`Builtin.Int1`
```

The result is going to be either 1 or 0. Result is always of type `Builtin.Int1`.

**copy_block** to **assign**

```
SIL:   %1 = copy_block %0 : $@convention(block) T -> U

SWIRL: %1 = assign %0, $`@convention(block) T -> U`
```

**copy_block_without_escaping** to **assign**

```
SIL:   %1 = copy_block %0 : $@convention(block) T -> U withoutEscaping %2 : $T -> U

SWIRL: %1 = assign %0, $`@convention(block) T -> U`
```

**function_ref** to **function_ref**

```
SIL:   %1 = function_ref @function : $@convention(thin) T -> U

SWIRL: %1 = function_ref @`function`, $`@convention(thin) T -> U`
```

**dynamic_function_ref** to **function_ref**

```
SIL:   %1 = dynamic_function_ref @function : $@convention(thin) T -> U

SWIRL: %1 = function_ref @`function`, $`@convention(thin) T -> U`
```

Treat as regular function ref for now. The dynamic replacement semantics have not been investigated yet.

**prev_dynamic_function_ref** to **function_ref**

```
SIL:   %1 = prev_dynamic_function_ref @function : $@convention(thin) T -> U

SWIRL: %1 = function_ref @`function`, $`@convention(thin) T -> U`
```

Again, treat as regular function ref for now.

**global_addr** to **singleton_read**

```
SIL:   %1 = global_addr @foo : $*Builtin.Word

SWIRL: %1 = singleton_read `foo` from `Globals`, $`*Builtin.Word`
```

For now, `Globals` is the singleton object name. This will likely change for cross-module support.

**integer_literal** to **literal**

```
SIL:   %1 = integer_literal $Builtin.Int<n>, 123

SWIRL: %1 = literal [integer] 123, $`Builtin.Int<n>`
```

**float_integer** to **literal**

```
SIL:   %1 = float_literal $Builtin.FP<n>, 0x3F800000

SWIRL: %1 = literal [float] 0x3F800000, $`Builtin.FP<n>`
```

**string_literal** to **literal**

```
SIL:   %1 = string_literal "asdf"

SWIRL: %1 = literal [string] "asdf", $`Builtin.RawPointer`
```

**class_method** to **dynamic_ref**

```
SIL:   %1 = class_method %0 : $T, #T.method : $@convention(class_method) U -> V

SWIRL: %1 = dynamic_ref @`T.method`, $`@convention(class_method) U -> V`
```

See the *Dynamic Dispatch* section for more information.

**objc_method** to **builtin_ref**

```
SIL:   %1 = objc_method %0 : $T, #T.method!foreign : $@convention(objc_method) U -> V

SWIRL: %1 = builtin_ref @`T.method!foreign`, $`@convention(thin) U -> V`
```

**objc_super_method** to **builtin_ref**

```
SIL:   %1 = super_method %0 : $T, #Super.method : $@convention(thin) U -> V

SWIRL: %1 = builtin_ref @`Super.method`, $`@convention(thin) U -> V`
```

**witness_method** to **dynamic_ref**

```
SIL:   %1 = witness_method $T, #Proto.method : $@convention(witness_method) <Self: Proto> U -> V

SWIRL: %1 = dynamic_ref @`Proto.method`, $`@convention(thin) <Self: Proto> U -> V`
```

**apply** to **apply**

```
SIL:   %r = apply %0(%1, %2, ...) : $(A, B, ...) -> R

SWIRL: %r = apply %0(%1, %2, ...), $`R`
```

**begin_apply** to **apply**

```
SIL:   (%anyAddr, %float, %token) = begin_apply %0(%1, %2, ...) : $@yield_once () -> (@yields @inout %Any, @yields Float)

SWIRL: %anyAddr = apply %0(%1, %2, ...) : $`(@yields @inout %Any, @yields Float)`
```

The yielded value (`%anyAddr`) is optional, so a value will be automatically generated if it does not exist to stay consistent with the `apply` return type requirement. We ignore `%float` and `%token`. See *Coroutines* section for more information.

**abort_apply** to **NOP**

**end_apply** to **NOP**

**partial_apply** to **new**

```
SIL:   %c = partial_apply %0(%1, %2, ...) : $(Z..., A, B, ...) -> R

SWIRL: %c = new $`R`
```

We don't handle closures so `new` instruction is used for now.

**builtin** to **MANY**

```
SIL:   %1 = builtin "foo"(%1 : $T, %2 : $U) : $V

SWIRL: %new = builtin_ref @`foo`, $`Any`
       %1 = apply %new(%1, %2), $`V`
```

Need to generate `builtin_ref` first (to which the result type is unknown and hence `Any`) and then apply the ref.

**metatype** to **new**

```
SIL:   %1 = metatype $T.Type

SWIRL: %1 = new $`T.Type`
```

`new` for now. Wherever a metatype is used it should be obvious it is a metatype, and, therefore, no additional handling of metatype is required for metatype allocation. These statements apply to all metatype instructions. Metatypes are important because they are used to bootstrap the AppDelegate, for instance.

**value_metatype** to **new**

```
SIL:   %1 = value_metatype $T.Type, %0 : $T

SWIRL: %1 = new $`T.Type`
```

**existential_metatype** to **new**

```
SIL:   %1 = existential_metatype $P.Type, %0 : $P

SWIRL: %1 = new $`P.Type`
```

**objc_protocol** to **new**

```
SIL:   %0 = objc_protocol #ObjCProto : $Protocol

SWIRL: %1 = new $`Protocol`
```

**retain_value** to **NOP**

**copy_value** to **COPY**

```
SIL:   %1 = copy_value %0 : $A

SWIRL: COPY %0 to %1
```

**release_value** to **NOP**

**destroy_value** to **NOP**

**autorelease_value** to **NOP**

**tuple** to **MANY**

```
SIL:   %1 = tuple (%a : $A, %b : $B, ...)
       or
       %1 = tuple $(a:A, b:B, ...) (%a, %b, ...)

SWIRL: %1 = new $`(A, B, ...)`
       field_write %a to %1, 0
       field_write %b to %1, 1
       field_write ... to %1, n
```

Tuples are treated as objects. Tuple "indices" are used as the field identifiers.

**tuple_extract** to **field_read**

```
SIL:   %1 = tuple_extract %0 : $(T...), 123

SWIRL: %1 = field_read %0, 123, $`(T...)`
```

**tuple_element_addr** to **MANY**

```
SIL:   %1 = tuple_element_addr %0 : $*(T...), 123

SWIRL: %1 = new $`*U`
       %new = field_read [alias %1], 123, $`U`
       pointer_write %new to %1
// U is the type of the 123rd element of T
```

The result type can be statically determined by looking at the 123rd type of `$*(T...)`. This determined type is represented by `U`.

**destructure_tuple** to **MANY**

```
SIL:   (%elt1, ..., %eltn) = destructure_tuple %0 : $(Elt1Ty, ..., EltNTy)

SWIRL: %elt1 = field_read %0, 1, $`Elt1Ty`
       ...
       %eltn = field_read %0, N, $`EltNTy`
```

Indices start with 0, but "1" is used for consistency with SIL documentation.

**struct** to **MANY**

```
SIL:   %1 = struct $S (%a : $A, %b : $B, ...)

SWIRL: %1 = new $`S`
       field_write %a to %1, $`<field 0 from init spec>`
       field_write %b to %1, $`<field 1 from init spec>`
       ...
```

The SIL parser provides information about the order of struct field names for initialization ("init spec").

**struct_extract** to **field_read**

```
SIL:   %1 = struct_extract %0 : $S, #S.field

SWIRL: %1 = field_read %0, field, $`Any`
```

The result is not known since the SIL instruction does not provide the result type. Therefore, `Any` is used.

**struct_element_addr** to **MANY**

```
SIL:   %1 = struct_element_addr %0 : $*S, #S.field

SWIRL: %1 = new $`*Any`
       %new = field_read [alias %1] %0, field, $`Any`
       pointer_write %new to %1
```

`%1` type is not known from the SIL instruction. Therefore, `Any` is used.

**object** to **new**

```
SIL:   %1 = object $T (%a : $A, %b : $B, ...)

SWIRL: %1 = new $`T`
```

`object` is an instruction only used during static initialization. It only appears as the final instruction in a global variable initializer "function". We do not know the field names being populated so we only translate this instruction to a `new` instruction and ignore the operands. However, this should be okay because static values shouldn't be tainted in initialization. The static information being written to the object is very likely uninteresting.

**ref_element_addr** to **MANY**

```
SIL:   %1 = ref_element_addr %0 : $C, #C.field

SWIRL: %1 = new $`*Any`
       %new = field_read [alias %1] %0, field, $`Any`
       pointer_write %new to %1
```

`%1` type is not known from the SIL instruction. Therefore, `Any` is used.

**enum** to **MANY**

```
SIL:   %1 = enum $U, #U.DataCase!enumelt, %0 : $T

SWIRL: %1 = new $`U`
       $new = literal [string] "#U.DataCase!enumelt", $`Builtin.RawPointer`
       field_write %new to %1, type
       field_write %0 to %1, data
```

An enum value is treated as an object with two fields: `type` and `data`. The `type` field is populated with the case name (use the decl name directly for now). The `data` field is populated if the optional operand is given.

**unchecked_enum_data** to **field_read**

```
SIL:   %1 = unchecked_enum_data %0 : $U, #U.DataCase!enumelt

SWIRL: %1 = field_read %0, data, $`Any`
```

`%1` type is not known from the SIL instruction. Therefore, `Any` is used.

**init_enum_data_addr** to **MANY**

```
SIL:   %1 = init_enum_data_addr %0 : $*U, #U.DataCase!enumelt

SWIRL: %1 = new $`*Any`
       %new = field_read [alias %1] %0, data, $`Any`
       pointer_write %new to %1
```

`%1` type is not known from the SIL instruction. Therefore, `Any` is used.

**inject_enum_addr** to **MANY**

```
SIL:   inject_enum_addr %0 : $*U, #U.Case!enumelt

SWIRL: %new = literal [string] "#U.Case!enumelt", $`Builtin.RawPointer`
       field_write %new to %1, type
```

**unchecked_take_enum_data_addr** to **MANY**

```
SIL:   %1 = unchecked_take_enum_data_addr %0 : $*U, #U.DataCase!enumelt

SWIRL: %1 = new $`*Any`
       %new = field_read [alias %1] %0, data, $`Any`
       pointer_write %new to %1
```

`%1` type is not known from the SIL instruction. Therefore, `Any` is used.

**select_enum** to **switch_enum_assign**

```
SIL:   %n = select_enum %0 : $U,      \
              case #U.Case1!enumelt: %1,           \
              case #U.Case2!enumelt: %2, /* ... */ \
              default %3 : $T

SWIRL: %n = switch_enum_assign %0, \
              case "#U.Case1!enumelt" : %1, \
              case "#U.Case2!enumelt" : %2, \
              default %3, $`T`
```

**select_enum_addr** to **MANY**

```
SIL:   %n = select_enum_addr %0 : $*U,      \
              case #U.Case1!enumelt: %1,           \
              case #U.Case2!enumelt: %2, /* ... */ \
              default %3 : $T

SWIRL: %new = pointer_read %0
       %n = switch_enum_assign %new, \
              case "#U.Case1!enumelt" : %1, \
              case "#U.Case2!enumelt" : %2, \
              default %3, $T
```

**NOTE**: The following instructions that use `COPY` ignore the type mismatch between the 'from' and 'to' values. See the *Types* section for more information.

**init_existential_addr** to **COPY**

```
SIL:   %1 = init_existential_addr %0 : $*P, $T

SWIRL: COPY %0 to %1
```

**deinit_existential_addr** to **NOP**

**open_existential_addr** to **COPY**

```
SIL:   %1 = open_existential_addr immutable_access %0 : $*P to $*@opened P

SWIRL: COPY %0 to %1
```

**init_existential_ref** to **COPY**

```
SIL:   %1 = init_existential_ref %0 : $C' : $C, $P

SWIRL: COPY %0 to %1
```

**open_existential_ref** to **COPY**

```
SIL:   %1 = open_existential_ref %0 : $P to $@opened P

SWIRL: COPY %0 to %1
```

**init_existential_metatype** to **COPY**

```
SIL:   %1 = init_existential_metatype %0 : $@<rep> T.Type, $@<rep> P.Type

SWIRL: COPY %0 to %1
```

**open_existential_metatype** to **COPY**

```
SIL:   %1 = open_existential_metatype %0 : $@<rep> P.Type to $@<rep> (@opened P).Type

SWIRL: COPY %0 to %1
```

**alloc_existential_box** to **new**

```
SIL:   %1 = alloc_existential_box $P, $T

SWIRL: %1 = new $`*P`
```

**project_existential_box** to **COPY**

```
SIL:   %1 = project_existential_box $T in %0 : $P

SWIRL: COPY %0 to %1
```

**open_existential_box** to **COPY**

```
SIL:   %1 = open_existential_box %0 : $P to $*@opened P

SWIRL: COPY %0 to %1
```

**dealloc_existential_box** to **NOP**

**project_block_storage** to **COPY**

```
SIL:   %1 = project_block_storage %0 : $T

SWIRL: COPY %0 to %1
```

`COPY` for now, but SWAN 1.0 had this effectively as a deep copy.

**init_block_storage_header** to **new**

```
SIL:   %2 = init_block_storage_header %0 : $*@block_storage @callee_guaranteed () -> (), invoke %1 : $@convention(c) (@inout_aliasable @block_storage @callee_guaranteed () -> ()) -> (), type $@convention(block) () -> ()

SWIRL: %2 = new $`$@convention(block) () -> ()`
```

This instruction is not properly handled, yet. It is therefore translated to `new` for now.

**upcast** to **COPY**

```
SIL:   %1 = upcast %0 : $D to $B

SWIRL: COPY %0 to %1
```

**address_to_pointer** to **COPY**

```
SIL:   %1 = address_to_pointer %0 : $*T to $Builtin.RawPointer

SWIRL: COPY %0 to %1
```

**pointer_to_address** to **COPY**

```
SIL:   %1 = pointer_to_address %0 : $Builtin.RawPointer to [strict] $*T

SWIRL: COPY %0 to %1
```

**unchecked_ref_cast** to **COPY**

```
SIL:   %1 = unchecked_ref_cast %0 : $A to $B

SWIRL: COPY %0 to %1
```

**unchecked_addr_cast** to **COPY**

```
SIL:   %1 = unchecked_addr_cast %0 : $*A to $*B

SWIRL: COPY %0 to %1
```

**unchecked_trivial_bit_cast** to **COPY**

```
SIL:   %1 = unchecked_trivial_bit_cast %0 : $Builtin.NativeObject to $Builtin.Word

SWIRL: COPY %0 to %1
```

**ref_to_unowned** to **COPY**

```
SIL:   %1 = unowned_to_ref %0 : T

SWIRL: COPY %0 to %1
```

**ref_to_unmanaged** to **COPY**

```
SIL:   %1 = ref_to_unmanaged %0 : $T to $@sil_unmanaged T

SWIRL: COPY %0 to %1
```

**umanaged_to_ref** to **COPY**

```
SIL:   %1 = unmanaged_to_ref %0 : $@sil_unmanaged T to $T

SWIRL: COPY %0 to %1
```

**convert_function** to **COPY**

```
SIL:   %1 = convert_function %0 : $T -> U to $T' -> U'

SWIRL: COPY %0 to %1
```

**convert_escape_to_noescape** to **COPY**

```
SIL:   %1 = convert_escape_to_noescape %0 : $T -> U to $@noescape T' -> U'

SWIRL: COPY %0 to %1
```

**value_to_bridge_object** to **COPY**

```
SIL:   %1 = value_to_bridge_object %0 : $T

SWIRL: COPY %0 to %1
```

**thin_to_thick_function** to **COPY**

```
SIL:   %1 = thin_to_thick_function %0 : $@convention(thin) T -> U to $T -> U

SWIRL: COPY %0 to %1
```

**thick_to_objc_metatype** to **COPY**

```
SIL:   %1 = thick_to_objc_metatype %0 : $@thick T.Type to $@objc_metatype T.Type

SWIRL: COPY %0 to %1
```

**objc_to_thick_metatype** to **COPY**

```
SIL:   %1 = objc_to_thick_metatype %0 : $@objc_metatype T.Type to $@thick T.Type

SWIRL: COPY %0 to %1
```

**objc_metatype_to_object** to **COPY**

```
SIL:   %1 = objc_metatype_to_object %0 : $@objc_metatype Y.Type to $AnyObject

SWIRL: COPY %0 to %1
```

**objc_existential_metatype_to_object** to **COPY**

```
SIL:   %1 = objc_existential_metatype_to_object %0 : $@objc_metatype P.Type to $AnyObject

SWIRL: COPY %0 to %1
```

**unconditional_checked_cast** to **COPY**

```
SIL:   %1 = unconditional_checked_cast %0 : $A to $B

SWIRL: COPY %0 to %1
```

**unconditional_checked_cast_addr** to **NOP**

No result for instruction. Assume no new values are created.

**cond_fail** to **cond_fail**

```
SIL:   cond_fail %0 : $Builtin.Int1, "failure reason"

SWIRL: cond_fail %0
```

Ignore static failure message for debugger because it's uninteresting for dataflow.

**unreachable** to **unreachable**

```
SIL:   unreachable

SWIRL: unreachable
```

**return** to **return**

```
SIL:   return $0 : $T

SWIRL: return %0
```

**throw** to **throw**

```
SIL:   throw %0 : $T

SWIRL: throw %0
```

**yield** to **yield**

```
SIL:   yield %0 : $T, resume bb1, unwind bb2

SWIRL: yield (%0), resume bb1, unwind bb2
```

**unwind** to **unwind**

```
SIL:   unwind

SWIRL: unwind
```

**br** to **br**

```
SIL:   br label(%0 : $A, %1 : $B, ...)

SWIRL: br label(%0, %1, ...)
```

**cond_br** to **cond_br**

```
SIL:   cond_br %0 : $Builtin.Int1, true_label (%a : $A, %b : $B, ...), \
                                   false_label (%x : $X, %y : $Y, ...)

SWIRL: cond_br %0, true bb1(%a, %b, ...), false bb2(%x, %y, ...)
```

**switch_value** to **switch**

```
SIL:   switch_value %0 : $Builtin.Int<n>, case %1: label1, \
                                          case %2: label2, \
                                          ...,            \
                                          default labelN

SWIRL: switch %0, case %1 : label1, case %2 : label2, ..., default labelN
```

**switch_enum** to **switch_enum**

```
SIL:   switch_enum %0 : $U, case #U.Foo!enumelt: label1, \
                            case #U.Bar!enumelt: label2, \
                            ...,                 \
                            default labelN

SWIRL: switch_enum %0, case "#U.Case1!enumelt" : label1, \
                       case "#U.Case2!enumelt" : label2, \
                       ...
                       default labelN
```

**switch_enum_addr** to **MANY**

```
SIL:   switch_enum_addr %0 : $*U, case #U.Foo!enumelt: label1, \
                                  case #U.Bar!enumelt: label2, \
                                  ...,                 \
                                  default labelN

SWIRL: %new = pointer_read %0, $`U`
       switch_enum %new, case "#U.Case1!enumelt" : label1, \
                         case "#U.Case2!enumelt" : label2, \
                         ...
                         default labelN
```

**dynamic_method_br** to **MANY**

```
SIL:   dynamic_method_br %0 : $P, #X.method, bb1, bb2

SWIRL: %new = unary_op [arb] %0, $`Builtin.Int1`
       cond_br %new, true bb1, false bb2
```

For now, treat this instruction as an arbitrary conditional branch.

**checked_cast_br** to **MANY**

```
SIL:   checked_cast_br %0 : $A to $B, bb1, bb2

SWIRL: %new = unary_op [arb] %0, $Builtin.Int1
       cond_br %new, true bb1, false bb2
```

For now, treat this instruction as an arbitrary conditional branch.

**checked_cast_addr_br** to **MANY**

```
SIL:   checked_cast_value_br take_always Any in %1 : $*Any to T in %2 : $*T, bb1, bb2

SWIRL: %new = binary_op %1 [arb] %2, $`Builtin.Int1`
       cond_br %new, true bb1, false bb2
```

For now, treat this instruction as an arbitrary conditional branch.

**try_apply** to **try_apply**

```
SIL:   try_apply %0(%1, %2, ...) : $(A, B, ...) -> (R, @error E),normal bb1, error bb2

SWIRL: try_apply %0(%1, %2, ...), normal bb1, error bb2
```