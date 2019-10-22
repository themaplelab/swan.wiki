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
**WALA IR:**
```
*** DUMPING CHA... ***
<CLASS>Core[Root]</CLASS
<CLASS>Core[Undefined]</CLASS
<CLASS>Core[Primitives]</CLASS
<CLASS>Core[FakeRoot]</CLASS
<CLASS>Core[String]</CLASS
<CLASS>Core[Null]</CLASS
<CLASS>Core[Array]</CLASS
<CLASS>Core[Object]</CLASS
<CLASS>Core[TypeError]</CLASS
<CLASS>Core[CodeBody]</CLASS
<CLASS>Core[Function]</CLASS
<CLASS>Core[Script]</CLASS
<CLASS>Core[Boolean]</CLASS
<CLASS>Core[Number]</CLASS
<CLASS>Core[Date]</CLASS
<CLASS>Core[RegExp]</CLASS
<CLASS>Core[BooleanObject]</CLASS
<CLASS>Core[NumberObject]</CLASS
<CLASS>Core[DateObject]</CLASS
<CLASS>Core[RegExpObject]</CLASS
<CLASS>Core[StringObject]</CLASS
<CLASS>function Lmain</CLASS
<METHOD><Code body of function Lmain></METHOD
<# ARGUMENTS>1</# ARGUMENTS>
<Code body of function Lmain>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..6]
    -> BB1
    -> BB2
BB2[7..8]
    -> BB3
    -> BB11
BB3[9..15]
    -> BB4
    -> BB11
BB4[16..18]
    -> BB4
    -> BB5
BB5[19..22]
    -> BB5
    -> BB6
BB6[23..24]
    -> BB7
    -> BB11
BB7[25..29]
    -> BB8
    -> BB11
BB8[30..32]
    -> BB8
    -> BB9
BB9[33..35]
    -> BB10
    -> BB11
BB10[36..36]
    -> BB11
BB11[-1..-2]
Instructions:
BB0
BB1
0   v2 = new <JavaScriptLoader,LArray>@0      [2=[arguments]]
1   v24 = new <JavaScriptLoader,L$Data>@1    testTaint.swift@[13:5]->[13:5]
2   global:global testTaint.p : testTaint.Data = v24testTaint.swift@[13:5]->[13:5]
3   v36 = new <JavaScriptLoader,L$Data>@3     [36=[0x7fba334840f0, 0x7fba33482f20]]
5   v39 = new <JavaScriptLoader,Lmain/variable initialization expression of testTaint.Data.f : Swift.String>@5
6   v38 = invoke v39@6 exception:v41          [38=[0x7fba334844a0]]
BB2
8   fieldref v36.v42:#f = v38 = v38           [36=[0x7fba334840f0, 0x7fba33482f20]38=[0x7fba334844a0]]
BB3
10   v44 = new <JavaScriptLoader,L$Data>@10  testTaint.swift@[14:5]->[14:5] [44=[testTaint.p2 : testTaint.Data]]
15   v46 = getfield < JavaScriptLoader, LRoot, f, <JavaScriptLoader,LRoot> > v36 [46=[0x7fba334834f0]36=[0x7fba334840f0, 0x7fba33482f20]]
BB4
17   v50 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@17testTaint.swift@[15:1]->[15:16]
18   v49 = invoke v50@18 v46 exception:v52   testTaint.swift@[15:1]->[15:16] [49=[0x7fba334825a0]46=[0x7fba334834f0]]
BB5
21   v54 = new <JavaScriptLoader,Lmain/testTaint.source() -> Swift.String>@21testTaint.swift@[16:7]->[16:14]
22   v53 = invoke v54@22 exception:v56       testTaint.swift@[16:7]->[16:14] [53=[0x7fba33482c50]]
BB6
24   fieldref v36.v42:#f = v53 = v53          [36=[0x7fba334840f0, 0x7fba33482f20]53=[0x7fba33482c50]]
BB7
25   v58 = new <JavaScriptLoader,L$()>@25     [58=[0x7fba33483d80]]
29   v60 = getfield < JavaScriptLoader, LRoot, f, <JavaScriptLoader,LRoot> > v36 [60=[0x7fba334834f0]36=[0x7fba334840f0, 0x7fba33482f20]]
BB8
31   v63 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@31testTaint.swift@[17:1]->[17:16]
32   v62 = invoke v63@32 v60 exception:v65   testTaint.swift@[17:1]->[17:16] [62=[0x7fba334830b0]60=[0x7fba334834f0]]
BB9
34   v66 = new <JavaScriptLoader,L$Int32>@34 testTaint.swift@[0:0]->[0:0]
35   fieldref v66.v67:#_value = v3:#0 = v3:#0testTaint.swift@[0:0]->[0:0]
BB10
36   return v66                              testTaint.swift@[0:0]->[0:0]
BB11

<CLASS>function Lmain/variable initialization expression of testTaint.Data.f : Swift.String</CLASS
<METHOD><Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String></METHOD
<# ARGUMENTS>1</# ARGUMENTS>
<Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..2]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
0   v2 = new <JavaScriptLoader,LArray>@0     NO_SOURCE@[2:13]->[2:13] [2=[arguments]]
2   return v10:#                             testTaint.swift@[0:0]->[0:0] [10=[0x7fba3375f600]]
BB2

<CLASS>function Lmain/testTaint.sink(sunk: Swift.String) -> ()</CLASS
<METHOD><Code body of function Lmain/testTaint.sink(sunk: Swift.String) -> ()></METHOD
<# ARGUMENTS>2</# ARGUMENTS>
<Code body of function Lmain/testTaint.sink(sunk: Swift.String) -> ()>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..5]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
0   v3 = new <JavaScriptLoader,LArray>@0     testTaint.swift@[9:1]->[11:1] [3=[arguments]]
2   echo/print v2                            testTaint.swift@[9:1]->[11:1] [2=[0x7fba351dd3b8, 0x7fba33762280]]
3   v18 = new <JavaScriptLoader,L$()>@3      testTaint.swift@[9:1]->[11:1] [18=[0x7fba337618c0]]
5   return v18                               testTaint.swift@[9:1]->[11:1] [18=[0x7fba337618c0]]
BB2

<CLASS>function Lmain/testTaint.source() -> Swift.String</CLASS
<METHOD><Code body of function Lmain/testTaint.source() -> Swift.String></METHOD
<# ARGUMENTS>1</# ARGUMENTS>
<Code body of function Lmain/testTaint.source() -> Swift.String>
CFG:
BB0[-1..-2]
    -> BB1
BB1[0..2]
    -> BB2
BB2[-1..-2]
Instructions:
BB0
BB1
0   v2 = new <JavaScriptLoader,LArray>@0     testTaint.swift@[5:1]->[7:1] [2=[arguments]]
2   return v10:#I'm bad                      testTaint.swift@[6:5]->[6:12] [10=[0x7fba3484fc90]]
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

NORMAL do:[arguments]: 2 = new <JavaScriptLoader,LArray>@0 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:24 = new <JavaScriptLoader,L$Data>@1 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:global:global testTaint.p : testTaint.Data = 24 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:global:global testTaint.p : testTaint.Data = 24 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7fa65f716480, 0x7fa65f465900]: 36 = new <JavaScriptLoader,L$Data>@3 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:fieldref 36.42 = 38 = 38 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:fieldref 36.42 = 53 = 53 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:39 = new <JavaScriptLoader,Lmain/variable initialization expression of testTaint.Data.f : Swift.String>@5 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f465010]: 38 = invoke 39@6 exception:41 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]38 = invoke 39@6 exception:41 v39

NORMAL do:[0x7fa65f465010]: 38 = invoke 39@6 exception:41 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]38 = invoke 39@6 exception:41 v39
 --> PARAM_CALLEE:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere v1

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]38 = invoke 39@6 exception:41
 --> NORMAL do:fieldref 36.42 = 38 = 38 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:fieldref 36.42 = 38 = 38 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[testTaint.p2 : testTaint.Data]: 44 = new <JavaScriptLoader,L$Data>@10 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7fa660a1ae10]: 46 = getfield < JavaScriptLoader, LRoot, f, <JavaScriptLoader,LRoot> > 36 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f464f50]: 49 = invoke 50@18 46 exception:52 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52 v46

NORMAL do:50 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@17 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f464f50]: 49 = invoke 50@18 46 exception:52 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52 v50

NORMAL do:[0x7fa65f464f50]: 49 = invoke 50@18 46 exception:52 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52 v50

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52 v46

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52

NORMAL do:54 = new <JavaScriptLoader,Lmain/testTaint.source() -> Swift.String>@21 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f465860]: 53 = invoke 54@22 exception:56 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]53 = invoke 54@22 exception:56 v54

NORMAL do:[0x7fa65f465860]: 53 = invoke 54@22 exception:56 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]53 = invoke 54@22 exception:56 v54
 --> PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere v1

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]53 = invoke 54@22 exception:56
 --> NORMAL do:fieldref 36.42 = 53 = 53 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:fieldref 36.42 = 53 = 53 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7fa660a1af70]: 58 = new <JavaScriptLoader,L$()>@25 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7fa660a1ae10]: 60 = getfield < JavaScriptLoader, LRoot, f, <JavaScriptLoader,LRoot> > 36 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f465a40]: 62 = invoke 63@32 60 exception:65 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65 v60

NORMAL do:63 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@31 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f465a40]: 62 = invoke 63@32 60 exception:65 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65 v63

NORMAL do:[0x7fa65f465a40]: 62 = invoke 63@32 60 exception:65 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65 v63

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65 v60

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65

NORMAL do:66 = new <JavaScriptLoader,L$Int32>@34 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:fieldref 66.67 = 3 = 3 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:return 66 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:fieldref 66.67 = 3 = 3 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:return 66 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: synthetic < JavaScriptLoader, LFakeRoot, fakeRootMethod()V > Context: Everywhere[1]3 = invoke 2@1 exception:4

METHOD_ENTRY:Node: <Code body of function Lmain> Context: Everywhere

METHOD_EXIT:Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[arguments]: 2 = new <JavaScriptLoader,LArray>@0 Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere

NORMAL do:return 10 Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]38 = invoke 39@6 exception:41

METHOD_ENTRY:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere

METHOD_EXIT:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere

NORMAL do:[arguments]: 2 = new <JavaScriptLoader,LArray>@0 Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere

NORMAL do:return 10 Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]53 = invoke 54@22 exception:56

METHOD_ENTRY:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere

METHOD_EXIT:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere

```

**Pruned `Graph<Statement>`:**
```
NORMAL do:[arguments]: 2 = new <JavaScriptLoader,LArray>@0 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:24 = new <JavaScriptLoader,L$Data>@1 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:global:global testTaint.p : testTaint.Data = 24 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:global:global testTaint.p : testTaint.Data = 24 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7fa65f716480, 0x7fa65f465900]: 36 = new <JavaScriptLoader,L$Data>@3 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:fieldref 36.42 = 38 = 38 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:fieldref 36.42 = 53 = 53 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:39 = new <JavaScriptLoader,Lmain/variable initialization expression of testTaint.Data.f : Swift.String>@5 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f465010]: 38 = invoke 39@6 exception:41 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]38 = invoke 39@6 exception:41 v39

NORMAL do:[0x7fa65f465010]: 38 = invoke 39@6 exception:41 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]38 = invoke 39@6 exception:41 v39
 --> PARAM_CALLEE:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere v1

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]38 = invoke 39@6 exception:41
 --> NORMAL do:fieldref 36.42 = 38 = 38 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:fieldref 36.42 = 38 = 38 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[testTaint.p2 : testTaint.Data]: 44 = new <JavaScriptLoader,L$Data>@10 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7fa660a1ae10]: 46 = getfield < JavaScriptLoader, LRoot, f, <JavaScriptLoader,LRoot> > 36 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f464f50]: 49 = invoke 50@18 46 exception:52 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52 v46

NORMAL do:50 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@17 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f464f50]: 49 = invoke 50@18 46 exception:52 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52 v50

NORMAL do:[0x7fa65f464f50]: 49 = invoke 50@18 46 exception:52 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52 v50

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52 v46

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[18]49 = invoke 50@18 46 exception:52

NORMAL do:54 = new <JavaScriptLoader,Lmain/testTaint.source() -> Swift.String>@21 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f465860]: 53 = invoke 54@22 exception:56 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]53 = invoke 54@22 exception:56 v54

NORMAL do:[0x7fa65f465860]: 53 = invoke 54@22 exception:56 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]53 = invoke 54@22 exception:56 v54
 --> PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere v1

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]53 = invoke 54@22 exception:56
 --> NORMAL do:fieldref 36.42 = 53 = 53 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:fieldref 36.42 = 53 = 53 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7fa660a1af70]: 58 = new <JavaScriptLoader,L$()>@25 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[0x7fa660a1ae10]: 60 = getfield < JavaScriptLoader, LRoot, f, <JavaScriptLoader,LRoot> > 36 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f465a40]: 62 = invoke 63@32 60 exception:65 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65 v60

NORMAL do:63 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@31 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:[0x7fa65f465a40]: 62 = invoke 63@32 60 exception:65 Node: <Code body of function Lmain> Context: Everywhere
 --> PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65 v63

NORMAL do:[0x7fa65f465a40]: 62 = invoke 63@32 60 exception:65 Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65 v63

PARAM_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65 v60

NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[32]62 = invoke 63@32 60 exception:65

NORMAL do:66 = new <JavaScriptLoader,L$Int32>@34 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:fieldref 66.67 = 3 = 3 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL do:return 66 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:fieldref 66.67 = 3 = 3 Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:return 66 Node: <Code body of function Lmain> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain> Context: Everywhere

NORMAL do:[arguments]: 2 = new <JavaScriptLoader,LArray>@0 Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere

NORMAL do:return 10 Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain/variable initialization expression of testTaint.Data.f : Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[6]38 = invoke 39@6 exception:41

NORMAL do:[arguments]: 2 = new <JavaScriptLoader,LArray>@0 Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere

NORMAL do:return 10 Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere

PARAM_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere v1

NORMAL_RET_CALLEE:Node: <Code body of function Lmain/testTaint.source() -> Swift.String> Context: Everywhere
 --> NORMAL_RET_CALLER:Node: <Code body of function Lmain> Context: Everywhere[22]53 = invoke 54@22 exception:56

```