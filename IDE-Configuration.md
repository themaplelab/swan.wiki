## IntelliJ Keyword Highlighting

You can configure IntelliJ to recognize SIL and SWIRL files and highlight keywords within them. 

Go to *Preferences* -> *Editor* -> *File Types* and press `+` under *Recognized File Types*.

### SWIRL

| | |
| -------------| ----- |
| Name | SWIRL |
| Line comment | `//` |
| Block comment start | `/*` |
| Block comment end | `*/` |
| Support paired braces | yes |
| Support paired parens | yes |
| Support paired brackets | yes |
| Support string escapes | yes |
| Keywords 1 | apply<br>assign<br>binary_op<br>builtin_ref<br>cond_fail<br>dynamic_ref<br>field_read<br>field_write<br>function_ref<br>literal<br>new<br>pointer_read<br>pointer_write<br>singleton_read<br>singleton_write<br>switch_enum_assign<br>switch_value_assign<br>unary_op |
| Keywords 2 | br<br>br_if<br>cond_br<br>return<br>switch<br>switch_enum<br>throw<br>try_apply<br>unreachable<br>unwind<br>yield |
| Keywords 3 | func |
| Keywords 4 | [coroutine]<br>[linked]<br>[model]<br>[model_override]<br>[stub]<br>[entry] |

Next, press `+` under *File Name Patterns* and add `*.swirl`.

### SIL

Repeat the same process for SIL, but with these values and for `*.sil` file name pattern.

| | |
| -------------| ----- |
| Name | SIL |
| Line comment | `//` |
| Block comment start | None |
| Block comment end | None |
| Support paired braces | yes |
| Support paired parens | yes |
| Support paired brackets | yes |
| Support string escapes | yes |
| Keywords 1 | alloc_stack<br>alloc_ref<br>alloc_ref_dynamic<br>alloc_box<br>alloc_value_buffer<br>alloc_global<br>dealloc_stack<br>dealloc_box<br>project_box<br>dealloc_ref<br>dealloc_partial_ref<br>dealloc_value_buffer<br>project_value_buffer<br>debug_value<br>debug_value_addr<br>load<br>store<br>load_borrow<br>store_borrow<br>begin_borrow<br>end_borrow<br>end_lifetime<br>copy_addr<br>destroy_addr<br>index_addr<br>tail_addr<br>index_raw_pointer<br>bind_memory<br>begin_access<br>end_access<br>begin_unpaired_access<br>end_unpaired_access<br>strong_retain<br>strong_release<br>set_deallocating<br>copy_unowned_value<br>strong_copy_unowned_value<br>strong_retain_unowned<br>unowned_retain<br>unowned_release<br>load_weak<br>store_weak<br>load_unowned<br>store_unowned<br>fix_lifetime<br>mark_dependence<br>is_unique<br>is_escaping_closure<br>copy_block<br>copy_block_without_escaping<br>function_ref<br>dynamic_function_ref<br>prev_dynamic_function_ref<br>global_addr<br>global_value<br>integer_literal<br>float_literal<br>string_literal<br>class_method<br>objc_method<br>super_method<br>objc_super_method<br>witness_method<br>apply<br>begin_apply<br>abort_apply<br>end_apply<br>partial_apply<br>builtin<br>metatype<br>value_metatype<br>existential_metatype<br>objc_protocol<br>retain_value<br>retain_value_addr<br>unmanaged_retain_value<br>copy_value<br>strong_copy_unmanaged_value<br>release_value<br>release_value_addr<br>unmanaged_release_value<br>destroy_value<br>autorelease_value<br>unmanaged_autorelease_value<br>tuple<br>tuple_extract<br>tuple_element_addr<br>destructure_tuple<br>struct<br>struct_extract<br>struct_element_addr<br>destructure_struct<br>object<br>ref_element_addr<br>ref_tail_addr<br>enum<br>unchecked_enum_data<br>init_enum_data_addr<br>inject_enum_addr<br>unchecked_take_enum_data_addr<br>select_enum<br>select_enum_addr<br>init_existential_addr<br>init_existential_value<br>deinit_existential_addr<br>deinit_existential_value<br>open_existential_addr<br>open_existential_value<br>init_existential_ref<br>open_existential_ref<br>init_existential_metatype<br>open_existential_metatype<br>alloc_existential_box<br>project_existential_box<br>open_existential_box<br>open_existential_box_value<br>dealloc_existential_box<br>project_block_storage<br>init_block_storage_header<br>upcast<br>address_to_pointer<br>pointer_to_address<br>unchecked_ref_cast<br>unchecked_ref_cast_addr<br>unchecked_addr_cast<br>unchecked_trivial_bit_cast<br>unchecked_bitwise_cast<br>unchecked_ownership_conversion<br>ref_to_raw_pointer<br>raw_pointer_to_ref<br>ref_to_unowned<br>unowned_to_ref<br>ref_to_unmanaged<br>unmanaged_to_ref<br>convert_function<br>convert_escape_to_noescape<br>thin_function_to_pointer<br>pointer_to_thin_function<br>classify_bridge_object<br>value_to_bridge_object<br>ref_to_bridge_object<br>bridge_object_to_ref<br>bridge_object_to_word<br>thin_to_thick_function<br>thick_to_objc_metatype<br>objc_to_thick_metatype<br>objc_metatype_to_object<br>objc_existential_metatype_to_object<br>unconditional_checked_cast<br>unconditional_checked_cast_addr<br>unconditional_checked_cast_value<br>keypath<br>cond_fail |
| Keywords 2 | unreachable<br>return<br>throw<br>yield<br>unwind<br>br<br>cond_br<br>switch_value<br>select_value<br>switch_enum<br>switch_enum_addr<br>dynamic_method_br<br>checked_cast_br<br>checked_cast_value_br<br>checked_cast_addr_br<br>try_apply |
| Keywords 3 | import<br>sil<br>sil_default_witness_table<br>sil_global<br>sil_scope<br>sil_vtable<br>sil_witness_table |



