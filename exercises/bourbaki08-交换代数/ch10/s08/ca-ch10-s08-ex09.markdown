## 题面

**第 9 题**

设 A 为满足条件 (GM) 的 Noether 局部环（§ 3, 习题 13）。

**a)** 设 I 为内射 A-模的一个长度为 $\ell$ 的复形，其同调非零且为有限型的。证明不等式 $\ell \geqslant \dim(A)$（用 Matlis 对偶化为该处 a) 的情形）。

**b)** 若存在一个内射维数有限的有限生成 A-模 M，则 A 是 Macaulay 环（对 M 的一个内射分解应用 a)）。

**c)** 为使 A 是 Gorenstein 环，必须且只需它拥有一个内射维数有限的循环模（利用习题 8, b)）。

## 解答

**a)** 对 $I$ 给 Matlis 对偶。其各项由习题 5 平坦，且同调是原非零有限生成同调的 Matlis 对偶，因而是 Artin 模，并仍有非零项。每个 Artin 模的支撑包含于闭点（它是极大理想幂挠）。这样得到正好符合 §3 习题 13(a) 的长度 $\ell$ 的平坦复形，故 $\ell\ge\dim A$。

**b)** 对非零有限生成的 $M$ 用其有限内射分解，a) 给 $\operatorname{id}M\ge\dim A$。Bass 公式给 $\operatorname{id}M=\operatorname{prof}A$，故恰等于维数，即 Macaulay。

**c)** 需要非零循环模 $T$。若 $A$ Gorenstein，取 $T=A$。反向由 b) 已知 $A$ Macaulay。可忠实平坦地完备化：有限生成模的高次 $\operatorname{Ext}_A(k,T)$ 消失在完备化后保持，并由局部判据给 $\widehat T$ 的有限内射维数。完备局部 Macaulay 环有对偶模 $\omega$。由 §9 习题 5 的有限内射维数分解，$T\simeq\omega\otimes_A\operatorname{Hom}_A(\omega,T)$。取模极大理想后，左边维数一，右边维数为两个非零因子的最小生成数之积，所以 $\omega$ 循环。典则模忠实，于是循环 $\omega\simeq A$，故完备化 Gorenstein。此性质沿完备化下降（用深度和类型），完成原环结论。

---
