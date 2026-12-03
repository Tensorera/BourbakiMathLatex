## 题面

设 $\varrho$ 为 G 在希尔伯特空间 E 中的不可约酉表示，$\pi$ 为 G 在 F 中的酉表示。设 $x \in E$ 为范数 1 的向量。假设 $\varrho \leqslant \pi$ （参见习题 11）。

我们用 $A \subset \mathcal{C}(G)$ 表示 $\pi$ 的规范化的对角矩阵系数所成的集合，用 $\widetilde{A}$ 表示 A 在 $L^{\infty}(G)$ 中关于弱拓扑的闭凸包。

设 $x \in E$ 为范数 1 的向量，$f: g \mapsto \langle x \mid \varrho(g)x \rangle$ 为相伴的对角矩阵系数。

**a)** 集合 $\widetilde{\mathrm{A}}$ 是 $\mathrm{L}^{\infty}(\mathrm{G})$ 中的一个紧凸集，而 $f$ 是 $\widetilde{\mathrm{A}}$ 的一个极点。

**b)** 函数 f 属于 A 在 $\widetilde{A}$ 中关于弱拓扑的闭包。

**c)** 函数 f 属于 A 在赋予紧收敛拓扑的 $\mathcal{C}(G)$ 中的闭包。

**d)** G 在 C 中的平凡表示弱包含于 $\pi$ ，当且仅当对 G 的每个紧子集 C 与每个实数 $\varepsilon > 0$ ，存在范数为 1 的 $x \in F$ ，使得

$$
\sup _ {g \in \mathrm{C}} \| \pi (g) x - x \| <   \varepsilon .
$$

## 解答

**(a)** $A$ 由归一化正定函数组成，均在 $L^\infty$ 单位球中。由 Banach–Alaoglu，弱星闭凸包 $\widetilde A$ 紧而凸。正文的弱闭性定理说明 $\operatorname{Pos}_{\le1}(G)$ 在此拓扑闭（也可用卷积平方的正性把弱极限重建为连续正定函数），故 $\widetilde A$ 包含在其中。弱包含给 $f$ 的紧收敛逼近，由于逼近和式在单位元的值趋于 $1$，可将其归一化为 $A$ 的凸组合，故 $f\in\widetilde A$。

$f$ 是 $\operatorname{Pos}_{\le1}(G)$ 中的极点。若 $f=t f_1+(1-t)f_2$（$0<t<1$），在单位元处得 $f_1(1)=f_2(1)=1$。以 $f_1$ 的 Gram 型在 $f$ 的循环轨道线性包上定义一个正半双线性型。由 $t f_1\le_{\rm pd}f$，它由一个有界正算子 $T$ 表示。因为该型对同幅左平移不变，$T$ 与 $\varrho$ 交换；而 $x\ne0$ 在不可约表示中循环。Schur 引理使 $T$ 成为标量，归一化使该标量为 $1$，故 $f_1=f$，也有 $f_2=f$。于是 $f$ 在 $\widetilde A$ 中亦为极点。

**(b)** Milman 的极点定理说明：紧凸集若是某子集的闭凸包，则其每个极点都属于该子集的闭包。应用于 $\widetilde A$ 即得。

**(c)** $A$ 与 $f$ 均属于 $\operatorname{Pos}_1(G)$。正文 Raikov 定理给该归一化集合上弱星拓扑与紧收敛拓扑相同，故 (b) 的逼近也在紧收敛拓扑成立。

**(d)** 平凡表示不可约，故若它弱包含于 $\pi$，由 (c) 存在 $\pi$ 的单位向量系数在任意指定紧集上一致逼近 $1$。而
$$
\|\pi(g)x-x\|^2=2-2\operatorname{Re}\langle x,\pi(g)x\rangle .
$$
故可得到所给不等式。反过来此不等式通过 Cauchy–Schwarz 直接给单位向量系数在各紧集上逼近 $1$，当然也满足弱包含的定义。

---
