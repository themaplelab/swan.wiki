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
| test33-stringClasses.swift | ❌ | ❌ | `ERROR: Returning nullptr from findAndRemoveCAstNode. Exiting...` |
| test34-stringFunctions.swift | ✅ | ❌ |  |
| test35-uncheckedEnumData.swift | ❌ | ❌ | `ERROR: Returning nullptr from findAndRemoveCAstNode. Exiting...` |