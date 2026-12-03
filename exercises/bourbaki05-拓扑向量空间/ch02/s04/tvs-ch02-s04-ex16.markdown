## 题面

**a)** 设 E 是带可数基的向量空间。证明：E 上最细局部凸拓扑是 E 上在 E 的每个有限维子空间上诱导出典范拓扑的拓扑（无论是否与 E 的向量空间结构相容）中的最细者。

**b)** 设 $E_{0}$ 是一个无穷维 Banach 空间。设 E 是 $E_{0}$ 与 $\mathbf{R}^{(\mathbf{N})}$ 的直和向量空间，$E_{p}$ 是 E 的子空间，即 $E_{0}$ 与 $R^{p}$ 的直和（等同于 $\mathbf{R}^{(\mathbf{N})}$ 前 p 个因子之积；我们给 $E_{p}$ 赋以其诸因子拓扑的乘积拓扑，使 $E_{p}$ 的拓扑由 $E_{p+1}$ 的拓扑诱导）。证明：在 E 上，诸 $E_{p}$ 的拓扑的归纳极限拓扑并不是 E 上在每个 $E_{p}$ 上诱导出粗于 $E_{p}$ 之拓扑的拓扑（无论是否与 E 的向量空间结构相容）中的最细者。可如下进行：

$\alpha)$ 设 $q$ 是 $\mathbf{E}_0$ 上一个范数，它定义一个严格粗于 $\mathbf{E}_0$ 之拓扑的拓扑（II, 第 74 页, 习题 5）。对每个 $\varepsilon > 0$，定义一个映射 $f_{\varepsilon}$（$\mathbf{E}_0$ 到 $\mathbf{R}_+$ 中的）如下：$f_{\varepsilon}(x) = \sup(q(x), \varepsilon - \| x \|)$。证明：$f_{\varepsilon}$ 连续且 $>0$（在 $\mathbf{E}_0$ 中），并且

$$
\inf_{\| x \| = \varepsilon} f_{\varepsilon}(x) = 0 .
$$

$\beta)$ 设 $U$ 是 $E$ 中由诸 $(x, (t_n))$（满足 $t_n < f_{1/n}(x)$，对一切 $n$）所成的子集。证明：$U \cap E_p$ 在 $E_p$ 中对一切 $p$ 是开的。

$\gamma)$ 证明：若 $\mathrm{V} \subset \mathrm{U}$ 是吸收凸集，则 $\mathrm{V} \cap \mathrm{E}_0$ 不能包含 $\mathrm{E}_0$ 中任何以 0 为中心的球。

## 解答

---
