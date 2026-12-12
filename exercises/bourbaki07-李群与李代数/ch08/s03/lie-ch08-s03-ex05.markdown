## 题面

**第 5 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $\mathfrak{m}$ 是半单李代数 $\mathfrak{a}$ 的一个抛物子代数。

**a)** 设 p 是 m 的子代数。证明 p 是 a 的抛物子代数当且仅当 p 包含 m 的根基 r，且 p/r 是半单代数 m/r 的抛物子代数。

**b)** 若 $m'$ 是 a 的一个抛物子代数，则 $m \cap m'$ 的每个嘉当子代数都是 a 的嘉当子代数。（归约到分裂情形，并将命题 10 应用于包含在 m 和 $m'$ 中的 Borel 子代数。）

## 解答

**a)** 可在代数闭包检验抛物性和根基包含，且特征零时根基及半单商与扩标量相容。若 $\mathfrak p$ 抛物，取其内的 Borel 与 Cartan。相对于它们，$\mathfrak m$ 与 $\mathfrak p$ 是标准抛物，分别对应简单根子集 $X$ 与 $Y\subset X$。$\mathfrak m$ 的根基由 Levi 中心和幂零根基组成，二者都在 $\mathfrak p$ 内；$\mathfrak p/\mathfrak r$ 正是半单 Levi 根系 $X$ 中由 $Y$ 给出的抛物。反向若 $\mathfrak p$ 含 $\mathfrak r$ 且商抛物，在商中选一 Borel。其在 $\mathfrak m$ 中原像是全代数的一 Borel（Levi 的 Borel 加上 $\mathfrak m$ 的正向幂零根基），故 $\mathfrak p$ 抛物。

**b)** 扩到代数闭域，在两抛物内各选 Borel。命题 10 给其中公共 Cartan $\mathfrak h_0$，已在交内。为说明交的所有 Cartan 都仍为大代数的 Cartan，可取伴随代数群中两抛物群之交的单位分支 $J$；其李代数就是 $\mathfrak i=\mathfrak m\cap\mathfrak m'$（特征零）。对 $\mathfrak i$ 的任一 Cartan $\mathfrak t$，在其中取 $\mathfrak i$ 的正则元 $x$；Fitting 分解给 $[\mathfrak i,x]+\mathfrak t=\mathfrak i$。因此 $J\times\mathfrak t_{\rm reg}\to\mathfrak i,\ (g,y)\mapsto\operatorname{Ad}(g)y$ 在 $(1,x)$ 微分满射，像含非空开集。对 $\mathfrak h_0$ 做同样论证，并只用大代数的正则元，所得开集与前一开集相交。交点的 $\mathfrak i$-零 Fitting 部分必须同时为所对应的两 Cartan 共轭，故 $\mathfrak t$ 由一个 $J$ 元共轭到 $\mathfrak h_0$。因此它是大代数的 Cartan。Cartan 性在扩标量前后等价，故结论下降。

---
