## 题面

设 E 是维数 $\geqslant 3$ 的实赋范空间。假设存在一个递减双射映射 $\omega$（从 E 的闭向量子空间所成之集 $\mathfrak{M}$ 到其自身），使得 $\omega(\omega(M)) = M$ 且 $M \cap \omega(M) = \{0\}$（对每个 $M \in \mathfrak{M}$）。

**a)** 证明：存在一个线性映射 $u$（从 $\mathbf{E}$ 到其对偶 $\mathbf{E}'$ 上），它在相差一个标量因子的意义下确定，且使得 $u(\mathbf{M}) = (\omega(\mathbf{M}))^\circ$（对所有 $\mathbf{M} \in \mathfrak{M}$）。（考虑 $\mathbf{M}$ 是 1 维的情形，注意域 $\mathbf{R}$ 的唯一自同构是恒等映射（GT, IV, § 3, 习题 3），应用射影几何的基本定理（A, II, § 9, 习题 16）。）

**b)** 若置 $\langle x|y\rangle = \langle x,u(y)\rangle$，证明 $\langle x|x\rangle \neq 0$（对所有 $x\neq 0$），且关系 $\langle x|y\rangle = 0$ 与 $\langle y|x\rangle = 0$ 等价。由此推出 $\langle y|x\rangle = \langle x|y\rangle$ 对 E 的每一对点 $x,y$ 成立（考虑一个数 $\lambda \in \mathbf{R}$，满足 $\langle \lambda x + y|x\rangle = 0$）。

**c)** 证明 $\langle x|x\rangle$ 在所有 $x\neq 0$ 组成的集上符号相同；必要时把 $u$ 换成 $-u$，则可假设 $\langle x|y\rangle$ 是 $\mathbf{E}\times \mathbf{E}$ 上的正的非退化对称双线性型。d) 设 $\mathcal{T}_0$ 是 E 的初始拓扑。证明 E 的拓扑 $\mathcal{T}$（由范数 $\langle x|x\rangle^{1 / 2}$ 定义）细于拓扑 $\mathcal{T}_0$（注意 E 关于 $\mathcal{T}$ 的对偶包含 E 关于 $\mathcal{T}_0$ 的对偶 E'）。

**d)** 证明：u 是从 E 到其对偶 $E'$ 上的连续映射（对拓扑 $\sigma(E, E')$ 与 $\sigma(E', E)$）。由此推出：若 E 关于初始拓扑 $T_{0}$ 完备，则 u 关于 $T_{0}$ 以及强拓扑 $\beta(E', E)$ 连续（注意 u 把每个关于 $\sigma(E, E')$ 有界的集变成关于 $\sigma(E', E)$ 有界的集）。再推出此时拓扑 T 与 $T_{0}$ 恒同，且 $\omega(\mathbf{M})$ 是 $\mathbf{M}$（关于在 $\mathbf{E}$ 上由型 $\langle x|y\rangle$ 定义的希尔伯特空间结构）的正交补（cf. I, p. 17, th. 1）。

**e)** 证明：在空间 $\ell^{1}(\mathbf{N})$（赋以由 $\ell^{\infty}(\mathbf{N})$ 诱导的范数）中，存在一个双射映射 $\mathbf{M}\mapsto\omega(\mathbf{M})$（从 $\mathfrak{M}$ 到其自身），它具有上述性质（IV, p. 47, 习题 1）。

## 解答

记 $\|\cdot\|_0$ 为原范数。按原版分别处理拓扑比较、完备情形与最后的例子。

**a)** $\omega$ 把直线双射到闭超平面，后者的零化子是 $E'$ 中的直线；每个非零连续线性型都定义这样的超平面。有限维子空间闭，$\omega$ 将它们的有限张成转成相应的交，而有限多个超平面之交的零化子是各自零化子的张成。这说明射影直线及其关联都被保持。射影几何基本定理于是给出到 $E'$ 的半线性双射，相差非零标量唯一。实域的自同构保平方从而保序，必为恒等，故它是线性 $u$。每个闭 $M$ 中的直线对应恰是 $(\omega M)^\circ$ 中的直线，得题式。

**b)、c)** 置 $B(x,y)=u(y)(x)$。零化子对应说明 $B(x,y)=0$ 等价于 $x\in\omega(\mathbf Ry)$，由对合又等价于 $B(y,x)=0$。由 $M\cap\omega M=0$，有 $B(x,x)\ne0$（$x\ne0$）。用 $B(y-\lambda x,x)=0$，其中 $\lambda=B(y,x)/B(x,x)$，可推出 $B(x,y)=B(y,x)$。若二次型在两个非零点异号，这两点不共线，在其平面以连续路径连结而避开零，会得到非零零点，矛盾。因此符号一致，必要时取反便为正。

**拓扑比较。** 令 $\|\cdot\|_B=B(\cdot,\cdot)^{1/2}$（在对角取值）。把 $u^{-1}:E'\to E$ 看成到原范数完备化 $\overline E_0$ 的映射，它有闭图。若 $f_j\to f$ 在原对偶范数下，且 $u^{-1}f_j\to z$ 在 $\overline E_0$，对任何 $y\in E$ 有
$$
u(y)(z)=\lim_j u(y)(u^{-1}f_j)=\lim_j f_j(y)=f(y)=u(y)(u^{-1}f).
$$
$u(E)=E'$ 分离完备化的点，故 $z=u^{-1}f$。闭图定理给 $\|u^{-1}f\|_0\le C\|f\|$。于是 $\|u^{-1}f\|_B^2=f(u^{-1}f)\le C\|f\|^2$，再由 $|f(x)|=|B(x,u^{-1}f)|$ 与 Hahn–Banach 得 $\|x\|_0\le\sqrt C\|x\|_B$。

**完备情形。** 对每个 $y$，映射 $x\mapsto u(x)(y)=u(y)(x)$ 弱连续，故 $u$ 对两弱拓扑连续。它将弱有界集送到弱有界集；对原范数完备的 $E$，后一性质由一致有界原理使 $u$ 在单位球上范数有界。故 $\|x\|_B^2\le C'\|x\|_0^2$，得到两拓扑相同，内积范数完备。任意闭子空间的 $\omega(M)$ 由最初的零化子对应正是其正交补。

**最后的例子。** $\ell^1$ 赋上确界范数，完备化为 $c_0$，故连续对偶为 $\ell^1$ 并通过求和配对。用 $\ell^2$ 内积对 $\ell^1$ 中的子空间取正交补。对任何上确界范数闭的子空间，正交补是连续线性型零空间的交，因此闭；再取补由 Hahn–Banach 双零化子原理得到原子空间，因为该内积把 $\ell^1$ 双射到连续对偶。正定性给交为零。

---
