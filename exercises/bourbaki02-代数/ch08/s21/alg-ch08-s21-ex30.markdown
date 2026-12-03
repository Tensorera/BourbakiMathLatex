## 题面

设 $\mathrm{F}$ 是一个特征为 $p > 0$ 的代数闭体，$\mathbf{F}_p$ 是 $\mathrm{F}$ 的素子域，并设 $\mathrm{G} = \mathbf{SL}_2(\mathbf{F}_p)$。用 $\mathrm{V}$ 表示 F-向量空间 $\mathrm{F} \otimes_{\mathbf{F}_p} \mathbf{F}_p^2$，它带有 $\mathrm{G}$ 的一个作用，该作用由 $\mathbf{F}_p^2$ 上的作用导出。

a) 证明 F[G]-模 $\mathbf{S}^{d}(V)$ 是单模（对 $0 \leqslant d < p$）。（设 W 是 F[G]-模 $\mathbf{S}^{d}(V)$ 的一个非零子模，$(e, f)$ 是 V 的一组基。证明 $e^{d}$ 属于 W（利用矩阵 $\begin{pmatrix}1 & 1 \\ 0 & 1\end{pmatrix}$），然后证明 W 等于 $\mathbf{S}^{d}(V)$（利用矩阵 $\begin{pmatrix}1 & 0 \\ 1 & 1\end{pmatrix}$）。）b) 证明 F[G]-模 $\mathbf{S}^{p}(V)$ 不是单模（考虑 V 在映射 $v \mapsto v^{p}$ 下的像）。

c) 对 $p \geqslant 7$，证明 $\mathbf{S}^{p-3}(\mathrm{V})$ 的维数不整除 G 的阶。d) 证明每个单 F[G]-模都同构于诸模 $\mathbf{S}^{d}(\mathrm{V})$（$0 \leqslant d < p$）之一（利用习题 27, f)）。

## 解答

a) 记 $u(t)=\left(\begin{smallmatrix}1&t\\0&1\end{smallmatrix}\right)$，$t\in\mathbf F_p$。对任意 $w\in W$，$u(t)w$ 为次数至多 $d<p$ 的向量多项式。由于有 $p$ 个不同的 $t$，Vandermonde 插值使其各系数都在 $W$。对非零 $w=\sum c_j e^{d-j}f^j$，取 $c_j\ne0$ 的最大 $j$，则 $t^j$ 系数是 $c_j e^d$，故 $e^d\in W$。用另一族下三角幺幂矩阵把 $e^d$ 变成 $(e+tf)^d$，同样插值且各二项系数因 $d<p$ 而非零，故所有基单项式都在 $W$。所以简单。

b) 在特征 $p$，$(ae+bf)^p=a^pe^p+b^pf^p$，故 $e^p,f^p$ 张成非零稳定真子空间（全空间维数 $p+1>2$）。

c) 该维数为 $p-2$，而 $|G|=p(p^2-1)$ 模 $p-2$ 同余 $6$。当 $p\ge7$ 为素数，$p-2$ 为至少 $5$ 的奇数，不整除 $6$。

d) $p$-正则元素正是半单元素，特征多项式为 $X^2-tX+1$。对每个 $t\in\mathbf F_p$ 有且仅有一个半单 $\mathrm{GL}_2(\mathbf F_p)$ 类，重根时半单类是标量，异根时由有理标准型确定。在重根、分裂异根、不可约三种情形，其在 $\mathrm{GL}_2$ 的中心化子行列式都映满 $\mathbf F_p^\times$（分别用全线性群、对角环面和二次扩张的范数）。所以 $\mathrm{GL}_2$ 共轭可调整为行列式 $1$ 的共轭，每个迹给一个 $G$ 类，总共 $p$ 个。习题 27 给简单类也恰有 $p$ 个，而 a) 已按互异维数给出 $p$ 个两两不同类，故穷尽。

---
