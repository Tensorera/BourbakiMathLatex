## 题面

**第 20 题** ¶

若整环 A 的每个有限生成理想都是主理想，则称 A 为 Bézout 整环（或 Bezout 整环）。每个 Bézout Noether 整环都是主理想整环。每个赋值环都是 Bézout 整环（因此 Bézout 整环未必是 Noether 环，也未必完全整闭）。

**(a)** 证明每个 Bézout 整环都是整闭的（参见习题 6）。若一个整环是右定向的 Bézout 子整环族的并，则它是 Bézout 整环。若 A 是 Bézout 整环，则对于 A 的每个乘性子集 S，S $^{-1}$ A 也是 Bézout 整环，只要 0 $\notin$ S。

**(b)** 设 $v_{i}$（ $1 \leqslant i \leqslant n$）为域 $K$ 上的独立赋值，$A_{i}$ 为赋值 $v_{i}$ 的环。证明 $A$（各 $A_{i}$ 的交）是 Bézout 整环。（若理想 $a$ 是 $A$ 的有限生成理想，则 $v_{i}(x)$（对 $x \in a$ 取值）的集合有最小元 $\alpha_{i}$，该最小元属于 $v_{i}$ 的取值群；对所有 $i$，取 $x_{i} \in a$ 使得 $v_{i}(x_{i}) = \alpha_{i}$ 。使用逼近定理（第六章 §7 第 2 节，

定理 1），证明存在 $a_i \in \mathbf{A}$，使得 $x = \sum_{i=1}^{n} a_i x_i \in \mathfrak{a}$ 满足关系 $v_i(x) = \alpha_i$（$1 \leqslant i \leqslant n$）。若 $v_i$ 是离散赋值，则 $\mathbf{A}$ 是主理想整环。

**(c)** 设 K 为特征 $\neq2$ 的代数闭域，且 A 为 $\mathbf{K}(\mathbf{X})$ 的代数闭包中由 $\mathbf{K}$ 以及两个元素序列 $(x_{n})$、$(1 / x_{n})$（ $1 \leqslant n < +\infty$）生成的子环，其中 $x_{1} = \mathbf{X}$ 且 $x_{n-1} = x_{n}^{2}$。证明 $\mathbf{A}$ 是 Bézout 整环（使用 (a)）。若 $\mathfrak{p}$ 是满足 $\neq 0$ 的 $\mathbf{A}$ 中的素理想，证明 $\mathfrak{p}$ 由形如 $x_{n} - a_{n}$ 的元素序列生成，其中 $a_{n} \in \mathbf{K}$、$a_{n} \neq 0$ 且 $a_{n}^{2} = a_{n-1}$（考虑对所有 $n$ 的交 $\mathfrak{p} \cap \mathbf{K}[x_{n}, 1 / x_{n}]$）。证明 $\mathfrak{p}$ 不是有限生成的。

## 解答

---
