## 题面

设A、B、C为集合，f为A到B的映射，g为B到C的映射，h为C到A的映射。证明：如果这三个映射中有两个 $h \circ g \circ f$ , $g \circ f \circ h$ , $f \circ h \circ g$ 都是满射且第三个是单射，则 f、g、h 均为双射。

## 解答

循环重命名后，可设 $A$ 上的 $hgf$ 单射，而 $B$ 上的 $fhg$ 和 $C$ 上的 $gfh$ 满射。于是 $f$ 由其出现在单射的首端而单射，由出现在满射的尾端而满射，故双射。接着 $hg=(hgf)f^{-1}$ 单射，因而 $g$ 单射；而 $gfh$ 满射给出 $g$ 满射。故 $g$ 也双射。最后由 $g\circ f\circ h$ 满射及 $g\circ f$ 双射，写
$$
h=(g\circ f)^{-1}\circ(g\circ f\circ h),
$$
故 $h$ 满射，且由 $h\circ g$ 单射和 $g$ 满射得 $h$ 单射。

---
