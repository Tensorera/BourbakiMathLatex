## 题面

下面所有的 Banach 空间与所有的 Banach 代数都是复的。

设 X 为紧拓扑空间，R 为 X 上的分离等价关系，B 为 $\mathcal{C}(\mathrm{X})$ 的包含 $\mathrm{A}_{\mathrm{R}}$ 的闭子代数（习题 1 的记号）。若 $f \in \mathcal{C}(\mathrm{X})$ 在每个 R-类 $c$ 上与 B 的一个元素 $g_{c}$ 相一致，则 $f \in \mathrm{B}$。（设 $\varepsilon > 0$。存在 $\mathrm{V}_{c}$，即 $c$ 的一个饱和开邻域，使 $|f - g_{c}| \leqslant \varepsilon$ 在 $\mathrm{V}_{c}$ 上成立。设 $\mathrm{V}_{c_{1}}, \ldots, \mathrm{V}_{c_{n}}$ 为 X 的一个覆盖。设 $(u_{1}, \ldots, u_{n})$ 为从属于 $(\mathrm{V}_{c_{1}}, \ldots, \mathrm{V}_{c_{n}})$ 且由 $\mathrm{A}_{\mathrm{R}}$ 中的函数组成的单位分解。那么

$$
g = u _ {1} g _ {c _ {1}} + \dots + u _ {n} g _ {c _ {n}} \in \mathrm{B},
$$

且 $|f - g| \leqslant \varepsilon$。）

## 解答

令 $p:X\to Y=X/R$。$Y$ 紧 Hausdorff，所以 $p$ 闭。对每个类 $c$，开集 $U_c=\{x:|f(x)-g_c(x)|<\varepsilon\}$ 包含整个类；于是 $V_c=p^{-1}(Y\setminus p(X\setminus U_c))$ 是 $c$ 的饱和开邻域，且包含于 $U_c$。

选有限个 $V_{c_j}$ 覆盖 $X$，对其在 $Y$ 上的对应开覆盖取从属单位分割，再拉回得到 $u_j\in A_R$。因 $A_R\subset B$，有 $g=\sum_j u_j g_{c_j}\in B$。对每点，只有在相应 $V_{c_j}$ 内的非零权重，所以 $|f-g|\le\sum_j u_j|f-g_{c_j}|\le\varepsilon$。由 $B$ 一致范数闭，令 $\varepsilon\downarrow0$ 得 $f\in B$。

---
