## Files of Interest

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


