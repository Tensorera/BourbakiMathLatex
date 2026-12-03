## 题面

设 E 为一个有序集，其中每个区间 $[a, b]$ 都是有限的。设 S 为 $E \times E$ 的由有序对 $(x, y)$ （满足 $x \leqslant y$ ）组成的子集。证明在 A-模 $\mathbf{A}^{(\mathrm{s})}$ （由 S 中元素的形式线性组合构成）上，通过取余积定义了一个余结合的余代数结构

$$
c ((x, y)) = \sum_ {x \leqslant z \leqslant y} (x, z) \otimes (z, y).
$$

对于这个余代数，线性形式 $\gamma$ 使得

$$
\gamma ((x, y)) = 0 \quad \text { if } \quad x \neq y \text { in   E }, \quad \gamma ((x, x)) = 1
$$

是一个余单位。

## 解答

用 $[x,y]$ 表示向量模中的基元 $(x,y)$。题定和在每个基元上有限，故唯一线性延到余积 $c$。在基元上，
$$
(c\otimes1)c([x,y])
=\sum_{x\le u\le z\le y}[x,u]\otimes[u,z]\otimes[z,y].
$$
而 $(1\otimes c)c([x,y])$ 是相同的有限和，只是先选 $u$ 再选 $z$。故余结合。由所给定义，$(\gamma\otimes1)c([x,y])$ 只在中间点为 $x$ 时留下 $[x,y]$；$(1\otimes\gamma)c([x,y])$ 只在中间点为 $y$ 时留下同一项。这就是两个余单位等式。

---
