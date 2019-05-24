We mostly follow [LLVM's coding standards](http://www.llvm.org/docs/CodingStandards.html), but with some small changes:
- 120 column max, but 80 is still preferred if you can.
- Header is slightly different (no need to specify file type for Emacs).
- No need for full Doxygen comments to specify input, return values, etc. Simple class/method explanation is fine.
- Camel case should be followed, but currently many variables start with a lowercase letter. This isn't too big of a deal.

The [Swift](https://github.com/apple/swift) repo also follows LLVM's coding standards except for their variable name case, so that repo is a good reference.