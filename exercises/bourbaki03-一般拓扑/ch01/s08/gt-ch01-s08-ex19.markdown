## 题面

¶ 设 $X$ 是非正则的豪斯多夫空间（参见习题 20），$a$ 是 $X$ 的一点，使得存在邻域 $U$（$a$ 的），它不含 $a$ 的任何闭邻域。设 $\mathfrak{F}$ 是 $a$ 的邻域滤子，$Y = \mathfrak{F} \cup \{\omega\}$ 是与 $\mathfrak{F}$ 的截面滤子相伴随的拓扑空间。设 $Z$ 是集合 $Y \times X$，赋以如下拓扑：对任何点 $(y, z) \neq (\omega, a)$，$(y, z)$ 的邻域与积拓扑下的相同，而 $(\omega, a)$ 的邻域是含有形如

$$
(\{\omega \} \times \mathrm{V}) \cup ((\mathrm{Y} - \{\omega \}) \times \mathrm{X}),
$$

之集，其中 $\mathbf{V}$ 是 $a$ 在 $\mathbf{X}$ 中的邻域。设 $\mathbf{A}$ 是 $\mathbf{Z}$ 的子集，它是诸集 $\{\mathbf{V}\} \times \mathbf{V}$（$\mathbf{V} \in \mathfrak{F}$）的并。设 $f$ 是 A 到 X 中的映射 $(V, x) \rightarrow x$。证明 f 在 $\overline{A}$ 的每一点处关于 A 都有极限，但不存在 $\overline{A}$ 到 X 中的连续映射延拓 f。

## 解答

印本把特殊点 $(\omega,a)$ 的每个基本邻域都写成包含 $(Y\setminus\{\omega\})\times X$。照此字面，所有这些邻域都含 $A$，而 $f(A)=X$（行指标允许 $X$ 自身）。在 Hausdorff 的非单点空间中，这个值集不可能最终落入一个点的每个邻域。因此原式下的首个结论不成立。

可用相对于邻域 $V$ 的截面修正该项。写 $S(V)=\{B\in\mathfrak F:B\subset V\}$，以
$$
N_V=(\{\omega\}\times V)\cup(S(V)\times X)
$$
作为特殊点的基本邻域，其中 $V$ 取 $a$ 的开邻域，其他点仍按乘积拓扑。$N_V\cap N_W=N_{V\cap W}$；每个有限行点在自己的开行中有邻域，每个 $(\omega,z)$（$z\in V$ 且 $z\ne a$）有乘积邻域 $(\{\omega\}\cup S(V))\times V\subset N_V$。所以这些规则确实定义拓扑。

闭包在每行的截面为 $\{B\}\times\overline B$，在 $\omega$ 行只含 $(\omega,a)$：若 $z\ne a$，用 Hausdorff 性取 $a,z$ 的不交开邻域 $V,W$，乘积邻域 $(\{\omega\}\cup S(V))\times W$ 避开 $A$。特殊点的每个 $N_V$ 则遇 $A$。沿 $A$ 到各有限行闭包点时，第二投影以该点的第二坐标为极限；在特殊点则 $f(N_V\cap A)\subset V$，故极限是 $a$。连续延拓若存在，由 Hausdorff 性必须取这些值。可是取题设不含任何闭邻域的 $U$，每个 $N_V$ 包含整个第 $V$ 行，并因此包含某个 $(V,z)$，其中 $z\in\overline V\setminus U$。延拓在该点取 $z$，所以在 $(\omega,a)$ 不连续。

---
