## WALA Integration

### WALAWalker
- swift/include/swift/WALASupport/WALAWalker.h
    * declarations of utility methods for parsing and performing semantic analysis on modules
- swift/lib/WALASupport/WalaWalker.cpp
    * WalaWalker implementation
    * WalaWalker::print_object(JNIEnv *java_env, jobject object)
    * WalaWalker::foo()
        * instances JNIEnv
        * calls print_object
    * WalaWalker::print(SILModule &SM)
        * exploratory test function for working with SILModule

### FrontendTool
- swift/include/swift/FrontendTool/FrontendTool.h
    * high-level API for interacting with basic frontend tool operation
- swift/lib/FrontendTool/FrontendTool.cpp
    * entrypoint for swift -frontend functionality; core compiler functionality along with additional tools for demonstration and testing purposes
    * WalaWalker integration lines 705-709

## SIL

### performSilGeneration()
- Called from FrontendTool.cpp to create SIL
- Calls SILModule::constructSIL -> implementation in lib/SILGen/SILGen.cpp:1391

### SILModule
- FunctionListType = llvm::ilist<SILFunction>
- method: getTypeLowering(SILType t) -> const Lowering::TypeLowering 
    * look up the TypeLowering for a SILType
- method: *getSwiftModule() -> ModuleDecl
- method: &getASTContext() -> ASTContext
- method: &getSourceManager() -> SourceManager
- method: getAssociatedContext() -> DeclContext
    * gets Swift DeclContext associated with the SIL module
- method: getFunctions() -> iterator_range<iterator>
    * returns {functions.begin(), functions.end()}
- method: getFunctionList() -> FunctionListType
    * begin() gets functions.begin()
    * end() gets functions.end()
- method: dump()
- method: dump(const char *fileName, bool Verbose = false, bool PrintASTDecls = false)
- method: print(raw_ostream &OS, bool Verbose = false, ModuleDecl *M = nullptr, bool ShouldSort = false, bool PrintASTDecls = true)

### SILBasicBlock
- InstListType = llvm::iplist<SILInstruction>
- method: *getParent() -> SILFunction
- method: &getModule() -> SILModule
- iterator = InstListType::iterator (const, reverse, const_reverse)
    * begin() -> iterator
    * end() -> iterator
    * rbegin() -> reverse_iterator
    * rend() -> reverse_iterator
    * empty() -> bool
- arg_iterator = std::vector<SILArgument *>::iterator
    * args_begin() -> arg_iterator
    * args_end() -> arg_iterator
    * getArguments() -> ArrayRef<SILArgument *>
    * getFunctionArguments() -> TransformArrayRef<std::function<SILFunctionArgument *(SILArgument *)>>
    * getNumArguments() -> unsigned
    * getArgument(unsigned i) -> SILArgument
- isEntry() -> bool
    * if BB is entry BB of its parent
- isNoReturn() -> bool
    * if BB ends in an unreachable or an apply of a no-return apply or builtin
- isTrampoline() -> bool
    * if instruction only contains a branch
- dump()
    * pretty-print the SILBasicBlock
- print(llvm::raw_ostream &OS)
    * pretty-print to designated stream
- printAsOperand(raw_ostream &OS, bool PrintType = true)

### SILFunction


## Other

### DeclContext
- semantic construct that a declaration belongs to, such as the enclosing AbstractClosureExpr or declaration
- method: getParentModule() -> ModuleDecl
    * returns the parent context that contains this context
- method: getASTContext() -> ASTContext
    * gets ASTContext by walking up to the enclosing module and returning its ASTContext
- method: walkContext(ASTWalker &walker) -> bool
- method: dumpContext()

### ASTNode
- method: getKind() -> ASTNodeKind
- method: getChildren() -> ArrayRef<MarkupASTNode *>
- method: classOf(const MarkupASTNode *N) -> bool