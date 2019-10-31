### testTaint.swift

**Swift:**
```
class Data {
    var f = "";
}

func source() -> String {
    return "I'm bad";
}

func sink(sunk: String) {
    print(sunk);
}

var p = Data();
var p2 = p;
sink(sunk: p2.f);
p.f = source();
sink(sunk: p2.f);
```
**SILIR:**
```
func `testTaint.sink(sunk: Swift.String) -> ()`(v0 : $String) {
	bb0(v0 : $String) :
		v1 := #1
		v2 := builtin Swift._allocateUninitializedArray<A>(Builtin.Word) -> (Swift.Array<A>, Builtin.RawPointer)
		v3 := new $(Array<Any>, Builtin.RawPointer)
		v4 := v3.0
		v5 := v3.1
		v4 := v5
		v5.value := v0
		v6 := builtin default argument 1 of Swift.print(_: Any..., separator: Swift.String, terminator: Swift.String) -> ()
		v7 := builtin default argument 2 of Swift.print(_: Any..., separator: Swift.String, terminator: Swift.String) -> ()
		v8 := builtin Swift.print(_: Any..., separator: Swift.String, terminator: Swift.String) -> ()
		print v4
		v9 := new $()
		return v9
}

func `testTaint.source() -> Swift.String`() {
	bb0:
		v0 := #I'm bad
		v1 := #7
		v2 := #-1
		v3 := #$@thin String.Type
		v4 := builtin Swift.String.init(_builtinStringLiteral: Builtin.RawPointer, utf8CodeUnitCount: Builtin.Word, isASCII: Builtin.Int1) -> Swift.String
		return v0
}

func `testTaint.Data.deinit`(v0 : $Data) {
	bb0(v0 : $Data) :
		return v0
}

func `testTaint.Data.__allocating_init() -> testTaint.Data`(v0 : $@thick Data.Type) {
	bb0(v0 : $@thick Data.Type) :
		v1 := new $Data
		v2 := func_ref testTaint.Data.init() -> testTaint.Data
		v3 := v2(v1)
		return v3
}

func `testTaint.Data.__deallocating_deinit`(v0 : $Data) {
	bb0(v0 : $Data) :
		v1 := func_ref testTaint.Data.deinit
		v2 := v1(v0)
		v3 := new $()
		return v3
}

func `testTaint.Data.f.getter : Swift.String`(v0 : $Data) {
	bb0(v0 : $Data) :
		v1 := v0.f
		return v1
}

func `testTaint.Data.f.setter : Swift.String`(v0 : $String, v1 : $Data) {
	bb0(v0 : $String, v1 : $Data) :
		v1.f := v0
		v2 := new $()
		return v2
}

func `main`(v0 : $Int32, v1 : $UnsafeMutablePointer<Optional<UnsafeMutablePointer<Int8>>>) {
	bb0(v0 : $Int32, v1 : $UnsafeMutablePointer<Optional<UnsafeMutablePointer<Int8>>>) :
		global testTaint.p : testTaint.Data
		v2 := testTaint.p : testTaint.Data
		v3 := #$@thick Data.Type
		v4 := func_ref testTaint.Data.__allocating_init() -> testTaint.Data
		v5 := v4(v3)
		v2.value := v5
		global testTaint.p2 : testTaint.Data
		v6 := testTaint.p2 : testTaint.Data
		v6 := v2
		v7 := v6.value
		v8 := func_ref testTaint.Data.f.getter : Swift.String
		v9 := v8(v7)
		v10 := func_ref testTaint.sink(sunk: Swift.String) -> ()
		v11 := v10(v9)
		v12 := v2.value
		v13 := func_ref testTaint.source() -> Swift.String
		v14 := v13()
		v15 := func_ref testTaint.Data.f.setter : Swift.String
		v16 := v15(v14, v12)
		v17 := v6.value
		v18 := func_ref testTaint.Data.f.getter : Swift.String
		v19 := v18(v17)
		v20 := func_ref testTaint.sink(sunk: Swift.String) -> ()
		v21 := v20(v19)
		v22 := #0
		v23 := new $Int32
		v23._value := v22
		return v23
}

func `variable initialization expression of testTaint.Data.f : Swift.String`() {
	bb0:
		v0 := #
		v1 := #0
		v2 := #-1
		v3 := #$@thin String.Type
		v4 := builtin Swift.String.init(_builtinStringLiteral: Builtin.RawPointer, utf8CodeUnitCount: Builtin.Word, isASCII: Builtin.Int1) -> Swift.String
		return v0
}

func `testTaint.Data.f.modify : Swift.String`(v0 : $Data) {
	bb0(v0 : $Data) :
		yield v1 
	bb1:
		v2 := new $()
		return v2
	bb2:
		return 
}

func `testTaint.Data.init() -> testTaint.Data`(v0 : $Data) {
	bb0(v0 : $Data) :
		v1 := func_ref variable initialization expression of testTaint.Data.f : Swift.String
		v2 := v1()
		v0.f := v2
		return v0
}
```
**WALA IR:**
```
<METHOD><Code body of function Lmain></METHOD
<# ARGUMENTS>1</# ARGUMENTS>
<Code body of function Lmain>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..6]
    -> BB1
    -> BB2
BB2[7..18]
    -> BB2
    -> BB3
BB3[19..22]
    -> BB3
    -> BB4
BB4[23..29]
    -> BB4
    -> BB5
BB5[30..33]
    -> BB5
    -> BB6
BB6[34..40]
    -> BB6
    -> BB7
BB7[41..44]
    -> BB7
    -> BB8
BB8[45..50]
    -> BB9
BB9[-1..-2]
Instructions:
BB0
BB1
0   v27 = new <JavaScriptLoader,L$Data>@0     [27=[testTaint.p : testTaint.Data, 0x7f98a896f860]]
4   v29 = new <JavaScriptLoader,Lmain/testTaint.Data.__allocating_init() -> testTaint.Data>@4 [29=[0x7f98a896f9b0]]
6   v31 = invoke v29@6 v28:#$@thick Data.Type exception:v32 [31=[0x7f98a896fc60]29=[0x7f98a896f9b0]28=[0x7f98a896f950]]
BB2
8   fieldref v27.v33:#value = v31 = v31       [27=[testTaint.p : testTaint.Data, 0x7f98a896f860]31=[0x7f98a896fc60]]
9   v34 = new <JavaScriptLoader,L$Data>@9     [34=[testTaint.p2 : testTaint.Data, 0x7f98a896fda0]]
14   v35 = getfield < JavaScriptLoader, LRoot, value, <JavaScriptLoader,LRoot> > v27 [35=[0x7f98a8970010]27=[testTaint.p : testTaint.Data, 0x7f98a896f860]]
16   v37 = new <JavaScriptLoader,Lmain/testTaint.Data.f.getter : Swift.String>@16 [37=[0x7f98a89703f0]]
18   v39 = invoke v37@18 v35 exception:v40    [39=[0x7f98a8970740]37=[0x7f98a89703f0]35=[0x7f98a8970010]]
BB3
20   v41 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@20 [41=[0x7f98a8b252a0]]
22   v43 = invoke v41@22 v39 exception:v44    [43=[0x7f98a8b256b0]41=[0x7f98a8b252a0]39=[0x7f98a8970740]]
BB4
25   v45 = getfield < JavaScriptLoader, LRoot, value, <JavaScriptLoader,LRoot> > v27 [45=[0x7f98a8b26ac0]27=[testTaint.p : testTaint.Data, 0x7f98a896f860]]
27   v47 = new <JavaScriptLoader,Lmain/testTaint.source() -> Swift.String>@27 [47=[0x7f98a8b27410]]
29   v49 = invoke v47@29 exception:v50        [49=[0x7f98a8b27470]47=[0x7f98a8b27410]]
BB5
31   v51 = new <JavaScriptLoader,Lmain/testTaint.Data.f.setter : Swift.String>@31 [51=[0x7f98a8b27030]]
33   v53 = invoke v51@33 v49,v45 exception:v54 [53=[0x7f98a8b27510]51=[0x7f98a8b27030]49=[0x7f98a8b27470]45=[0x7f98a8b26ac0]]
BB6
36   v55 = getfield < JavaScriptLoader, LRoot, value, <JavaScriptLoader,LRoot> > v27 [55=[0x7f98a8b27310]27=[testTaint.p : testTaint.Data, 0x7f98a896f860]]
38   v57 = new <JavaScriptLoader,Lmain/testTaint.Data.f.getter : Swift.String>@38 [57=[0x7f98a8b27820]]
40   v59 = invoke v57@40 v55 exception:v60    [59=[0x7f98a8b27b30]57=[0x7f98a8b27820]55=[0x7f98a8b27310]]
BB7
42   v61 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@42 [61=[0x7f98a8b275f0]]
44   v63 = invoke v61@44 v59 exception:v64    [63=[0x7f98a8b27650]61=[0x7f98a8b275f0]59=[0x7f98a8b27b30]]
BB8
47   v66 = new <JavaScriptLoader,L$Int32>@47  [66=[0x7f98a8b27120]]
49   fieldref v66.v67:#_value = v65:#0 = v65:#0 [66=[0x7f98a8b27120]65=[0x7f98a8b270c0]]
50   return v66                               [66=[0x7f98a8b27120]]
BB9

<CLASS>function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data</CLASS
<METHOD><Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data></METHOD
<# ARGUMENTS>2</# ARGUMENTS>
<Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..4]
    -> BB1
    -> BB2
BB2[5..6]
    -> BB3
BB3[-1..-2]
Instructions:
BB0
BB1
0   v7 = new <JavaScriptLoader,L$Data>@0     testTaint.swift@[1:7]->[1:7] [7=[0x7f98a6639ab0]]
2   v8 = new <JavaScriptLoader,Lmain/testTaint.Data.__allocating_init() -> testTaint.Data/testTaint.Data.init() -> testTaint.Data>@2testTaint.swift@[1:7]->[1:7] [8=[0x7f98a6639bb0]]
4   v10 = invoke v8@4 v7 exception:v11       testTaint.swift@[1:7]->[1:7] [10=[0x7f98a6639c10]8=[0x7f98a6639bb0]7=[0x7f98a6639ab0]]
BB2
6   return v10                               testTaint.swift@[1:7]->[1:7] [10=[0x7f98a6639c10]]
BB3

<CLASS>function Lmain/testTaint.Data.f.getter : Swift.String</CLASS
<METHOD><Code body of function Lmain/testTaint.Data.f.getter : Swift.String></METHOD
<# ARGUMENTS>2</# ARGUMENTS>
<Code body of function Lmain/testTaint.Data.f.getter : Swift.String>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..3]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
1   v5 = getfield < JavaScriptLoader, LRoot, f, <JavaScriptLoader,LRoot> > v2testTaint.swift@[2:9]->[2:9] [5=[0x7f98a8b27cf0]2=[0x7f98a992b3e8]]
3   return v5                                testTaint.swift@[2:9]->[2:9] [5=[0x7f98a8b27cf0]]
BB2

<CLASS>function Lmain/testTaint.sink(sunk: Swift.String) -> ()</CLASS
<METHOD><Code body of function Lmain/testTaint.sink(sunk: Swift.String) -> ()></METHOD
<# ARGUMENTS>2</# ARGUMENTS>
<Code body of function Lmain/testTaint.sink(sunk: Swift.String) -> ()>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..14]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
1   v10 = new <JavaScriptLoader,L$(Array<Any>, Builtin.RawPointer)>@1testTaint.swift@[9:1]->[11:1] [10=[0x7f98a8950400]]
4   v11 = getfield < JavaScriptLoader, LRoot, 0, <JavaScriptLoader,LRoot> > v10testTaint.swift@[9:1]->[11:1] [11=[0x7f98a896ee10]10=[0x7f98a8950400]]
7   v14 = getfield < JavaScriptLoader, LRoot, 1, <JavaScriptLoader,LRoot> > v10testTaint.swift@[9:1]->[11:1] [14=[0x7f98a896ee28, 0x7f98a896ee10]10=[0x7f98a8950400]]
10   fieldref v14.v17:#value = v2 = v2       testTaint.swift@[9:1]->[11:1] [14=[0x7f98a896ee28, 0x7f98a896ee10]2=[0x7f98a992abb8]]
11   echo/print v14                          testTaint.swift@[9:1]->[11:1] [14=[0x7f98a896ee28, 0x7f98a896ee10]]
12   v18 = new <JavaScriptLoader,L$()>@12    testTaint.swift@[9:1]->[11:1] [18=[0x7f98a896f690]]
14   return v18                              testTaint.swift@[9:1]->[11:1] [18=[0x7f98a896f690]]
BB2

<CLASS>function Lmain/testTaint.source() -> Swift.String</CLASS
<METHOD><Code body of function Lmain/testTaint.source() -> Swift.String></METHOD
<# ARGUMENTS>1</# ARGUMENTS>
<Code body of function Lmain/testTaint.source() -> Swift.String>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..4]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
4   return v7:#I'm bad                       testTaint.swift@[5:1]->[7:1] [7=[0x7f98a8a2ef00]]
BB2

<CLASS>function Lmain/testTaint.Data.f.setter : Swift.String</CLASS
<METHOD><Code body of function Lmain/testTaint.Data.f.setter : Swift.String></METHOD
<# ARGUMENTS>3</# ARGUMENTS>
<Code body of function Lmain/testTaint.Data.f.setter : Swift.String>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..3]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
0   fieldref v3.v6:#f = v2 = v2              testTaint.swift@[2:9]->[2:9] [3=[0x7f98a992b540]2=[0x7f98a992b518]]
1   v7 = new <JavaScriptLoader,L$()>@1       testTaint.swift@[2:9]->[2:9] [7=[0x7f98a8b27ea0]]
3   return v7                                testTaint.swift@[2:9]->[2:9] [7=[0x7f98a8b27ea0]]
BB2

<CLASS>function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data/testTaint.Data.init() -> testTaint.Data</CLASS
<METHOD><Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data/testTaint.Data.init() -> testTaint.Data></METHOD
<# ARGUMENTS>2</# ARGUMENTS>
<Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data/testTaint.Data.init() -> testTaint.Data>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..2]
    -> BB1
    -> BB2
BB2[3..5]
    -> BB3
BB3[-1..-2]
Instructions:
BB0
BB1
0   v6 = new <JavaScriptLoader,Lmain/testTaint.Data.__allocating_init() -> testTaint.Data/testTaint.Data.init() -> testTaint.Data/variable initialization expression of testTaint.Data.f : Swift.String>@0testTaint.swift@[1:7]->[1:7] [6=[0x7f98a6639e90]]
2   v8 = invoke v6@2 exception:v9            testTaint.swift@[1:7]->[1:7] [8=[0x7f98a6639ef0]6=[0x7f98a6639e90]]
BB2
4   fieldref v2.v10:#f = v8 = v8             testTaint.swift@[1:7]->[1:7] [2=[0x7f98a7a23208]8=[0x7f98a6639ef0]]
5   return v2                                testTaint.swift@[1:7]->[1:7] [2=[0x7f98a7a23208]]
BB3

<CLASS>function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data/testTaint.Data.init() -> testTaint.Data/variable initialization expression of testTaint.Data.f : Swift.String</CLASS
<METHOD><Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data/testTaint.Data.init() -> testTaint.Data/variable initialization expression of testTaint.Data.f : Swift.String></METHOD
<# ARGUMENTS>1</# ARGUMENTS>
<Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data/testTaint.Data.init() -> testTaint.Data/variable initialization expression of testTaint.Data.f : Swift.String>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..4]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
4   return v7:#                              NO_SOURCE@[2:13]->[2:13] [7=[0x7f98a6639a50]]
BB2
```
**SDG:**
```
NORMAL fakeRootMethod:2 = new <JavaScriptLoader,Lmain>@0 Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere
 --> NORMAL fakeRootMethod:3 = invoke 2@1 exception:4 Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere
 --> PARAM_CALLER:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere[1]3 = invoke 2@1 exception:4 v2

NORMAL fakeRootMethod:3 = invoke 2@1 exception:4 Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere

PARAM_CALLER:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere[1]3 = invoke 2@1 exception:4 v2
 --> PARAM_CALLEE:Node: <Code body of function Lmain> Context: Everywhere v1

NORMAL_RET_CALLER:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere[1]3 = invoke 2@1 exception:4

METHOD_ENTRY:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere

METHOD_EXIT:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere

NORMAL do:[testTaint.p : testTaint.Data, 0x7f98a896f860]: 27 = new <JavaScriptLoader,L$Data>@0 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:fieldref 27.33 = 31 = 31 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7f98a896f9b0]: 29 = new <JavaScriptLoader,Lmain/testTaint.Data.__allocating_init() -> testTaint.Data>@4 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a896fc60]: 31 = invoke 29@6 28 exception:32 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]31 = invoke 29@6 28 exception:32 v29

NORMAL do:[0x7f98a896fc60]: 31 = invoke 29@6 28 exception:32 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]31 = invoke 29@6 28 exception:32 v29
 --> PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere v1

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]31 = invoke 29@6 28 exception:32 v28
 --> PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere v2

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]31 = invoke 29@6 28 exception:32
 --> NORMAL do:fieldref 27.33 = 31 = 31 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:fieldref 27.33 = 31 = 31 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[testTaint.p2 : testTaint.Data, 0x7f98a896fda0]: 34 = new <JavaScriptLoader,L$Data>@9 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7f98a8970010]: 35 = getfield < JavaScriptLoader, LRoot, value, <JavaScriptLoader,LRoot> > 27 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a8970740]: 39 = invoke 37@18 35 exception:40 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]39 = invoke 37@18 35 exception:40 v35

NORMAL do:[0x7f98a89703f0]: 37 = new <JavaScriptLoader,Lmain/testTaint.Data.f.getter : Swift.String>@16 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a8970740]: 39 = invoke 37@18 35 exception:40 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]39 = invoke 37@18 35 exception:40 v37

NORMAL do:[0x7f98a8970740]: 39 = invoke 37@18 35 exception:40 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]39 = invoke 37@18 35 exception:40 v37

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]39 = invoke 37@18 35 exception:40 v35

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]39 = invoke 37@18 35 exception:40
 --> NORMAL do:[0x7f98a8b256b0]: 43 = invoke 41@22 39 exception:44 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]43 = invoke 41@22 39 exception:44 v39

NORMAL do:[0x7f98a8b252a0]: 41 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@20 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a8b256b0]: 43 = invoke 41@22 39 exception:44 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]43 = invoke 41@22 39 exception:44 v41

NORMAL do:[0x7f98a8b256b0]: 43 = invoke 41@22 39 exception:44 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]43 = invoke 41@22 39 exception:44 v41

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]43 = invoke 41@22 39 exception:44 v39

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]43 = invoke 41@22 39 exception:44

NORMAL do:[0x7f98a8b26ac0]: 45 = getfield < JavaScriptLoader, LRoot, value, <JavaScriptLoader,LRoot> > 27 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a8b27510]: 53 = invoke 51@33 49,45 exception:54 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[33]53 = invoke 51@33 49,45 exception:54 v45

NORMAL do:[0x7f98a8b27410]: 47 = new <JavaScriptLoader,Lmain/testTaint.source() -> Swift.String>@27 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a8b27470]: 49 = invoke 47@29 exception:50 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[29]49 = invoke 47@29 exception:50 v47

NORMAL do:[0x7f98a8b27470]: 49 = invoke 47@29 exception:50 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[29]49 = invoke 47@29 exception:50 v47
 --> PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere v1

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[29]49 = invoke 47@29 exception:50
 --> NORMAL do:[0x7f98a8b27510]: 53 = invoke 51@33 49,45 exception:54 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[33]53 = invoke 51@33 49,45 exception:54 v49

NORMAL do:[0x7f98a8b27030]: 51 = new <JavaScriptLoader,Lmain/testTaint.Data.f.setter : Swift.String>@31 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a8b27510]: 53 = invoke 51@33 49,45 exception:54 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[33]53 = invoke 51@33 49,45 exception:54 v51

NORMAL do:[0x7f98a8b27510]: 53 = invoke 51@33 49,45 exception:54 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[33]53 = invoke 51@33 49,45 exception:54 v51

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[33]53 = invoke 51@33 49,45 exception:54 v49

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[33]53 = invoke 51@33 49,45 exception:54 v45

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[33]53 = invoke 51@33 49,45 exception:54

NORMAL do:[0x7f98a8b27310]: 55 = getfield < JavaScriptLoader, LRoot, value, <JavaScriptLoader,LRoot> > 27 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a8b27b30]: 59 = invoke 57@40 55 exception:60 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[40]59 = invoke 57@40 55 exception:60 v55

NORMAL do:[0x7f98a8b27820]: 57 = new <JavaScriptLoader,Lmain/testTaint.Data.f.getter : Swift.String>@38 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a8b27b30]: 59 = invoke 57@40 55 exception:60 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[40]59 = invoke 57@40 55 exception:60 v57

NORMAL do:[0x7f98a8b27b30]: 59 = invoke 57@40 55 exception:60 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[40]59 = invoke 57@40 55 exception:60 v57

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[40]59 = invoke 57@40 55 exception:60 v55

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[40]59 = invoke 57@40 55 exception:60
 --> NORMAL do:[0x7f98a8b27650]: 63 = invoke 61@44 59 exception:64 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[44]63 = invoke 61@44 59 exception:64 v59

NORMAL do:[0x7f98a8b275f0]: 61 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@42 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7f98a8b27650]: 63 = invoke 61@44 59 exception:64 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[44]63 = invoke 61@44 59 exception:64 v61

NORMAL do:[0x7f98a8b27650]: 63 = invoke 61@44 59 exception:64 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[44]63 = invoke 61@44 59 exception:64 v61

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[44]63 = invoke 61@44 59 exception:64 v59

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[44]63 = invoke 61@44 59 exception:64

NORMAL do:[0x7f98a8b27120]: 66 = new <JavaScriptLoader,L$Int32>@47 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:fieldref 66.67 = 65 = 65 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:return 66 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:fieldref 66.67 = 65 = 65 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:return 66 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere[1]3 = invoke 2@1 exception:4

METHOD_ENTRY:Node: <Code body of function Lmain> Context: Everywhere

METHOD_EXIT:Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7f98a6639ab0]: 7 = new <JavaScriptLoader,L$Data>@0 Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere
 --> NORMAL do:[0x7f98a6639c10]: 10 = invoke 8@4 7 exception:11 Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere[4]10 = invoke 8@4 7 exception:11 v7

NORMAL do:[0x7f98a6639bb0]: 8 = new <JavaScriptLoader,Lmain/testTaint.Data.__allocating_init() -> testTaint.Data/testTaint.Data.init() -> testTaint.Data>@2 Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere
 --> NORMAL do:[0x7f98a6639c10]: 10 = invoke 8@4 7 exception:11 Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere[4]10 = invoke 8@4 7 exception:11 v8

NORMAL do:[0x7f98a6639c10]: 10 = invoke 8@4 7 exception:11 Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere[4]10 = invoke 8@4 7 exception:11 v8

PARAM_CALLER:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere[4]10 = invoke 8@4 7 exception:11 v7

NORMAL_RET_CALLER:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere[4]10 = invoke 8@4 7 exception:11
 --> NORMAL do:return 10 Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere

NORMAL do:return 10 Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere v1

PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere v2

NORMAL_RET_CALLEE:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]31 = invoke 29@6 28 exception:32

METHOD_ENTRY:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere

METHOD_EXIT:Node: <Code body of function Lmain/testTaint.Data.__allocating_init() -> testTaint.Data> Context: Everywhere

NORMAL do:return 7 Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[29]49 = invoke 47@29 exception:50

METHOD_ENTRY:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere

METHOD_EXIT:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere
```