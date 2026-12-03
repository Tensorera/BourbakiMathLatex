## 题面

下面所有的 Banach 空间与所有的 Banach 代数都是复的。

设 X 为紧拓扑空间，且对每个 $x \in X$，设 $A_{x}$ 为交换幺 Banach 代数，用 $e_{x}$ 表示其单位元。我们假设 $\|e_{x}\| = 1$。设 B 为诸 $A_{x}$（$x \in X$）的乘积 Banach 代数。设 C 为 B 的具有下列性质的 Banach 子代数：

**(i)** $e = (e_x)_{x \in \mathbf{X}} \in \mathbf{C};$

**(ii)** 若 $a = (a_x) \in \mathrm{C}$ 且 $f \in \mathcal{C}(\mathrm{X})$，则函数 $fa: x \mapsto f(x)a_x$ 是 $\mathrm{C}$ 的一个元素；

**(iii)** 对每个 $a = (a_x) \in \mathrm{C}$，函数 $x \mapsto \|a_x\|$ 是上半连续的。

设 $\widehat{\mathbf{X}}$ 为诸 $\mathsf{X}(\mathsf{A}_x)$ 的不交并。对每个 $x_0 \in \mathbf{X}$ 与每个 $\chi \in \mathsf{X}(\mathsf{A}_{x_0})$，设 $\varphi(\chi)$ 为由 $\varphi(\chi)((a_x)_{x \in \mathbf{X}}) = \chi(a_{x_0})$ 定义的 C 的特征标。 证明 $\varphi$ 给出从 $\widehat{\mathbf{X}}$ 到 $\mathsf{X}(\mathbf{C})$ 上的一个双射。（设 $\xi \in \mathsf{X}(\mathbf{C})$。由于 $\mathcal{C}(\mathbf{X})$ 可等同于 C 的一个闭子代数，$\xi$ 定义了 $\mathcal{C}(\mathbf{X})$ 的一个特征标，于是存在 $x_0 \in \mathbf{X}$。设 $a = (a_x) \in \mathbf{C}$ 与 $b = (b_x) \in \mathbf{C}$，满足 $a_{x_0} = b_{x_0}$；设 $\varepsilon > 0$；$\|a_x - b_x\| < \varepsilon$ 在 $x_0$ 的某邻域 U 上成立；设 $f \in \mathcal{C}(\mathbf{X})$ 满足 $0 \leqslant f \leqslant 1$，在 $x_0$ 处等于 1 且在 U 外等于 0；我们有 $\|fa - fb\| \leqslant \varepsilon$，从而 $|\xi(fa - fb)| \leqslant \varepsilon$，从而 $|\xi(a) - \xi(b)| \leqslant \varepsilon$，从而 $\xi(a) = \xi(b)$。由此推出存在 $\chi \in \mathsf{X}(\mathsf{A}_{x_0})$ 使 $\xi = \varphi(\chi)$。

## 解答

原条件只能决定每个纤维的实际评价像，未要求评价满射到题给的 $A_x$。例如 $X$ 只有一点、$A_x=\mathbb C^2$、$C$ 为对角常数组成的子代数，(i)–(iii) 都满足，但两个纤维特征在 $C$ 上相同，故题给映射非单射。甚至满射也可能失败：仍取单点空间，令 $A_x=C(\mathbf T)$，而 $C$ 为圆盘代数到圆周的限制。纤维特征为圆周评价，但 $C$ 的开盘评价不能由纤维特征得到。

正确的纤维为 $D_x=\overline{\{a_x:a\in C\}}^{\,A_x}$。我们证明 $\bigsqcup_xX(D_x)\to X(C)$ 双射；若每个评价 $C\to A_x$ 范数稠密，便是所求。给 $\xi\in X(C)$，由 (i)、(ii) 将 $C(X)$ 嵌入 $C$ 为 $f\mapsto fe$。限制 $\xi$ 是在某点 $x_0$ 的评价。对任意 $a\in C$ 和 $\varepsilon>0$，由 (iii) 选 $x_0$ 的邻域 $U$，在其中 $\|a_x\|\le\|a_{x_0}\|+\varepsilon$。取 $0\le f\le1$、$f(x_0)=1$、支撑于 $U$，则
$$
|\xi(a)|=|\xi(fa)|\le\|fa\|\le\|a_{x_0}\|+\varepsilon.
$$
因此 $\xi$ 消去评价的核，且定义的纤维特征按纤维范数有界，唯一延拓至 $D_{x_0}$。反过来每个这样的纤维特征经评价给出 $C$ 的特征；不同纤维可由 $fe$ 区分，同一纤维中的不同特征由评价像稠密性区分。

---
