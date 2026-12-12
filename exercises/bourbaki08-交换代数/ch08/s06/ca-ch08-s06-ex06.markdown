## 题面

**第 6 题**

设 $\rho: A \to B$ 为诺特环的单同态，使 $B$ 成为有限型 $A$-代数。设 $q$ 为 $B$ 中异于 $B$ 的素理想，并置 $p = \rho^{-1}(q)$。a) 证明使用上一习题的记号，有不等式

$$
(*) \quad \mathrm{ht} (\mathfrak {q}) + \mathrm{d} _ {\mathrm{A} / \mathfrak {p}} (\mathrm{B} / \mathfrak {q}) \leqslant \mathrm{ht} (\mathfrak {p}) + \mathrm{d} _ {\mathrm{A}} (\mathrm{B}).
$$

（可以对 $d_{A}(B)$ 使用归纳法。）

**b)** 证明若 A-代数 B 由 d 个元素生成且 $\mathrm{d}_{\mathbf{A}}(\mathbf{B}) = d$，则 (*) 中为等式。

**c)** 证明若 A 是整环，且对于每个 n，多项式环 A[T $_{1}$ , …, T $_{n}$ ] 都是串联环，则对于每个有限型整 A-代数 B 及 B 中异于 B 的每个素理想 q，(*) 中为等式。

## 解答

**a)** 一般环上按题面不成立。取 $A=k\times k$、$B=k[X]\times k$，结构映射逐分量。第二分量排除了任何一个 $A$-代数独立元（可把一条关系只放在该分量），故 $d_A(B)=0$。取第一分量素理想 $(X)$ 所对应的 $\mathfrak q$，则 $\operatorname{ht}\mathfrak q=1$、$\operatorname{ht}\mathfrak p=0$、剩余扩张超越次数是零。

若 $A,B$ 均为整环，题给式成立。写 $B=S/J$、$S=A[X_1,\ldots,X_N]$，$J$ 为素核且收缩为零，令 $Q$ 为 $\mathfrak q$ 的逆像。多项式环的高度公式（由平坦局部维数公式与域上多项式环的维数公式）给
$$
\operatorname{ht}Q=\operatorname{ht}\mathfrak p+N-d_{A/\mathfrak p}(B/\mathfrak q),\qquad
\operatorname{ht}J=N-d_A(B).
$$
连接两段素链给 $\operatorname{ht}\mathfrak q+\operatorname{ht}J\le\operatorname{ht}Q$，代入即可。一般环中用实际生成元数 $N$ 替代右端的 $d_A(B)$ 也成立，因为 $\operatorname{ht}\mathfrak q\le\operatorname{ht}Q$。

**b)** 取给定 $d$ 个生成元给 $B=S/J$，并另取 $d$ 个独立元 $y_i$，提升为 $u_i\in S$。证明 $J$ 为幂零理想，届时素链及素商都与 $S$ 一致，等号即多项式环公式。对每个极小素 $\mathfrak l$，局部化 $A$ 到非零 Artin 局部环 $D=A_{\mathfrak l}$，令 $K=\kappa(\mathfrak l)$，取非零底座元 $c\in D$。若 $\bar u_i$ 在 $K[X_1,\ldots,X_d]$ 内有多项式关系，提升关系再乘 $c$ 会在 $D[Y]$ 中给非零元，却映到 $B_{\mathfrak l}$ 的零，违背独立性。所以 $\bar u_i$ 独立。若 $J_D$ 含一个模极大理想后非零的多项式 $f$，则在 $K[X]$ 中有 $\bar f\,g=P(\bar u)$，其中 $P$ 是非零多项式：的确，对 $K[u]$ 的非零元全局部化后，$K[X]$ 成为 $K(u)$ 上的有限代数整域，故为域，可以把 $\bar f$ 的逆清分母。提升此式再乘 $c$，得 $0\ne cP(Y)$ 在 $D[Y]$ 到 $B_{\mathfrak l}$ 的核中，矛盾。因此 $J_D$ 模极大理想为零。对所有极小素成立说明 $J\subseteq\sqrt{0}$ 在 $S$ 中；$S$ Noether，故 $J$ 幂零。

**c)** 若 $A$ 为题设整环、$B$ 亦整且结构映射单射，沿用 a) 的表示。$S$ 串联且是整环，给 $\operatorname{ht}Q=\operatorname{ht}J+\operatorname{ht}(Q/J)$（在 $Q$ 处比较通过 $J$ 的饱和链）。代入 a) 的两个多项式环公式，得等号。

---
