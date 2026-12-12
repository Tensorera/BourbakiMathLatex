## 题面

**第 1 题**

取 G 为群 $\mathbf{U}(n,\mathbf{C})$，T 为由对角矩阵组成的子群；对 T 中的 $t = \text{diag}(t_1, \ldots, t_n)$ 与 $1 \leq i \leq n$，置 $\varepsilon_i(t) = t_i$。用 $\sigma$ 表示 G 在 $C^n$ 上的恒等表示。

**a)** 群 X(T) 有基 $\varepsilon_{1},\ldots,\varepsilon_{n}$；证明 $\mathbf{Z}[\mathrm{X}(\mathrm{T})]^{\mathrm{W}}$ 的每个元素都具有形状 $e^{k(\varepsilon_{1}+\cdots+\varepsilon_{n})}\mathrm{P}(e^{\varepsilon_{1}},\ldots,e^{\varepsilon_{n}})$，其中 k 是一个相对整数，P 是 n 个变量的、系数为整数的对称多项式。

**b)** 证明表示 $\Lambda^r\sigma$（$1 \leq r \leq n$）都是不可约的。

**c)** 证明同态 $u: \mathbf{Z}[X_1, X_2, \ldots, X_n][X_n^{-1}] \to \mathrm{R}(\mathrm{G})$（满足 $u(X_i) = [\Lambda^i \sigma]$）是一个同构。

## 解答

**a)** 写 $z_i=e^{\varepsilon_i}$。各坐标圆的基本字符给 $X(T)=\bigoplus\mathbf Z\varepsilon_i$，Weyl 群置换坐标。乘足够大的 $(z_1\cdots z_n)^m$ 清除负次数，所得为普通对称整多项式，故有题述形式。

**b)** 复化的 Lie 代数为 $\mathfrak{gl}_n$，$\bigwedge^r$ 标准模唯一最高权为 $\varepsilon_1+\cdots+\varepsilon_r$，最高向量 $e_1\wedge\cdots\wedge e_r$；按指数矩阵可把该向量生成到所有外幂基向量，所以该模简单。紧群连通，群不变子空间也是 Lie 不变子空间。

**c)** 这些角色为 $z_i$ 的基本对称多项式 $s_r$，最后一项是行列式字符且可逆。a) 和整系数对称多项式基本定理给不变 Laurent 环为 $\mathbf Z[s_1,\ldots,s_n,s_n^{-1}]$，由 Weyl 角色限制同构得答案。

---
