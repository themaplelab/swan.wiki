<!--## Tuesday Oct 10, 2017
### What was done?<enter>
### Where I am stuck?
### What was learned?
### What is planned for next week?
-->



<h1 align="center">
Yaser Alkayale
</h1>
## Tuesday Oct 10, 2017
### What was done?<enter>
### Where I am stuck?
### What was learned?
### What is planned for next week?




<enter>
## 2017.09.24

### What was done?<enter>
Added support for IntegerLiterals. Found this resource that is written by Apple which includes explanations for the Swift instructions that we are trying to translate into WALA nodes. https://github.com/apple/swift/blob/master/docs/SIL.rst
Read more about Swift syntax and semantics.<enter>

### Where I am stuck?
Trying to understand the codebase in detail has definitely been a challenge. The lack of documentation has made it more difficult to understand different architectural decisions of the project. This will get a lot better as I get more used to the constructs and the code-base.<enter>

### What was learned?
I learned how LLVM has different stages for compiling SIL which broke down source code into different abstractions. Each of these abstractions had their own pros and cons and are each useful in their own respective ways. While the implementation this week relies on the SIL representation without any optimization, it might be better to get one of the other representations of the code.<enter>

I also learned more about jobjects and how java is connecting to the C++ code-base which is making it possible for them to communication.<enter>

Another thing is that Swift does not have many primitive operations in its SIL representation that we are working on. Most of the instructions are very low level memoryAddress operations, and function calls.<enter>

### What is planned for next week?
More collaboration with Jeff so that we can possibly change the implementation to get more meaningful data structures from LLVM. Another thing is that I will keep in mind to make as good documentation as possible as we go. If I understand any part well, I will make sure to document it so that others who pick up the project will have the ability to get started on it more efficiently.

<enter>

