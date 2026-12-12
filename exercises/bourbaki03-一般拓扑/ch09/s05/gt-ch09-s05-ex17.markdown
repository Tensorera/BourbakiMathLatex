## 题面

a) 试证完备度量空间的每个乘积 $\mathbf{X} = \prod_{i\in \mathbf{I}}\mathbf{X}_i$ 都是贝尔空间。[按定理 1 的证法论证，取 $\mathbf{G}_n$ 为初等集（第 I 章，§ 4，第 1 节），其所有投影或为整个空间，或直径 $\leqslant 1 / n$；然后注意存在 I 的可数子集 J，使每个 $\mathbf{G}_n$ 形如 $\mathbf{H}_n\times \prod_{i\notin \mathbf{J}}\mathbf{X}_i$，其中 $\mathbf{H}_n\subset \prod_{i\in \mathbf{J}}\mathbf{X}_i.$]

b) 举出一个例子说明：若 I 不可数，则 X 未必是完全非贫的（习题 12）。[利用 § 2 的习题 1 与 23 b)。]

## 解答

**a)** 设所有因子非空（否则乘积的贝尔性质平凡）。给定稠密开集 $U_n$ 及非空开集 $O$，递归取非空基本柱集 $G_n$，使 $\overline{G_1}\subset O\cap U_1$、$\overline{G_{n+1}}\subset G_n\cap U_{n+1}$。具体地，在右边开集中先取非空基本柱集，再在每个受限制坐标选择闭包仍包含于原投影的开小球，并保留此前所有有限个被指定的坐标，将这些坐标的球直径也缩到 $\le1/n$。积拓扑与各因子的正则性保证可行。被指定过的坐标的并 $J$ 可数；对每个 $i\in J$，从其首次出现起，相应非空闭球型投影的闭包递减且直径趋零。由完备性它们有共同点。对 $i\notin J$ 随便选择坐标。所得点属于每个 $\bar G_n$，因而属于 $O\cap\bigcap_n U_n$。故乘积贝尔。

**b)** 既要因子完备度量，又要乘积有一个贫的非空闭子空间。取
\[
T=\mathbb R\times\mathbb R^{\mathbb R\setminus\mathbb Q},
\qquad
F=\{(x,(t_p)_p): |x-p|t_p=1\ \text{对每个 }p\in\mathbb R\setminus\mathbb Q\}.
\]
每个条件闭，故 $F$ 闭。由于方程对每个无理数 $p$ 都成立，$x$ 必有理，且 $t_p=1/|x-p|$。故第一投影把 $F$ 同胚映到 $\mathbb Q$（反向所有坐标在 $\mathbb Q$ 上连续）。所以 $F$ 在自身中贫，而 $T$ 是不可数个完备度量因子的乘积。

---
