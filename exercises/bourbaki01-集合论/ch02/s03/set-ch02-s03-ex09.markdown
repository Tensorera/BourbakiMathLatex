## 题面

设A、B、C、D为集合，f为A到B的映射，g为B到C的映射，h为C到D的映射。若 $g \circ f$ 并且 $h \circ g$ 是双射，证明f、g、h全都是双射。

## 解答

$g\circ f$ 满射使 $g$ 满射，$h\circ g$ 单射使 $g$ 单射，所以 $g$ 双射。再写
$$
f=g^{-1}\circ(g\circ f),\qquad h=(h\circ g)\circ g^{-1},
$$
便得 $f,h$ 也为双射。

---
