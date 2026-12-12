## 题面

设 E 与 F 是两个 Hausdorff 局部凸空间，$E'$ 与 $F'$ 是它们的对偶。对从 E 到 F 中的连续线性映射所成的空间 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 的每个子集 H，用 ${}^{t}H$ 表示映射 $u\in H$ 的转置所成的集。对 E 的每个子集 M（相应地，子集 $N'$，它属于 $F'$），用 $\mathrm{H}(\mathrm{M})$（相应地，${}^{t}\mathrm{H}(\mathrm{N}')$）表示当 u 遍历 H 时诸集 $u(\mathrm{M})$（相应地，${}^{t}u(\mathrm{N}')$）的并。a) 为使 H 等度连续，必须且只需：对每个等度连续子集 $N'$（$F'$ 的），${}^{t}\mathrm{H}(\mathrm{N}')$ 是 $E'$ 的一个等度连续子集。

**b)** 设 $\mathfrak{S}$ 是 E 的有界子集的一个集。证明：H 在 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 中对于 $\mathfrak{S}$ -拓扑有界，当且仅当对每个 $y' \in \mathrm{F}'$，${}^{t}\mathrm{H}(y')$ 在 $\mathrm{E}'$ 中对于 $\mathfrak{S}$ -拓扑有界。

**c)** 设 S 是 E 的有界子集的一个集，J 是 F 的有界子集的一个集，构成 F 的一个适配有界结构（III, 第 3 页, 定义 4）。假设 E' 赋以 S-拓扑，F' 赋以 J-拓扑。于是 ${}^{t}\mathrm{H}$ 等度连续当且仅当对每个集 B ∈ S，H(B) 属于 J。特别地，${}^{t}\mathrm{H}$ 对于 F' 与 E' 上的强拓扑等度连续，当且仅当 H 在 L(E; F) 中对于有界收敛拓扑有界。

$d$ ) 由 $b$ ) 与 $c$ ) 推出：若 ${}^t\mathrm{H}$ 在 $\mathcal{L}(\mathrm{F}';\mathrm{E}')$ 中对于简单收敛拓扑有界（当 $\mathrm{F}'$ 与 $\mathrm{E}'$ 赋以强拓扑时），则 ${}^t\mathrm{H}$ 对于这些拓扑等度连续。

**e)** 证明：若 E 是桶型空间，则下列性质等价：

α) H 在 $\mathcal{L}(E; F)$ 中是简单有界的；

β) H 等度连续；

$\gamma)$ ${}^{t}\mathrm{H}$ 在 $\mathcal{L}(\mathrm{F}';\mathrm{E}')$ 中（当 $\mathrm{E}'$ 赋以弱拓扑 $\sigma (\mathrm{E}',\mathrm{E})$ 时）是简单有界的。

$\delta)$ ${}^{t}\mathrm{H}$ 当 $\mathrm{E}'$ 与 $\mathrm{F}'$ 赋以强拓扑时等度连续。

**f)** 证明：若 E 是次桶型空间（III, 第 44 页, 习题 7），则性质 $\beta$ 与 $\delta$（$e$ ) 的）等价，且也与下列性质等价：

ε) H 在 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 中对于有界收敛拓扑有界；

$\phi)$ ${}^{t}\mathrm{H}$ 在 $\mathcal{L}(\mathrm{F}';\mathrm{E}')$ 中（当 $\mathrm{E}'$ 赋以强拓扑时）是简单有界的。

**g)** 证明：若 E 是拟完备的，则 e) 的性质 $\alpha$ )、$\gamma$ ) 与 $\delta$ ) 等价。

## 解答

以下记 $H^\top$ 为转置族。

**(a)** 若 $H$ 等度连续，给定 $F'$ 的等度连续集 $N'$，取零邻域 $V$ 使 $|v(y)|\le1$ 对 $v\in N',y\in V$ 成立。由 $H$ 等度连续可找 $E$ 的零邻域 $U$ 使 $H(U)\subset V$，所以 $H^\top(N')$ 等度连续。反过来，对任一闭绝对凸零邻域 $V\subset F$，取 $N'=V^\circ$，由已知的等度连续性取 $U$ 使 $H(U)\subset V^{\circ\circ}=V$。

**(b)** $H$ 对 $\mathfrak S$ 拓扑有界等价于每个 $B\in\mathfrak S$ 的像并 $H(B)$ 在 $F$ 有界。局部凸空间中原有界与弱有界等价；对每个 $v\in F'$，$v$ 在 $H(B)$ 上有界等价于 $\sup_{u\in H,x\in B}|(u^\top v)(x)|<\infty$。这就是同一组条件。

**(c)** 对每个 $B\in\mathfrak S$，有
$$
\sup_{u\in H}p_B(u^\top v)=\sup_{y\in H(B)}|v(y)|.
$$
若 $H(B)\in\mathfrak J$，右边为连续半范数，于是得等度连续。反之由等度连续性，它受 $\mathfrak J$ 中有限组集的一致收敛半范数之和控制。适配性允许把这些集的适当倍数的并置入同族的弱闭绝对凸集 $C$，使右边至多 $p_C(v)$。双极定理给 $H(B)\subset C$，而有界结构对取子集稳定，所以 $H(B)\in\mathfrak J$。取两个空间的全部有界集即得关于强拓扑的结论。

**(d)** 对每个 $v$ 的简单有界性和 (b) 表明 $H$ 在有界收敛拓扑中有界，(c) 遂给等度连续。

**(e)** $\alpha\Leftrightarrow\gamma$ 是 (b) 对有限集或单点族的应用；$\beta\Rightarrow\alpha$ 显然，桶型空间的一致有界原理给 $\alpha\Rightarrow\beta$。等度连续族在每个有界集上一致有界，故由 (c) 有 $\beta\Rightarrow\delta$。反向由 (c) 对单点检验得到 $\alpha$。

**(f)** 次桶型空间的有界收敛有界族等度连续：给 $F$ 的闭绝对凸零邻域 $V$，$\bigcap_{u\in H}u^{-1}(V)$ 由该有界性吸收每个有界集，且是桶，因而为邻域。故 $\varepsilon\Rightarrow\beta$，反向显然。(c) 给 $\varepsilon\Leftrightarrow\delta$，(b) 给 $\varepsilon\Leftrightarrow\phi$。

**(g)** $\alpha\Leftrightarrow\gamma$ 与 $\delta\Rightarrow\alpha$ 仍如 (e)。若 $\alpha$ 成立，对每个闭绝对凸有界集 $D\subset E$，拟完备性使它定义的赋范圆盘空间 $E_D$ 为 Banach 空间。对 $v\in F'$，族 $(v\circ u)|_{E_D}$ 是逐点有界的连续线性型族，故在 $D$ 上一致有界。任意有界集合都含于某个这样的圆盘，且弱有界即有界，故 $H$ 在有界收敛拓扑下有界，由 (c) 得 $\delta$。

---
