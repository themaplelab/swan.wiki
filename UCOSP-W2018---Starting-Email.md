Hey everyone! 

Welcome to Winter semester!  We’ve got some stuff for you to work on, tinker with, and research from now until the Code Sprint so that we all have a common base from which to start.

So as you know, the project entails working with the Swift compiler (C++) and enabling static analysis by instantiating a JVM (through JNI) and passing calls to WALA (Java) where we build our WALA CAst (WALA Common Abstract Syntax Tree).  This requires some knowledge of how the Swift compiler works, how Swift’s internal representation works (Swift Intermediate Language - SIL), Swift types and features, and WALA usage.  To this end, I’ve gathered some references and resources for you to familiarize yourself with in order to get an idea of the Swift and LLVM side of the house (read the whole email through before you start diving into these!):

- Swift Intermediate Language: Joe Groff and Chris Lattner (YouTube) - https://www.youtube.com/watch?v=Ntj8ab-5cvE
- Introduction to Swift Intermediate Language: Alex Blewitt (YouTube) - https://www.youtube.com/watch?v=NH-qIKOoKgA
- The Secret Life of Types in Swift: Slava Pestov (Medium) - https://medium.com/@slavapestov/the-secret-life-of-types-in-swift-ff83c3c000a5
- How to Talk to Your Kids about SIL Type Use: Slava Pestov (Medium) - https://medium.com/@slavapestov/how-to-talk-to-your-kids-about-sil-type-use-6b45f7595f43

Please be aware that while these videos and posts will give you a good idea of the underlying systems powering Swift, SIL, and LLVM, some of the specific information is now deprecated as Swift language and compiler are under continuous development.  You can see Apple’s SIL documentation at https://github.com/apple/swift/blob/master/docs/SIL.rst - a page that’s handy to have bookmarked.

You should all now be added to themaplelab on Github, and you should have access to our swift repo as well as our swift-wala repo (ignore wala-swift for now; it’s older stuff that isn’t currently relevant).  The Wiki that we’re using for project tracking and information is on swift-wala, and we’ll be setting up a Project board there for tasks and tracking as well.  What we want to get you guys started doing before Code Sprint is building WALA, Swift, and Swift-WALA.  It sounds trivial, but it can take a while, and you can end up with some frustrating errors in the process!  I recommend working on getting set up with WALA and Swift (in that order), checking out some of those links above while downloading and compiling, and jumping on the Slack to ask any questions if you run into issues.

The WALA and Swift-WALA build help are at: https://github.com/themaplelab/swift-wala/wiki/Getting-Started 

Once that’s complete, the Swift Compiler for WALA Integration build help is at: https://github.com/themaplelab/swift-wala/wiki/Install-Notes (our current branch of swift is wala-merge, not wala or wala-next; this will be merged back to wala once validation is complete, we’re still in-progress for getting up to date with Apple’s latest changes since the last UCOSP semester).  Please note after you pull the wala-merge branch that if you are building on macOS, you may need to comment out InstrKindInfoGetter::get() in order for it to compile successfully.  We’re working on that at the moment, as you may have seen from the chatter on #general.

Once you’re built, or as you build, depending on how long the process takes you, you may want to look at some files of interest to get some bearings on the project thus far.  In particular:
```
- swift/lib/WALASupport/
  * WALAWalker.cpp: the overarching structure that links in to the Swift compiler
  * InstrKindInfoGetter.cpp: where we’re doing the bulk of handling of SILInstructions to CAst
  * BasicBlockLabeller and SymbolTable are helpers for WALAWalker/InstrKindInfoGetter

- swift/include/swift/
  * SIL/SILBasicBlock.h
  * SIL/SILFunction.h
  * SIL/SILInstruction.h
  * SIL/SILValue.h
  * SIL/SILLocation.h
```
Please let us know as you run into issues or have questions so we can help you out right away!  While it’s valuable to problem-solve things and figure out how all the pieces come together, I think it’s more important to get to the start state of having everything built so that you can problem-solve what’s really important for this semester, the continuation of the project and adding support for more types and analyses, so we don’t want you to get stuck on the build process.

I think that’s more than enough to get you started for now - please keep in touch over Slack (or email as needed) and keep us up to date on your progress!  I know I’ve front-loaded you with a firehose of stuff, so just take it one step at a time and you shouldn’t have any issues getting built and tested.  Good luck, and again don’t hesitate to say something on Slack if you run into any issues!  I’ll be following up in a little bit once your workspaces are set up on our server to get you access and send instructions on how to connect.

Jeff