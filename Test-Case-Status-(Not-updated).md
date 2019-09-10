# `testFiles/`
## `standardSuite/`
| File | No Exception | IR Verified | Notes |
| ---- | ------------ | ----------- | ----- |
| test1-numLiterals.swift |  ✅ | ❌ | |
| test2-floatLiterals.swift |  ✅ | ❌ | |
| test3-numLiterals.swift | ✅ | ❌ | | 
| test4-stringLiterals.swift | ✅ | ❌ | |
| test5-booleanLiteral.swift | ✅ | ❌ | |
| test6-booleanLiteral.swift | ✅ | ❌ | |
| test7-floatLiterals.swift |  |  | Test case is not compilable: `error: expected member name following '.'` |
| test8-stringLiterals.swift | ✅ | ❌ |  |
| test9-stringLiterals.swift |  |  | Test case is not compilable: `error: '=' must have consistent whitespace on both sides` |
| test10-stringLiterals.swift | ✅ | ❌ |  |
| test11-additionOperator.swift | ✅ | ❌ |  |
| test12-floatingLiterals.swift | ✅ | ❌ |  |
| test13-floatingLiterals.swift | ✅ | ❌ |  |
| test14-floatingLiterals.swift | ✅ | ❌ |  |
| test15-floatingLiterals.swift | ✅ | ❌ |  |
| test16-floatingLiterals.swift | ✅ | ❌ |  |
| test17-floatingLiterals.swift | ✅ | ❌ |  |
| test18-comments.swift | ✅ | ❌ |  |
| test19-longcomments.swift | ✅ | ❌ |  |
| test20-varsWithLiterals.swift | ✅ | ❌ |  |
| test21-varFloatLiterals.swift | ✅ | ❌ |  |
| test22-varStringLiteral.swift | ✅ | ❌ |  |
| test23-varStringLiteral.swift | ✅ | ❌ |  |
| test24-constStringLiteral.swift | ✅ | ❌ |  |
| test25-constStringLiteral.swift | ✅ | ❌ |  |
| test26-constStringLiteral.swift | ✅ | ❌ |  |
| test27-constStringLiteral.swift | ✅ | ❌ |  |
| test28-constStringLiteral.swift | ✅ | ❌ |  |
| test29-constStringLiteral.swift |  |  | Test case is not compilable: `error: expected ',' separator` and ` error: '/' is not a prefix unary operator` |
| test30-stringLiteralIntropolation.swift | ✅ | ❌ |  |
| test31-stringClasses.swift | ❌ | ❌ | fatal JVM error @ `swan::WALAInstance::getCAstEntityInfo()` but this location may not be correct, there are few `ERROR: Apply site's Callee is empty!` so that may have something to do with it |
| test32-stringClasses.swift | ❌ | ❌ | fatal JVM error @ `swan::WALAInstance::getCAstEntityInfo()` but this location may not be correct, there are few `ERROR: Apply site's Callee is empty!` so that may have something to do with it |
| test33-stringClasses.swift | ✅ | ❌ | |
| test34-stringFunctions.swift | ✅ | ❌ |  |
| test35-uncheckedEnumData.swift | ❌ | ❌ | `ERROR: Returning nullptr from findAndRemoveCAstNode. Exiting...` This error occurs because `switch_enum` isn't correctly translated and doesn't handle basic block arguments. |

## `standardSuite/lucidDreamsTests/model/`
| File | No Exception | IR Verified | Notes |
| ---- | ------------ | ----------- | ----- |
| test1-struct.swift | ❌ | ❌ | `ERROR: Returning nullptr from findAndRemoveCAstNode. Exiting...` |
| test2-operatorOverloading.swift | ❌ | ❌ | `ERROR: Returning nullptr from findAndRemoveCAstNode. Exiting...` |
| test3-inheritingEquitable.swift | ❌ | ❌ | `ERROR: Returning nullptr from findAndRemoveCAstNode. Exiting...` |
| test4-enum.swift | ❌ | ❌ | `Assertion failed: (srcStart.isValid()), function visitSILFunction, file /Users/tiganov/Documents/CS/swift-source/swan/ca.maple.swan.translator/lib/SILWalaInstructionVisitor.cpp, line 89.` |
| test5-switchMultiValue.swift
| test6-unreachableElse.swift
| test7-localEnum.swift
| test8-enumStruct.swift
| test9-switchCalculation.swift
| test10-switchCalculation.swift
| test11-switchSpecialBinding.swift
| test12-extension.swift
| test13-fileprivate.swift
| test14-toString.swift
| test15-nestedStruct.swift
| test16-multipleInheritance.swift
| test17-extendProtocol.swift
| test18-extendProtocol.swift
| test19-guard.swift
| test20-guard.swift
| test21-didSet.swift
| test22-required.swift
| test23-finalClass.swift
| test24-failableInitializer.swift
| test25-nilCoalescing.swift
| test26-static.swift
| test27-fatalError.swift
| test28-privateVar.swift
| test29-numericOperations.swift
| test30-multicaseSwitch.swift
| test31-mutatingFunction.swift
| test32-typealias.swift
| test33-associatedtype.swift
| test34-array.swift
| test35-import.swift
| test36-unwrapping.swift
| test37-super.swift
| test38-inout.swift
| test39-generic.swift
| test40-where.swift
| test41-and.swift
| test42-or.swift
| test43-andOr.swift
| test44-andOr.swift
| test45-substring.swift
| test46-uppercase.swift
| test47-uppercaseSubstring.swift
| test48-set.swift
| test49-switch.swift
| test50-switchEnum.swift
| test51-switchEnum.swift
| test52-setInsert.swift
| test53-localEnum.swift