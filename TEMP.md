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
BB3[9..16]
    -> BB4
    -> BB11
BB4[17..19]
    -> BB4
    -> BB5
BB5[20..23]
    -> BB5
    -> BB6
BB6[24..25]
    -> BB7
    -> BB11
BB7[26..31]
    -> BB8
    -> BB11
BB8[32..34]
    -> BB8
    -> BB9
BB9[35..37]
    -> BB10
    -> BB11
BB10[38..38]
    -> BB11
BB11[-1..-2]
Instructions:
BB0
BB1
0   v2 = new <JavaScriptLoader,LArray>@0      [2=[arguments]]
1   v24 = new <JavaScriptLoader,L$Data>@1    testTaint.swift@[13:5]->[13:5]
2   global:global testTaint.p : testTaint.Data = v24testTaint.swift@[13:5]->[13:5]
3   v36 = new <JavaScriptLoader,L$Data>@3     [36=[0x7fccfa07be20, 0x7fccfa07aa90]]
5   v39 = new <JavaScriptLoader,Lmain/variable initialization expression of testTaint.Data.f : Swift.String>@5
6   v38 = invoke v39@6 exception:v41          [38=[0x7fccfa07c1d0]]
BB2
8   fieldref v36.v42:#f = v38 = v38           [36=[0x7fccfa07be20, 0x7fccfa07aa90]38=[0x7fccfa07c1d0]]
BB3
10   v44 = new <JavaScriptLoader,L$Data>@10  testTaint.swift@[14:5]->[14:5] [44=[testTaint.p2 : testTaint.Data]]
15   v5 = prototype_values(v36)               [36=[0x7fccfa07be20, 0x7fccfa07aa90]]
16   v46 = getfield < JavaScriptLoader, LRoot, f, <JavaScriptLoader,LRoot> > v5 [46=[0x7fccfa07b920]]
BB4
18   v50 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@18testTaint.swift@[15:1]->[15:16]
19   v49 = invoke v50@19 v46 exception:v52   testTaint.swift@[15:1]->[15:16] [49=[0x7fccfa07a320]46=[0x7fccfa07b920]]
BB5
22   v54 = new <JavaScriptLoader,Lmain/testTaint.source() -> Swift.String>@22testTaint.swift@[16:7]->[16:14]
23   v53 = invoke v54@23 exception:v56       testTaint.swift@[16:7]->[16:14] [53=[0x7fccfa07aba0]]
BB6
25   fieldref v36.v42:#f = v53 = v53          [36=[0x7fccfa07be20, 0x7fccfa07aa90]53=[0x7fccfa07aba0]]
BB7
26   v58 = new <JavaScriptLoader,L$()>@26     [58=[0x7fccfa07bad0]]
30   v8 = prototype_values(v36)               [36=[0x7fccfa07be20, 0x7fccfa07aa90]]
31   v60 = getfield < JavaScriptLoader, LRoot, f, <JavaScriptLoader,LRoot> > v8 [60=[0x7fccfa07b920]]
BB8
33   v63 = new <JavaScriptLoader,Lmain/testTaint.sink(sunk: Swift.String) -> ()>@33testTaint.swift@[17:1]->[17:16]
34   v62 = invoke v63@34 v60 exception:v65   testTaint.swift@[17:1]->[17:16] [62=[0x7fccfa07ad80]60=[0x7fccfa07b920]]
BB9
36   v66 = new <JavaScriptLoader,L$Int32>@36 testTaint.swift@[0:0]->[0:0]
37   fieldref v66.v67:#_value = v3:#0 = v3:#0testTaint.swift@[0:0]->[0:0]
BB10
38   return v66                              testTaint.swift@[0:0]->[0:0]
BB11
```
```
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
2   return v10:#                             testTaint.swift@[0:0]->[0:0] [10=[0x7fccf8c555a0]]
BB2
```
```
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
2   echo/print v2                            testTaint.swift@[9:1]->[11:1] [2=[0x7fccf927dfb8, 0x7fccfa0790a0]]
3   v18 = new <JavaScriptLoader,L$()>@3      testTaint.swift@[9:1]->[11:1] [18=[0x7fccfa0786e0]]
5   return v18                               testTaint.swift@[9:1]->[11:1] [18=[0x7fccfa0786e0]]
BB2
```
```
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
2   return v10:#I'm bad                      testTaint.swift@[6:5]->[6:12] [10=[0x7fccfa05f410]]
BB2
```