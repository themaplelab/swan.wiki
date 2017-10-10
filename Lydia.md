## Cadence Report Date: 2017.10.02

##### Past Week: 
Firstly, since I can't build swift and WALA on my own machine and there is some problems with my private key for server, testing my code is impossible for me. Based on this situation, I didn't do much coding in the past week. Instead, I watched some videos about SIL and WALA offered in the reference link.
Secondly, Chen and I spent a lot of time on transforming binary addition of swift from method call into expression in WALA, but we didn't make a big progress on it. Currently, we only get aware of the sequence of method calls when we use binary addition in swift and the difference between calling a self-defined function and calling binary addition directly.

##### Difficulties: 
In the beginning, I have a misunderstanding about the requirement of the transformation on binary addition. It cost me some time on detecting the structure of "SILFunction" and the definition of "ValueType". I made some attempts on printing the type of arguments but I failed. After discussion with Chen, we found the critical problem is to understand the expression structure of WALA and to transform method call in swift to expression in WALA. Consequently, I think what I need to do next week is understanding the expression in WALA and implementing the transformation.

##### Learned: 
During the test, I found that three functions will be called while calling binary addition of two strings. 
For example "a"+"b":
[1] Assign "a" to a temporary variable;
[2] Assign "b" to a temporary variable;
[3] Concatenate "a" and "b", and assign the value to a variable;
I have learned a compiler course in school but this process is different from what I learned in the class. In my opinion, the third step is to store concatenating result into a temporary variable and there should be the forth step assigning the value of temporary variable to the variable we declared. However, the program only prints the above three steps and this makes me very curious.

##### Next Week: 
As I have mentioned above, I can't do any attempts on my own because I can't get access to the server. I believe it will be more convenient after the problem with the public key of server is fixed. Therefore, I plan to learn expression in WALA and implement the transformation between swift's method call and WALA's expression.

## Cadence Report Date: 2017.10.10
####Past week:
Since I got a Mac, I tried to install swift and WALA on my own machine. Although there were several difficulties, fortunately I built them successfully with the help of Julian and Jeff. According to my well configured environment, it is much easier for me to modify code and run test. Based on what I have done last week, I tried more tests on operations of string such as string equality and self-defined string concatenation. These tests told me that operations of string in swift are all function calls and they have quite complex structure, so it might not be very east to translate string operation in swift into expression node in WALA AST. As I have known from our meetings, I was aware that, for example, we should create an OP_ADD node and two constant nodes for string concatenation for WALA. Consequently, I attempted to detect the add operation in swift text and call makeNode function based on that. But it doesn't success until now.
#### Difficulties:
The problem is that I can't find a method to detect there is a string operation in swift code. In the file WALAWalker, we have a switch branch whose name is "ApplyInst", all expressions and function calls are dealt with this branch, so a effective way to distinct string operation from other instructions is needed in translating them into WALA node. However, there is no direct way to print out the name of the callee or what the function does. Too many wraps are there that I have no idea about what some data structures, such as SILValue, SILFunction and SILType really are. so it is difficult to confirm whether this instruction is string operation or not. 
#### Learned:
when I ran test on string equality, I found that we can see some interesting results. What I run is the following code:
```
let spain = "España"
let tilde = "\u{303}"
let country = "Espan" + "\(tilde)" + "a"
if country == spain {
  print("Matched!")       // "Matched!\n"
}
```
Since I print all standard output I can get, I found that the name of function can be printed out, some function names are listed as following:
```
[OPER]:   // function_ref String.init(_builtinStringLiteral:utf8CodeUnitCount:isASCII:)
  %30 = function_ref @_T0S2SBp21_builtinStringLiteral_Bw17utf8CodeUnitCountBi1_7isASCIItcfC : $@convention(method) (Builtin.RawPointer, Builtin.Word, Builtin.Int1, @thin String.Type) -> @owned String // user: %31
[OPER]:   // function_ref _allocateUninitializedArray<A>(_:)
  %35 = function_ref @_T0s27_allocateUninitializedArraySayxG_BptBwlF : $@convention(thin) <τ_0_0> (Builtin.Word) -> (@owned Array<τ_0_0>, Builtin.RawPointer) // user: %36
[OPER]:   // function_ref static String.+ infix(_:_:)
  %24 = function_ref @_T0SS1poiS2S_SStFZ : $@convention(method) (@owned String, @owned String, @thin String.Type) -> @owned String // user: %83
 [OPER]:   // function_ref static String.== infix(_:_:)
  %93 = function_ref @_T0SS2eeoiSbSS_SStFZ : $@convention(method) (@owned String, @owned String, @thin String.Type) -> Bool // user: %97
```
As we can see from the function reference, String.init is the function used to assign value to a string variable, String.+ represents string concatenation, and String.== represents string comparison. Consequently, what I need to do is find the member function which can give me the reference name of function. With those names, I can deal with different string operations.
#### Next week: 
I will continue my work on translating function call in swift to expression node in WALA and find an effective way to detect the details of instruction.