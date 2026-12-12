## 题面

**第 5 题**

设 $\mathrm{A}$ 为 Noether 环，M 为一个非零的有限生成 A-模，J 为 $\mathrm{A}$ 的理想，$\mathbf{x} = (x_1, \ldots, x_n)$ 为 J 的一个生成组。证明有 $\mathrm{H}^i(\mathbf{x}, \mathrm{M}) \neq 0$ （对 $\operatorname{prof}_{\mathrm{A}}(\mathrm{J}; \mathrm{M}) \leqslant i \leqslant n$ ）（化为局部情形，并利用 A, X, 第 157 页，推论 2）。

## 解答

若题设范围非空，令 $d=\operatorname{prof}_A(J;M)$ 并取 $H^d(\mathbf x,M)$ 支撑中的极大理想。Koszul 同调被 $J$ 杀掉，所以局部化后所有 $x_i$ 均在极大理想，且最低次数仍为 $d$。在局部环中按生成组长度归纳。加入最后一个生成元时，映射锥的长正合列给
$$
0\to H^{i-1}(\mathbf x',M)/x_nH^{i-1}(\mathbf x',M)
\to H^i(\mathbf x,M)\to
(0:_{H^i(\mathbf x',M)}x_n)\to0.
$$
若前一组的非零范围是 $d'\le i\le n-1$，各模有限生成，故由 Nakayama 得新组在 $d'+1\le i\le n$ 全非零，在 $i<d'$ 全为零，只可能在 $d'$ 多出一项。空生成组的上同调只有 $M$ 在次数零，故归纳给新区间无缺项。

---
