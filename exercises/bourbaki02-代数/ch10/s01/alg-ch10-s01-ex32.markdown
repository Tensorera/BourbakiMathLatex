## 题面

a) 我们保留习题 30 的假设；进一步假设 A 包含一个域 $k_0$ 使得 $k$ 是有限维的 $k_0$ -向量空间。证明 A-模 $l = \varinjlim_{n} \operatorname{Hom}_{k_0}(A/m^n, k_0)$

是 A 的对偶化模。

b) 设 $k$ 为特征为零的域，B 为形式幂级数环 $k[[\mathrm{T}_{1}, \ldots, \mathrm{T}_{n}]]$ 。我们赋予群 $\mathbf{I} = k[\mathrm{X}_{1}, \ldots, \mathrm{X}_{n}]$ 一个 B-模结构，通过设定 $\mathrm{T}_{i} \cdot \mathbf{P} = \partial \mathbf{P} / \partial \mathbf{X}_{i}$ 对所有 $\mathbf{P} \in k[\mathrm{X}_{1}, \ldots, \mathrm{X}_{n}]$ 。证明 I 是 $k$ 的一个内射包络。

## 解答

a) $\operatorname{Hom}_{k_0}(A,k_0)$ 由共诱导内射。给它作用 $(a f)(b)=f(ba)$，其被 $\mathfrak m^n$ 消去的部分恰是 $\operatorname{Hom}_{k_0}(A/\mathfrak m^n,k_0)$。递增并正是题中极限，并由习题 29(b) 内射。它的 $\mathfrak m$-底座是 $\operatorname{Hom}_{k_0}(k,k_0)$，在 $k$ 上维数一（$k/k_0$ 有限）。由习题 30 得所求。

b) $B$ 的正规幂级数在多项式上可用各 $T_i\mapsto\partial/\partial X_i$ 作用，因为每个多项式被高次导数消去，逐个元素只需有限项。把多项式 $P$ 送到线性型 $\ell_P(f)=(f(\partial)P)(0)$。它对足够高的极大理想幂为零，且 $B$-线性（两个微分算子的代入复合与乘法相容）。单项式 $X^\nu$ 送到 $\nu!$ 乘提取 $T^\nu$ 系数的线性型，特征零保证比例可逆。故此映射把多项式模同构到 a) 中 $k_0=k$ 的极限，也就是 $k$ 的内射包络。

---
