## 题面

设 G 为局部紧群，μ 为 G 上的左 Haar 测度，k 为满足 ≥1 的整数，A 为可积集。证明，对每个 ε > 0，存在 G 中 e 的一个邻域 U，具有如下性质：对于 U 中含有 k 个元素的每个有限子集 S，满足 sS ⊂ A 的 s ∈ G 所成的集合的测度至少为 (1 - ε)μ(A)。（化归到 A 为紧集的情形，并取 U 使得

$$
\mu (\mathrm{AU}) \leqslant \left(1 - \frac {\varepsilon}{k - 1}\right) \mu (\mathrm{A}).
$$

对 G 的每个有限子集 H，置 $p(\mathrm{H}) = \operatorname{Card}(\mathrm{H})$，并置 $q(\mathrm{H}) = 1$（当 $\mathrm{H} \neq \emptyset$ 时），以及 $q(\mathrm{H}) = 0$（当 $\mathrm{H} = \emptyset$ 时）；通过计算积分

$$
\int_ {\mathbf {G}} p (\mathrm{A} \cap s \mathrm{S}) d s \quad \text { and } \quad \int_ {\mathbf {G}} q (\mathrm{A} \cap s \mathrm{S}) d s  ,
$$

证明：若 $h \leqslant k$，令 $\mathbf{M}_h$ 为 $s \in G$ 中满足 $\operatorname{Card}(\mathbf{A} \cap s\mathbf{S}) = h$ 的元素所成的集合，则

$$
\sum_ {h = 1} ^ {k} h \mu (\mathrm{M} _ {h}) = k \cdot \mu (\mathrm{A}) \quad \text { and } \quad \sum_ {h = 1} ^ {k} \mu (\mathrm{M} _ {h}) \leqslant \mu (\mathrm{AU}).
$$

由此推出 $\sum_{h=1}^{k-1} h\mu(M_h) \leqslant k\varepsilon \cdot \mu(A)$。

## 解答

令 $m=\mu(A)$。若 $m=0$ 或 $\varepsilon\ge1$，下界非正，结论直接成立。否则右平移满足
\[
\mu(A\triangle At^{-1})\longrightarrow0\quad(t\to e).
\]
对紧 $A$，先取稍大测度的开邻域 $O$；$t$ 小时 $At^{-1}\subset O$，而 $\mu(At^{-1})=\Delta_G(t)^{-1}\mu(A)\to\mu(A)$，故对称差趋零。一般可积 $A$ 从内由紧集逼近，且右平移对其误差乘 $\Delta_G(t)^{-1}$，此因子在单位元附近有界，便得到同样的结论。

于是取 $U$，使 $t\in U$ 时 $\mu(A\setminus At^{-1})\le\varepsilon m/k$。若 $S=\{t_1,\ldots,t_k\}\subset U$，条件 $sS\subset A$ 等价于 $s\in\bigcap_iAt_i^{-1}$，其测度至少为
\[
\mu(A)-\sum_i\mu(A\setminus At_i^{-1})\ge(1-\varepsilon)m .
\]

题面提示的 $\mu(AU)\le(1-\varepsilon/(k-1))\mu(A)$ 不可能对 $m>0$、$k>1$ 成立，因为 $e\in U$；符号应为加号。并且计数的准确恒等式是 $\sum_{h=1}^k h\,\mu(M_h)=m\sum_{t\in S}\Delta_G(t)^{-1}$，因为每项贡献 $\mu(At^{-1})$，在幺模时才等于 $km$。若 $U$ 对称，仍有 $\sum_{h=1}^k\mu(M_h)\le\mu(AU)$。例如幺模且 $A$ 紧时，结合修正的加号界，利用 $h\le(k-1)(k-h)$（$h<k$）即可得到提示的最后估计。主结论的上述证明不需幺模，也包括 $k=1$。

---
