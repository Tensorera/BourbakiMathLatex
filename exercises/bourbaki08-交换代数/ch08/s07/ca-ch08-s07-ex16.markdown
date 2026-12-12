## 题面

**第 16 题**

设 A 为诺特局部环，$x = (x_1, \ldots, x_d)$ 为由 A 的极大相交序列生成的理想。证明有不等式 $e_x(A) \leqslant \text{long}(A/x)$，且等号成立只能在同态 $(A/x)[T_1, \ldots, T_d] \xrightarrow{\varphi} \text{gr}_x(A)$ 为同构时成立；该同态由 $\varphi(T_i) = \xi_i$ 定义，其中 $\xi_i$ 是 $x_i$ 模 $x^2$ 的类（这意味着 $(x_1, \ldots, x_d)$ 是完全相交的）。

## 解答

记 $D=A/\mathbf x$，它为 Artin 局部环。映射 $D[\mathbf T]\to\operatorname{gr}_{\mathbf x}A$ 总是满射，各 $\xi_i$ 生成正次分量。源 Hilbert 级数为 $\ell(D)/(1-T)^d$，靶由 Hilbert–Samuel 定理也为 $d$ 维且最高归一系数为 $e_{\mathbf x}(A)$。故不等式直接来自各度长度的比较。

若核 $J$ 非零，它为满维模。事实上令 $\mathfrak n$ 为 $D$ 的极大理想；$D[\mathbf T]$ 的唯一极小素为 $\mathfrak nD[\mathbf T]$。任何不属于它的多项式的剩余在域上的多项式环非零，因而在 $\mathfrak n$ 进滤链的每个分次层（有限个自由的域上多项式模）作用单射；由过滤有限，则在 $D[\mathbf T]$ 上也是非零因子。故非零理想 $J$ 在该极小素处局部化非零，维数为 $d$，其同维最高系数正。所以同维 additivity 给 $e_{\mathbf x}(A)<\ell D$。反过来 $J=0$ 显然等号成立。分次多项式同构是完全割序列的相伴分次判据（或用 Cohen–Macaulay 正则序列的 Koszul 判据），得题末结论。

---
