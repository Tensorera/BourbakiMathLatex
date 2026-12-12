## 题面

**第 8 题**

设 $\mathrm{G}$ 是有限维连通实李群, $\mathbf{M}$ 是有限维连通的 $\mathrm{C}^{\infty}$ 类流形; 给定 $\mathrm{C}^{\infty}$$\mathrm{G}$ 在 $\mathbf{M}$ 上的  类右作用法则. 对所有 $x \in \mathbf{M}$, 令 $\varphi(x)$ 为相应的轨道映射.

**(a)** G 在 M 上传递作用, 当且仅当对所有 $x \in M$, 从 L(G) 到  的映射 $\mathrm{T}_{e}(\varphi(x))$ 是满射. (要看条件的充分性, 注意此时 M 中的每个 G-轨道都是开集.)$\mathrm{T}_{x}(\mathrm{M})$

**(b)** 假设 G 在 M 上传递作用. 我们把 M 识别为齐性空间 H| G, 其中 H 是 M 中一点 $x_{0}$ 的稳定子. 若存在 M 的一个 $C^{\omega}$ 类闭子流形 V, 满足 $0 < dim V < dim M$, 且对每个变换 V.s (其中 $s \in G$) 而言, V.s 要么等于 V, 要么与 V 不交, 则称 G 在 M 上的作用是非本原的. 这当且仅当存在 G 的李子群 L, 使得 $H \subset L \subset G$ 且 $\dim(H) < \dim(L) < \dim(G)$. 若不存在这样的 L, 则称 G 在 M 上的作用是本原的; 只要 L(G) 与 L(H) 之间不存在不同于 L(G) 和 L(H) 的子代数, 这就足够了.

**(c)** 在 (b) 的假设下, 令 $\mathcal{L}$ 为 L(G) 在与 G 的作用相联系的无穷小作用法则下的像. 令 $\mathcal{E}$ 为 M 上 $C^\infty$ 类函数的代数, m 为 $\mathcal{E}$ 的极大理想, 由 $\mathcal{E}$ 中在 $x_0$ 处为零的函数组成; 对于 , 记 $\mathcal{L}_p$ 为满足对所有 $p = -1, 0, 1, 2, \ldots$ 都有  的 $x \in \mathcal{L}$ 的集合; 于是 $\theta(\mathbf{X}) f \in m^{p+1}$$f \in \mathcal{E}$$\mathcal{L}_{-1} = \mathcal{L}$, 而 $\mathcal{L}_0$ 是 L(H) 在无穷小作用法则下的像. 若 (U, $\phi, \mathbf{R}^n$ ) 是以 $x_0$ 为中心的 M 的图, 且 $\mathbf{X}_1, \ldots, \mathbf{X}_n$ 是由该图定义的 U 上向量场, 则 $\mathcal{L}_p$ 的元素是形如 $a_1\mathbf{X}_1 + \cdots + a_n\mathbf{X}_n$ 的元素, 其中 $a_1, \ldots, a_n$ 属于 $m^p|\text{U}$. 证明 $[\mathcal{L}_p, \mathcal{L}_q] \subset \mathcal{L}_{p,q}$ (约定 $\mathcal{L}_{-2} = \mathcal{L}$). 若存在 Y $\in \mathcal{L}_p$ (其中 $p \geqslant 0$) 使得 Y $\notin \mathcal{L}_{p+1}$, 则存在 X $\in$ L 使得 [Y, X] $\notin \mathcal{L}_p$. $\mathcal{L}_p$ 是 $\mathcal{L}$ 的李子代数. 对于 $p \geqslant 0$, $\mathcal{L}_p$ 是 $\mathcal{L}_0$ 的理想. 令 $\rho$ 为 H 在 T $_{x_0}$ (M) 上的典范线性表示. H/(Ker $\rho$ ) 的李代数同构于 $\mathcal{L}_0/\mathcal{L}_1$.

**(d)** 进一步假设各 $\mathcal{L}_p$ 的交为 $\{0\}$. 则存在最大的指标 r, 使 $r$$\mathcal{L}_r \neq \{0\}$, 且所有指标  的 $\mathcal{L}_f$ 两两不同. 对于 $\leqslant r$$p \geqslant 0$,

$$
\dim (\mathcal {L} _ {p} / \mathcal {L} _ {p + 1}) \leqslant \binom {n + p} {p + 1}.
$$

**(e)** 若 M 是解析流形且 G 在 M 上解析地作用, 则满足 (d) 的假设.

## 解答

**(a)** 若传递，任何轨道映射是满射且秩常数（在定义域和像上用群的平移与作用微分）。有限维连通李群有可数坐标覆盖，若秩不足，常秩定理给出它的像在目标坐标中是可数个零测度集合的并，不可能满射。反向若各轨道映射在单位处满秩，次浸入定理表明每个轨道包含其每一点的开邻域，故各轨道都是开的。连通性迫使只有一个轨道。

**(b)** 若给出一个块 $V$，先将其平移至包含 $x_0$。定义 $L=\{g:Vg=V\}$。因为 $x_0\in V$，块条件给出 $x_0g\in V$ 当且仅当 $g\in L$。因此 $L$ 是子群，包含 $H$，且为闭集（是闭块的轨道映射原像）。由实闭子群定理为李子群，其维数从轨道映射的次浸入性得 $\dim L=\dim H+\dim V$。反过来，若 $H\subset L\subset G$ 为所说中间李子群，则 $V=H\backslash L$ 是 $H\backslash G$ 的闭子流形（在齐性空间的典范解析结构中为解析的）。其各右平移只取决于 $L$ 的右陪集，两两相等或不交，且维数严格居中。最后若 $\operatorname{Lie}(H)$ 与 $\operatorname{Lie}(G)$ 之间无严格中间子代数，就不能有维数严格居中的 $L$，故作用本原。

**(c)** 在以 $x_0$ 为中心的坐标中，用 Taylor 公式的积分余项（Hadamard 引理）可知，函数芽属于 $\mathfrak m^k$ 当且仅当次数低于 $k$ 的 Taylor 项全为零。全局函数与函数芽的这一有限阶判准一致，可用坐标附近等于一的光滑截断函数延拓局部表达式，远离 $x_0$ 的余项任意阶都落在 $\mathfrak m^k$。向量场 $X=\sum a_jX_j$ 作用于坐标函数即给 $a_j$，反过来若各 $a_j$ 在该理想幂，$Xf=\sum a_jX_jf$ 也在其中。故 $\mathcal L_p$ 的系数应属于 $\mathfrak m^{p+1}|_U$，这里是以 $x_0$ 处的芽来判定，原文所印 $\mathfrak m^p$ 少一阶。特别地 $\mathcal L_0$ 是在 $x_0$ 消失的场，即 $\operatorname{Lie}(H)$ 的像。

向量场括号中每个系数是一项系数乘另一项的一阶导数之和，因此若起始消失阶为 $p+1,q+1$，所得消失阶至少为 $p+q+1$。故 $[\mathcal L_p,\mathcal L_q]\subset\mathcal L_{p+q}$，$p=q=-1$ 时按题给约定，右端是 $\mathcal L$。特别地各层为子代数，且非负层是 $\mathcal L_0$ 的理想。

若 $Y\in\mathcal L_p\setminus\mathcal L_{p+1}$，其首个非零齐次系数的次数为 $p+1$。选一个方向，使该首项沿它的导数非零；由传递性及 (a)，有 $X\in\mathcal L$ 在 $x_0$ 取这个方向。$[Y,X]$ 的 $p$ 次项是首项沿该方向的负导数，因为 $Y$ 作用于 $X$ 的项至少 $p+1$ 次。故 $[Y,X]\notin\mathcal L_p$，同时它属于 $\mathcal L_{p-1}$。最后，稳定子切表示的微分正是这类消失向量场的一次线性部分（随无穷小作用的符号约定可整体取负）。其核为 $\mathcal L_1$ 的原像，故 $\operatorname{Lie}(H/\ker\rho)\simeq\mathcal L_0/\mathcal L_1$。

**(d)** $\mathcal L$ 有限维，递减序列最终稳定。若交为零且 $\mathcal L\ne0$，就有最后一个非零指标 $r\ge-1$。由 (c)，任何一个非零的相邻层差别都可通过与某个场作括号传到前一层。因此 $r$ 以前的每个相邻差别都非零。对 $p\ge0$，取次数 $p+1$ 的齐次首项，得到单射
$$
\mathcal L_p/\mathcal L_{p+1}\longrightarrow
T_{x_0}M\otimes S^{p+1}(T_{x_0}^*M).
$$
所以正确的统一上界为 $n\binom{n+p}{p+1}$。原上界缺因子 $n$，不能普遍成立：$n\ge2$ 时，连通仿射群 $\mathbb R^n\rtimes\mathrm{GL}_n^+(\mathbb R)$ 传递作用于 $\mathbb R^n$，此时 $\mathcal L_0$ 是全体线性场、维数 $n^2$，且 $\mathcal L_1=0$，而原上界在 $p=0$ 仅为 $n$。

**(e)** 解析向量场若在一点的所有 Taylor 系数都为零，就在该点附近恒零，再由连通性和解析恒等定理处处为零。因此交确为零。

---
