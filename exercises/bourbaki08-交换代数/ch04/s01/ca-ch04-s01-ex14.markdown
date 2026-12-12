## 题面

**第 14 题**

设 A 是整环，$a \neq 0$ 是 A 的元素，p 是 $\operatorname{Ass}(A/aA)$ 的元素。证明对 p 的每个元素 $b \neq 0$ ，有 $\mathfrak{p} \in \operatorname{Ass}(A/bA)$ （若 $c \in A$ 使关系 $xc \in aA$ 等价于 $x \in p$ ，证明存在 $d \in A$ 使 $xd \in bA$ 等价于 $xc \in aA$ ）。

## 解答

取 $c$ 使 $\operatorname{Ann}(c+aA)=\mathfrak p$。因 $b\in\mathfrak p$，可写 $bc=ad$，其中 $d\in A$。在分式域中，
$$
xd\in bA\ \Longleftrightarrow\ (b/a)xc\in bA
\ \Longleftrightarrow\ xc\in aA
$$
因为 $a,b\ne0$ 可消去。因此 $d+bA$ 的零化子恰为 $\mathfrak p$，给出伴随性。

---
