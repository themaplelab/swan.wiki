### Cadence Report Date: Oct 2, 2017

##### Past Week: 
I apologize for my low productivity last week. I had a GRE test on Oct 1 (Sunday), so I spent most of my time preparing for this. Essentially, what I have done are:
1. I wrote some new tests for the string literals. The results are good. The existing code passes these tests perfectly.
2. I made some attempts in supporting string operations. When I compile the following swift code:
```
var str = "a" + "b"
```
three ApplyInst are generated. Two string constructors, and one "+" function. When I compile the following code:
```
func appendA(str : String) -> String {
	return str + "A"
}

var str = "a" + "b"
var appendedStr = appendA(str: str)
```
I get the additional ApplyInst generated for my user-defined function, which takes a string as input as well. I can trace the ApplyInst in "case ValueKind::ApplyInst" in the gaint switch statement. However, I have trouble obatining useful information from that instruction object. (Please see my second and thrid point in "Difficulities")

##### Difficulties: - What you were stuck on, struggled with, or have questions about
1. In the swift compiler, a string literal can have encoding "UTF16". From my understanding, a plain text source file can have either UTF8 or UTF16 for its entire content. However, the swift compiler seems to have trouble with UTF16 encoded source files (even the released official version). Meanwhile, it treats East Asian characters in an UTF8 encoded file as UTF16 characters.
2. In swift, all string operations are translated into function calls. However, in WALA, some of them are treated as built-in statements. Where can I find a list of all built-in statements in WALA? 
3. How can I know whether the callee is a built-in WALA statement from an ApplyInst object? An object for string concatination looks like this, where %10 and %16 are string constructors, and %0 and %1 are string objects:
```
<< ApplyInst >>
	[ARG] #0:   %11 = apply %10(%6, %7, %8, %9) : $@convention(method) (Builtin.RawPointer, Builtin.Word, Builtin.Int1, @thin String.Type) -> @owned String // user: %18
	[ARG] #1:   %17 = apply %16(%12, %13, %14, %15) : $@convention(method) (Builtin.RawPointer, Builtin.Word, Builtin.Int1, @thin String.Type) -> @owned String // user: %18
	[ARG] #2:   %5 = metatype $@thin String.Type                // user: %18
```

##### Learned: - What you learned
1. In "case ValueKind::ApplyInst", I believe we only need to worry about built-in WALA statements now. Everything else should be translated into WALA as regular function calls. This can be done without understanding the types of the arguments, return value, and functionality.

##### Next Week: - What you plan to do this upcoming week
1. I will try to look into WALA and find exactly what are the built-in statements.
2. Once I find the list for the built-in statements, I will continue working on those related to strings.