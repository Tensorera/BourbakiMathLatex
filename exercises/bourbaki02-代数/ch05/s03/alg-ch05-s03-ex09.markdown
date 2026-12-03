## 题面

设 $\mathbf{K}$ 是一个域， $\mathbf{E}$ 是 $\mathbf{K}$ 的一个扩张，且 $\mathbf{S}$ 是 $\mathbf{E} - \mathbf{K}$ 的一个子集.

a) 证明由扩张 $\mathbf{L} \subset \mathbf{E}$ （ $\mathbf{K}$ 的、满足 $\mathbf{L} \cap \mathbf{S} = \varnothing$ 的）组成的集合按包含关系排序具有一个极大元 $\mathbf{M}$ .

b) 证明：若 S 是有限的，则 E 是 M 的代数扩张。

## 解答

**a)** 题给集合非空，因为含 $K$。一条包含链的并是域，且若含 $S$ 的某个元素，则链中某个成员已含这个元素，矛盾。故链都有上界，Zorn 引理给出极大元 $M$。

**b)** 若 $E/M$ 非代数，取 $t\in E$ 在 $M$ 上超越。$S\cap M(t)$ 的元素全是不属于 $M$ 的有理函数，且数目有限。给定任一 $r(t)\notin M$，其高度为约分后分子、分母次数的最大者。若它属于 $M(t^N)$，则高度是 $N$ 的正倍数：把该元素写成互素的 $P(t^N)/Q(t^N)$，互素由 Bézout 等式保留，次数都乘 $N$。取 $N$ 大于 $S\cap M(t)$ 中所有高度，即得 $M(t^N)\cap S=\varnothing$。但它严格包含 $M$，与极大性矛盾。

---
