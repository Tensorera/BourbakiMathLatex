## 题面

让 $(\mathbf{G}_t)_{t\in I}$ 为一族图。证明对每个集合 $X$ 我们拥有

$$
\left(\bigcup_ {i \in I} G _ {i}\right) \langle X \rangle = \bigcup_ {i \in I} G _ {i} \langle X \rangle ,
$$

并且对每个对象 x，

$$
\left(\bigcap_ {i \in I} G _ {i}\right) \langle \{x \} \rangle = \bigcap_ {i \in I} G _ {i} \langle \{x \} \rangle .
$$

给出两个图 $\mathbf{G}$ , $\mathbf{H}$ 和一个集合 $\mathbf{X}$ 使得

$$
(G \cap H) \langle X \rangle \neq G \langle X \rangle \cap H \langle X \rangle .
$$

## 解答

$y\in(\bigcup_iG_i)\langle X\rangle$ 等价于存在 $x\in X$ 及 $i\in I$ 使 $(x,y)\in G_i$，恰是 $y\in\bigcup_iG_i\langle X\rangle$。当 $X=\{x\}$ 时，$y\in(\bigcap_iG_i)\langle\{x\}\rangle$ 等价于对所有 $i$ 有 $(x,y)\in G_i$，于是等于 $\bigcap_iG_i\langle\{x\}\rangle$。无公共底集的空交不作定义。若所有图均在同一个 $A\times B$ 中，并采用相对空交，第二式对于 $x\in A$ 及空指标集也成立，右侧空交取为 $B$。

例如取 $G=\{(0,2)\}$、$H=\{(1,2)\}$、$X=\{0,1\}$。则 $G\cap H=\varnothing$，但两个图分别作用于 $X$ 所得的像均为 $\{2\}$。

---
