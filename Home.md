# Swift-WALA Knowledge Base 

## Status

_Current Progress_:
- 2017-08-30: WALAWalker takes SILModule as input and iterates SILFunction -> SILBasicBlock -> SILInstruction and creates the InstrInfo data structure to pass to a method perInstruction() which is used to pass information to WALA
- InstrInfo currently includes:
    * unsigned num (instruction number in the block)
    * SILPrintContext::ID id (the "register" to which the instruction's result is assigned, e.g. %4, %9)
    * ValueKind instrKind (e.g. ApplyInst, BranchInst)
    * short srcType (source type tag: -1 for invalid, 0 for start and end info, 1 for start info only)
    * string Filename (absolute path)
    * unsigned startLine
    * unsigned startCol
    * unsigned endLine
    * unsigned endCol
    * ArrayRef<SILValue> ops (Operands, if the instruction has any; dereference to print/get the SILValue)
    * FuncInfo *funcInfo (contains StringRef name, StringRef demangled)

- 2017-08-20: [swift] WalaWalker takes in SILModule and prints:
    * Function Name (mangled)
    * [**08-23**]: And demangled
    * Basic Block ID
    * Instruction Source Information: file, line, and column
    * Instruction Memory Behavior
    * Instruction Operands (SIL)
    * [**08-23**]: Instruction ValueKind
    * Outputs everything to a file (path must be set in $SWIFT_WALA_OUTPUT); filename mirrors source file

_Immediate Goals_:
- ~~Walk through the SIL for a function~~
    - ~~Print out each operation~~
- ~~Think about how to access that information from Java~~
    - ~~ (Ideally, make some way for Java code to walk over the sequence of SIL and do most of the translation in Java)~~

_Intermediate Goals_:
- ~~Break down SILModule to be able to manipulate its pieces~~
- ~~Find location information (line number, column number, character offsets, local vars) for instructions~~
- ~~Pass information sensibly to WALA through jni~~

_Long-Term Goals_:
- Be able to pass a basic program (e.g. adding two literal ints) to WALA for analysis
- Non-localized String Example Testcase

## Documentation
- [[Jeff's Getting Started Guide: Eclipse, WALA, and swift-wala|Getting Started]]

- [[Jeff's Install Notes: Swift for WALA Integration|Install Notes]]

- [[Jeff's Misc Notes|Misc Notes]]

- [Apple's Swift Compilation Documentation (Github)](https://github.com/apple/swift/blob/master/README.md)

- [Apple Documentation on SIL (Github)](https://github.com/apple/swift/blob/master/docs/SIL.rst)

## References

- [[Jeff's Notes on Classes and Methods of Interest|Classes and Methods of Interest]]

- [Swift Intermediate Language - Joe Groff and Chris Lattner (YouTube)](https://www.youtube.com/watch?v=Ntj8ab-5cvE)
    - Nov 2015 at LLVM Developer's Meeting

- [Introduction to Swift Intermediate Language - Alex Blewitt (YouTube)](https://www.youtube.com/watch?v=NH-qIKOoKgA)
    - May 13, 2016 at Swift London

- [The secret life of types in Swift - Slava Pestov (Medium)](https://medium.com/@slavapestov/the-secret-life-of-types-in-swift-ff83c3c000a5)

- [How to talk to your kids about SIL type use - Slava Pestov (Medium)](https://medium.com/@slavapestov/how-to-talk-to-your-kids-about-sil-type-use-6b45f7595f43)

## Meeting Notes
- [[Meeting Notes: 2017-08-30 (Karim Ali, Jeff Cho, Julian Dolby)|Meeting 2017-08-30]]

- [[Meeting Notes: 2017-08-09 (Karim Ali, Jeff Cho, Julian Dolby)|Meeting-2017-08-09]]

- [[Meeting Notes: 2017-07-31 (Karim Ali, Jeff Cho, Devin Coughlin, Julian Dolby)|Meeting-2017-07-31]]