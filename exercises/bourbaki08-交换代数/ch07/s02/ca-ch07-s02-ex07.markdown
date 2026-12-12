## 题面

**第 7 题**

设 A 为 Noether 整环。证明下列性质彼此等价：

$(\alpha)$ A 是 Dedekind 整环。

(β) 对 A 的每个极大理想 m，不存在异于 m 和 $m^{2}$ 的理想 a，使 $m^{2} \subset a \subset m$。

$(\gamma)$ 对每个极大理想 $\mathfrak{m}$（属于 $\mathbf{A}$），关于 $\mathfrak{m}$ 的准素理想按包含关系全序。

(δ) 对 A 的每个极大理想 m，关于 m 的每个准素理想都是素理想的乘积。

（证明性质 $(\gamma)$ 和 $(\delta)$ 各自蕴含 $(\beta)$；然后证明 $(\beta)$ 蕴含 $A_{m}$ 是域或离散赋值环（参见第六章 § 3 第 5 节命题 9）。）

举出一个满足性质 $(\beta)$、$(\gamma)$ 和 $(\delta)$ 但不是赋值环的局部整环的例子（参见第六章 § 3 习题 7）。

## 解答

Dedekind 环中每个非零 $\mathfrak m$-准素理想都是 $\mathfrak m$ 的幂，因此 $(\alpha)$ 蕴含其余条件；域情形也直接成立。对一般极大理想 $\mathfrak m$，位于 $\mathfrak m^2$ 与 $\mathfrak m$ 之间的理想对应于 $A/\mathfrak m$-空间 $\mathfrak m/\mathfrak m^2$ 的子空间，且各真理想在该区间中都以 $\mathfrak m$ 为根、是 $\mathfrak m$-准素的（商环局部，极大理想平方为零）。因此若该空间维数至少二，它的两条不同直线给出不可比的准素理想，违背 $(\gamma)$，故 $(\gamma)\Rightarrow(\beta)$。另一方面若这样一个理想是素理想的乘积，每个因子都包含其根 $\mathfrak m$，故所有因子只能是 $\mathfrak m$，无法有严格的中间项。这给 $(\delta)\Rightarrow(\beta)$。

由 $(\beta)$ 得 $\dim_{A/\mathfrak m}\mathfrak m/\mathfrak m^2\le1$。局部化并用 Nakayama 引理，Noether 局部整环 $A_{\mathfrak m}$ 的极大理想由至多一个元生成。它因此为域或离散赋值环（在非零主极大理想情形用 Krull 交定理取每个非零元可提出的最大幂）。由局部判据得 $A$ 是 Dedekind 环。

给一个非 Noether 的反例。取 $D=k[x]_{(x)}$、$F=k(x,z)$，令
$$
A=D+tF[[t]]\subset F[[t]] .
$$
这是局部整环，极大理想 $\mathfrak m=xD+tF[[t]]=xA$，因为 $x$ 在系数域 $F$ 内可逆，且常数项是 $D$ 单位的元素可在 $A$ 里求逆。对所有 $n\ge1$，$A/\mathfrak m^n\simeq D/x^nD$（$tF[[t]]\subset x^nA$）。任一 $\mathfrak m$-准素理想因 $x$ 属于其根而包含某个 $\mathfrak m^n$，所以它由此商的理想列表可知也是 $\mathfrak m$ 的幂。这同时给出 $(\beta),(\gamma),(\delta)$。但分式域含 $F$，其中 $z$ 和 $z^{-1}$ 都不在 $A$，故 $A$ 不是赋值环。

---
