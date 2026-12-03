## 题面

设 E 是维数为 n 的自由 A-模。 对从 $\bigwedge(\mathbf{M})$ 到一个 A-模 G 中的每个 A-线性映射 v，我们可以写成 $v = \sum_{p=0}^{n} v_{p}$ ，其中 $v_{p}$ 是 v 在 $\bigwedge^{p}(\mathbf{M})$ 上的限制；然后我们设 $\eta v = \sum_{p=0}^{n} (-1)^{p} v_{p}$ ，使得 $\eta^{2} v = v$ 。设 u 是从 M 到其对偶 $M^{*}$ 上的一个同构，并设 $\Delta$ 是 u 关于 M 的一组基 $(e_{i})$ 及 $M^{*}$ 的对偶基的矩阵的行列式（该行列式不依赖于 M 的基的选取）。若 $\phi$ 是从 $\bigwedge(\mathbf{M})$ 到 $\bigwedge(\mathbf{M}^{*})$ 上的、由 $e = e_{1} \wedge e_{2} \wedge \cdots \wedge e_{n}$ 出发定义的同构，证明公式

$$
\eta^ {n + 1} \Delta \phi = \bigwedge (t u) \circ \phi^ {- 1} \circ \bigwedge (u).
$$

## 解答

题面说 $\Delta$ 不依赖于基，一般不成立。若换基矩阵为 $P$，$u:M\to M^*$ 的矩阵由 $U$ 变成 $P^tUP$，故其行列式变为 $(\det P)^2\Delta$。以下固定所给基，并直接按正文（78）核对符号。

令 $s_j=(-1)^{j(j-1)/2}$。记 $\kappa_p(e_J)=\rho_{J,J^c}e_{J^c}^*$，$\kappa_p'$ 为对偶模的同一取补。正文公式给出 $\phi_p=s_ns_p\kappa_p$、$(\phi^{-1})_p=s_p\kappa'_p$。外积配对的自然性给出
$$
\bigwedge^{n-p}({}^t u)\,\kappa'_p\,\bigwedge^p(u)
=\Delta\kappa_p,
$$
因为把两个楔向量都经 $u$ 映射后，它们的顶次积关于对偶顶基的系数为原系数乘以 $\Delta$。所以题式右端在次数 $p$ 上等于 $s_n\Delta\phi_p$。该符号一般与 $\eta^{n+1}$ 不同。例如 $n=2,A=\mathbb Q$，令 $u(e_i)=e_i^*$，取 $p=0$。左端将 $1$ 映为 $-e_1^*\wedge e_2^*$，右端却为 $e_1^*\wedge e_2^*$。因此按正文的规范，正确的等式用整体符号 $s_n$ 代替 $\eta^{n+1}$。

---
