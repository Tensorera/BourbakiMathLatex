## 题面

\* 设 K 是 $\mathbf{R}^2$ 的紧子集。对每个实数 $y$，用 $\delta_1(\mathbf{K}, y)$[相应地，$\delta_2(\mathbf{K}, y)$]表示 $\mathbf{K} \cap ([0, +\infty [\times \{y\})]$[相应地，$\mathbf{K} \cap (]-\infty, 0] \times \{y\})$]的直径。试证函数 $y \to \delta_1(\mathbf{K}, y)$ 与 $y \to \delta_2(\mathbf{K}, y)$ 都是上半连续的。设 $\varphi$ 是 $[0, +\infty]$ 到自身的递增连续映射，满足 $\varphi(0) = 1$ 与 $\varphi(+\infty) = 2$，并令

$$
\psi (\mathbf {K}, y) = \varphi (\delta_ {1} (\mathbf {K}, y) \delta_ {2} (\mathbf {K}, y)) \quad \text { and } \quad f (\mathbf {K}) = \int_ {\mathrm{pr} _ {2} (\mathbf {K})} \psi (\mathbf {K}, y) d y.
$$

试证 $f$ 满足条件 $(\mathbf{CA}_{\mathbf{I}})$ 与 $(\mathbf{CA}_{\mathbf{III}})$，且有 $f(\mathbf{K} \cup \mathbf{K}') \leqslant f(\mathbf{K}) + f(\mathbf{K}')$，对紧子集 $\mathbf{K}, \mathbf{K}'$（$\mathbf{R}^2$ 中的）的每一对成立。但若 $\mathbf{A}$ 是由 $x \geqslant 0$ 与 $0 \leqslant y \leqslant 1$ 定义的闭集，试证 $f_*(\mathbf{A}) = 1$ 且 $f^*(\mathbf{A}) = 2$。

## 解答

空集直径取零。若对 $y_j\to y$ 有 $\delta_i(K,y_j)\ge a>0$，则在相应闭半平面内的每个截面取实现直径的两点。由 $K$ 紧，抽取收敛子序列，极限仍在相应半平面的 $y$ 截面中，且距离 $\ge a$。因此 $\{\delta_i(K,\cdot)\ge a\}$ 闭，两函数上半连续。乘积非负且有界，上半连续性与 $\varphi$ 递增连续给出 $\psi$ 至少 Borel 可测。

若 $K\subset K'$，截面直径及积分范围皆增大，因 integrand 非负，得 $(\mathrm{CA}_{\mathrm I})$。若 $K_n$ 递减，记 $K=\bigcap_nK_n$。对每个 $y$，紧截面递减，若每级非空，有限交性质给出交非空，且直径递减到交的直径（取实现直径的点对再抽取极限）。若交空，某一级已空。故 $\delta_i$ 与投影指示函数逐点递减到 $K$ 的相应函数。积分函数由 $2\mathbf 1_{\operatorname{pr}_2(K_1)}$ 控制，故由有界支配收敛，$f(K_n)\downarrow f(K)$。

若 $y$ 只在 $K,K'$ 之一的投影中，并集的积分函数在该点等于该项；若两个投影都含 $y$，并集的积分函数 $\le2$，而各原函数 $\ge1$。逐点相加比较后积分，得次可加性。

对题给闭集 $A=[0,\infty[\times[0,1]$，任一紧子集的左侧截面直径为零，故 $f(K)$ 就是其第二投影的长度 $\le1$；竖线段 $\{0\}\times[0,1]$ 取到 $1$。于是 $f_*(A)=1$。任一开集 $U\supset A$ 包含某个 $[-\eta,0]\times[0,1]$（利用该竖线段紧），也包含 $[0,M]\times[0,1]$ 对每个 $M>0$ 成立。因而其中的紧矩形 $[-\eta,M]\times[0,1]$ 使 $f_*(U)\ge\varphi(M\eta)$。令 $M\to\infty$ 得 $f_*(U)\ge2$。反之，对 $U=\mathbb R\times(-\epsilon,1+\epsilon)$，积分有上界 $2(1+2\epsilon)$，故 $f^*(A)\le2$。综上 $f^*(A)=2$。

---
