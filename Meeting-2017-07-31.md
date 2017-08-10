_Via Skype, 2017-07-31 1400T_

### On the Call:
- Karim Ali (UAlberta)
- Jeff Cho (UAlberta)
- Devin Coughlin (Apple)
- Julian Dolby (IBM)

### Notes:

Using some combination of AST and SIL
- Where is a good place to look?
- FrontendTool - do we want WALA to be a frontend observer?

The hook is currently at performSema() in performCompile() [the function that does everything]
- Devin: We can just move it, shouldn't be an issue
- Julian: If we move it too far, we might need to change the linking stuff?
- performedSILGeneration() - reasonable place to hook into [~line 709]

Should we hook in at SILGen or canonical SIL?
- Devin: It does make a difference
- SILGen gets you the generated SIL, but before any of the SIL diagnostics have run
- Also gets it before some optimizations have been done - guaranteed inlining, for example is the important one
- If no interprocedural analysis, some benefit to doing it after guaranteed inlining
- Julian: for WALA to be useful, focus will be on analyses that are interprocedural.  Devin agrees.
- User-facing diagnostics: the earlier they are in the pipeline, the easier they are to understand, the less likely they are to be confusing when e.g. dead code elimination removes something
- Less predictable diagnostics, less predictable analysis
- Julian: probably cleaner to think about that being done under WALA's control - dead code elimination, constant folding, etc.

- Julian: around observer->perform SIL generation?  Seems like a good place to put it

Take a look at: swift/lib/SILOptimizer/PassManager/PassPipeline.cpp
- Devin: mandatory pipeline, all the stuff that happens as part of converting raw SIL to canonical SIL -> place to look at to see what we're missing if we're working over raw SIL (how they're different)
- We do track where something was inlined from, but not edges (source location: where it came from, but not the steps by which it came to be)
- Julian: we should probably look at raw SIL then (around FrontendTool:709 as prev. indicated)
- Devin: initialization vs. declaration are different in the language, e.g. important for destructors/allocation
- Devin: this early in the pipeline, there will be some invalid programs that won't have been rejected yet
- Julian: That's fine, that's not WALA's business

- Julian: we have this SM object - (Devin: SILModule?) - do we need...
- Devin: this SM is a collection of functions, each instruction should have a SIL location and those instructions should then have links back to the AST, an expression or statement or declaration
- Julian: use the AST to understand (...) but when it comes to the actual stuff the code is doing, rely on SIL because a lot of the work is already done for us
- Devin: you're going to have to deal with two levels of types, SIL (lowered) and AST notion of types
- Julian: should we consider working with the lowered types?
- Devin: that's likely to cause you pain, but might not get consistent results out if you're always going up to the AST level.  Where this matters a lot -> things like tuples.  Could try AST until it breaks, then go down to SIL level.
- Julian: AST, we'd see it as a tuple, at SIL we'd see it more representation oriented.  So it'd be nice to avoid thinking about representation if we can.
- Closure conversion - use SIL?
- Use AST until it fails, then look at SIL

Example of finding non-localized strings
- Devin: Write a super-simple interprocedural example of how you can get this wrong
- Then something that shows how to do it correctly, then remove one of the correct examples - then can we find it would be the test

AST: not a lot of documentation; read all the headers, -dumpAST flag to dump what Swift thinks the AST is for a particular code

### TO DO:
- Move the hook
- Pass the SM object into it
- Start looking around
- Maybe for us to poke around and see what we can do and schedule another call
- Email is probably the best (for asking questions etc to Devin)
- Figure out the poking-around stuff, ask Julian when it comes to how to make it talk nice with WALA