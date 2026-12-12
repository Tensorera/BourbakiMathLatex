## 题面

**第 24 题**

在交换环 A 上，令 $\mathcal{T}_{m}(A)$~ 表示如下线性拓扑：其 0 的邻域基本系由有限个极大理想的幂的乘积（等于交）组成（参见第 13 节，命题 17）；若 A 中任意有限个理想 $\neq0$ 的交都是 $\neq0$，令 $\mathcal{T}_{u}(A)$ 表示如下线性拓扑：其 0 的邻域基本系由 A 的所有理想 $\neq\{0\}$ 组成。

**(a)** 证明 $\mathcal{T}_c(\mathbf{A})$（习题 23）比 $\mathcal{T}_m(\mathbf{A})$ 粗（注意 Artin 环的 Jacobson 根是幂零的）；给出 $\mathcal{T}_c(\mathbf{A}) \neq \mathcal{T}_m(\mathbf{A})$ 的例子（参见习题 22 (c)）。~* 若 A 是高度 1 的非离散赋值的环（第 VI 章），则 $\mathcal{T}_c(\mathbf{A}) = \mathcal{T}_m(\mathbf{A})$，而 $\mathcal{T}_u(\mathbf{A}) \neq \mathcal{T}_m(\mathbf{A})$。*

**(b)** 拓扑 $\mathcal{T}_m(A)$ 是 $A$ 上满足以下条件的最粗线性拓扑：$A$ 的极大理想都是闭的，且每个开理想的每个幂都是开理想（注意在 $A$ 上使极大理想 $m$ 闭的线性拓扑下，$m$ 必然是开的）。

**(c)** 若 A 是 Noether 环，则 $\mathcal{T}_{m}(\mathbf{A}) = \mathcal{T}_{c}(\mathbf{A})$（注意若 $m$ 是 A 的极大理想，则对每个整数 $\mathbf{A} / m^{k}$，$k \geqslant 1$ 是 Artin 环，并注意 $\mathfrak{m}^h / \mathfrak{m}^{h+1}$ 是必然具有有限长度的 (A/m)-模）。给出一个满足 $\mathcal{T}_{m}(\mathbf{A}) \neq \mathcal{T}_{u}(\mathbf{A})$ 的 Noether 局部环 A 的例子（考察域上多项式环的一个局部环）。

## 解答

**(a)** 若 $A/\mathfrak a$ Artin，其有限个极大理想的交，即 Jacobson 根，幂零。拉回，可知包含 $\mathfrak a$ 的有限个极大理想的某个共同幂的积包含于 $\mathfrak a$，故 $T_c$ 比 $T_m$ 粗。不同的例子为第 22 题 (c) 的无穷变量级数局部环：$\mathfrak m^2$ 是 $T_m$-开理想，却不能含有任何 Artin 商对应的理想，否则 $A/\mathfrak m^2$ 会 Artin，但 $\mathfrak m/\mathfrak m^2$ 中所有变量的类线性独立且是无穷维剩余域向量空间。

非离散秩一赋值环中 $\mathfrak m^2=\mathfrak m$，所以 $T_m$ 以 $\mathfrak m$ 为最小零邻域；第 23 题 (b) 已证其唯一非零 Artin 商是剩余域，故 $T_c=T_m$。某个正值的主理想非零且严格小于 $\mathfrak m$（取更小正值元素），给出 $T_u$ 与 $T_m$ 不同。

**(b)** 在任何使极大理想 $\mathfrak m$ 闭的线性拓扑中，可取零邻域开理想 $U$ 使 $(1+U)\cap\mathfrak m=\varnothing$。由极大性，$U$ 必包含于 $\mathfrak m$，故后者开。若开理想的幂又都开，则有限个极大理想幂的交全开，因此该拓扑至少和 $T_m$ 一样细。而 $T_m$ 自身使极大理想开闭，每个开理想含有某个基乘积，其 $r$ 次幂仍包含该基乘积的 $r$ 次幂，故也开。这给出最粗性。

**(c)** 若 $A$ Noether，则 $\mathfrak m^h/\mathfrak m^{h+1}$ 是有限维 $A/\mathfrak m$ 向量空间，故 $A/\mathfrak m^k$ 有限长度；有限个不同极大理想幂可用中国剩余定理取积，仍为 Artin 商。所以 $T_m$ 比 $T_c$ 粗，与 (a) 合为等号。取局部整环 $k[X,Y]_{(X,Y)}$，非零理想 $(X)$ 是 $T_u$-开，但不含任何 $(X,Y)^n$，因为其中有 $Y^n$，故不 $T_m$-开。

---
