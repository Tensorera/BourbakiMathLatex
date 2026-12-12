## 题面

**第 8 题** ¶

设 A 为整环，其中每个素理想 ≠0 都是可逆的。证明 A 是 Dedekind 整环。（先证明 A 的每个素理想 p' ≠ 0 都是极大理想，注意若 p 是满足 p ≠ p' 且 p ⊃ p' 的素理想，则 p': p = p'（第二章 § 1 习题 8 (b)），另一方面 p': p = p'p⁻¹，从而得到矛盾。推出 A 是 Noether 环（第二章 § 1 习题 6 (b)），最后使用第二章 § 5 第 6 节定理 4，证明对 A 的每个极大理想 m，A\_m 是域或离散赋值环。）

## 解答

若有两个非零素理想 $\mathfrak q\subsetneq\mathfrak p$，选 $\mathfrak p\setminus\mathfrak q$ 的元素，由 $\mathfrak q$ 素得 $\mathfrak q:\mathfrak p=\mathfrak q$。又因 $\mathfrak p$ 可逆，这个传递子等于 $\mathfrak q\mathfrak p^{-1}$。消去可逆的 $\mathfrak q$ 得 $\mathfrak p^{-1}=A$，矛盾。因此非零素理想都极大。

每个非零可逆理想有限生成，零理想也有限生成，因此所有素理想有限生成，从而 $A$ Noether（Cohen 判据. 若存在非有限生成理想，取按包含极大的一个 $I$；若 $xy\in I$ 而 $x,y\notin I$，则 $I+(x)$ 和 $I:x$ 均有限生成，取前者的 $x$ 及有限多个来自 $I$ 的生成元，再加入后者生成元乘 $x$，即得 $I$ 有限生成，矛盾）。在每个非零极大理想处局部化，可逆极大理想变成主理想，故对应的 Noether 局部整环是离散赋值环；若零理想极大则为域。由 Dedekind 的局部判据得结论。

---
