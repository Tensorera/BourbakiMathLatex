## 题面

设 G 是实李群，记 $G_{0}$ 为其单位分支，$Z_{0}$ 为 $G_{0}$ 的中心，$\pi_{0}(G)=G/G_{0}$。设 $(\widetilde{G}_{0},p_{0})$ 是 $G_{0}$ 的万有覆叠，$\widetilde{Z}_{0}$ 是 $\widetilde{G}_{0}$ 的中心，$\widetilde{e}$ 是其单位元。

**a)** 设 $\theta\colon\pi_{0}(\mathrm{G})\to\mathrm{Out}(\mathrm{G}_{0})$ 是与扩张 $\mathcal{E}\colon\mathrm{G}_{0}\to\mathrm{G}\to\pi_{0}(\mathrm{G})$ 相关联的同态。证明文献所引处定义的上同调类 $\omega(\pi_{0}(\mathrm{G}),\mathrm{Z}_{0},\theta)$（它属于 $\mathrm{H}^{3}(\pi_{0}(\mathrm{G}),\mathrm{Z}_{0})$）为零。

**b)** 假设存在李群 $\widetilde{\mathrm{G}}$、满射 $p\colon\widetilde{\mathrm{G}}\to\mathrm{G}$，以及同构 $j$，它把 $\widetilde{\mathrm{G}}_{0}$ 同构到 $\widetilde{\mathrm{G}}$ 的单位分支上，使得 $p_{0}=p\circ j$。证明 $\omega(\pi_{0}(\mathrm{G}),\widetilde{\mathrm{Z}}_{0},\psi\circ\theta)=0$ 在 $\mathrm{H}^{3}(\pi_{0}(\mathrm{G}),\widetilde{\mathrm{Z}}_{0})$ 中，其中 $\psi\colon\mathrm{Out}(\mathrm{G}_{0})\to\mathrm{Out}(\widetilde{\mathrm{G}}_{0})$ 是练习 5 中定义的同态。

**c)** 假设 $\omega(\pi_{0}(\mathrm{G}),\widetilde{\mathrm{Z}}_{0},\psi\circ\theta)=0$。设 $\widetilde{E}\colon\widetilde{G}_{0}\to E\to\pi_{0}(G)$ 是以 $\pi_{0}(G)$ 为商、以 $\widetilde{G}_{0}$ 为核的扩张，且其相关联同态等于 $\psi\circ\theta$。证明 $\mathrm{E}/\pi_{1}(\mathrm{G}_{0})$ 是以 $\pi_{0}(G)$ 为商、以 $G_{0}$ 为核的扩张，且其相关联同态等于 $\theta$。

现在令 $\gamma$ 为 $\mathrm{H}^2 (\pi_0(\mathrm{G}),\mathrm{G}_0)$ 中满足 $\gamma \cdot [\mathrm{E} / \pi_1(\mathrm{G}_0)] = [\mathrm{G}]$ 的唯一元素（所引文献，e)）。考虑同态 $\delta \colon \mathrm{H}^2 (\pi_0(\mathrm{G}),\mathrm{Z}_0)\to$ $\mathrm{H}^3 (\pi_0(\mathrm{G}),\pi_1(\mathrm{G}))$，它由阿贝尔群正合序列 $1\to \pi_1(\mathrm{G}_0)\to$ $\widetilde{\mathbf{Z}}_0\to \mathbf{Z}_0\to 1$（练习 6）关联。证明元素 $\delta (\gamma)$（属于 $\mathrm{H}^3 (\pi_0(\mathrm{G}),\pi_1(\mathrm{G}))$）不依赖于扩张 $\widetilde{\mathcal{E}}$ 的选择；将其记为 $\delta (\mathrm{G})$。

**d)** 假设 $\omega (\pi_0(\mathrm{G}),\widetilde{\mathrm{Z}}_0,\psi \circ \theta) = 0$。存在李群 $\widetilde{\mathrm{G}}$、满射 $p\colon \widetilde{\mathrm{G}}\to \mathrm{G}$ 以及同构 $j$，它把 $\widetilde{\mathrm{G}}_0$ 同构到 $\widetilde{G}$ 的单位分支上，使得 $p_{0}=p\circ j$ 的必要且充分条件是 $\delta(\mathrm{G})=0.$（5）

(5) 例子参见 R. L. TAYLOR 的文章《非连通拓扑群的覆叠群》，《美国数学学会会刊》5 (1954)，第 753–768 页。

## 解答

令 $Q=\pi_0(G)$、$N=G_0$、$\widetilde N=\widetilde G_0$、$K=\ker p_0=\pi_1(G_0)$。下面关于覆叠群的 **b)**、**d)** 需将 $p$ 理解为诱导 $\pi_0(\widetilde G)\simeq Q$ 的满射李群同态。单有题面的满射和单位分支条件，**b)**、**d)** 均有反例，分别见下文。

**a)** 取每个 $q\in Q$ 在 $G$ 中的代表 $s_q$，令 $\alpha_q=\operatorname{Int}(s_q)|_N$、$a_{q,r}=s_qs_rs_{qr}^{-1}\in N$。则 $\alpha_q\alpha_r=\operatorname{Int}(a_{q,r})\alpha_{qr}$，而结合律给
$$
\alpha_q(a_{r,t})a_{q,rt}=a_{q,r}a_{qr,t}.
$$
定义 $\omega(Q,Z_0,\theta)$ 的三余循环正是该式两边的商，所以它恒为一，障碍类为零。

**b)** 在上述覆叠群条件下，$\widetilde G$ 是 $Q$ 以 $\widetilde N$ 为核的扩张。对代表 $\tilde s_q$，其在 $\widetilde N$ 上的共轭固定单位元，且通过 $p_0$ 覆盖 $p(\tilde s_q)$ 在 $N$ 上的共轭。因此由第 5 题的提升唯一性，外作用就是 $\psi\theta$。对这个扩张应用 **a)** 的因子系计算，得 $\omega(Q,\widetilde Z_0,\psi\theta)=0$。若只给满射李群同态，则此论证只在 $\pi_0(\widetilde G)$ 上证明障碍的拉回为零。下面给出题面 **b)** 的反例。

取 $N=\mathbb C^2\rtimes S^1$，其中单位复数在 $\mathbb C^2$ 上按标量乘法作用。取实矩阵 $J$ 使 $J^2=-I$，定义 $\alpha(v,z)=(J\bar v,\bar z)$。它是 $N$ 的自同构，满足 $\alpha^2=\operatorname{Int}(a)$ 和 $\alpha(a)=a$，其中 $a=(0,-1)$。据此构造两个分支的李群 $G$，在 $N$ 外加入代表 $s$ 使 $\operatorname{Int}(s)|_N=\alpha$、$s^2=a$。明确地，在 $N\times\{0,1\}$ 上令
$$
(n,i)(m,j)=(n\,\alpha^i(m)a^{ij},\, i+j\bmod 2).
$$
这给出群律：两个 $1$ 拼合时的自同构条件正是 $\alpha^2=\operatorname{Int}(a)$，三个 $1$ 相乘时的因子条件正是 $\alpha(a)=a$；其余情形因一个指标为零而直接成立。乘法与反演在各分支光滑。

$N$ 的普遍覆叠是 $\widetilde N=\mathbb C^2\rtimes\mathbb R$，由 $p_0(v,t)=(v,e^{it})$ 给出，中心为 $\{(0,2\pi k):k\in\mathbb Z\}$。$\alpha$ 的基点保持提升为 $\tilde\alpha(v,t)=(J\bar v,-t)$，中心上作用为取反。$\tilde\alpha^2=\operatorname{Int}(\tilde a)$，其中 $\tilde a=(0,\pi)$。以 $\tilde a$ 作非平凡的一对分支的因子，三余循环在 $(1,1,1)$ 上给出 $\tilde\alpha(\tilde a)\tilde a^{-1}=(0,-2\pi)$，即中心 $\mathbb Z$ 中的 $-1$，其他归一化值为零。对 $Q=\mathbb Z/2$ 的取反模，任意归一化二余链的余边界在 $(1,1,1)$ 处都形如 $-2k$，故这个三余循环不为余边界。于是 $\omega(Q,\widetilde Z_0,\psi\theta)\ne0$。

然而有题面要求的满射李群同态：以 $\tilde\alpha$ 作生成元在 $\widetilde N$ 上的作用，令 $\widetilde G=\widetilde N\rtimes\mathbb Z$，设 $P(n,m)=p_0(n)s^m$。由 $\alpha$ 与 $s$ 的共轭关系，$P$ 是满射同态，且在单位分支上的限制正是 $p_0$。它在分支上只诱导 $\mathbb Z\to\mathbb Z/2$，从而不满足改正后的假设。

**c)** $K$ 是 $\widetilde N$ 的中心子群。$E$ 的任一分支代表在 $\widetilde N$ 上的共轭，按 $\psi\theta$ 的定义，是某个 $N$ 自同构的提升再复合一个内自同构；二者均保持 $K$。故 $K\triangleleft E$，并有
$$
1\longrightarrow \widetilde N/K=N\longrightarrow E/K\longrightarrow Q\longrightarrow1.
$$
分支代表所诱导的外作用由提升关系降为 $\theta$。第 6 题给 $1\to K\to\widetilde Z_0\to Z_0\to1$，这些映射在由外作用定义的 $Q$ 模结构下等变，因为内自同构在中心上恒等。题中定义 $\gamma$ 的群应为 $H^2(Q,Z_0)$；而 $\pi_1(G)$ 在单位元取基本群，等于 $K$。固定外作用的扩张类在存在时是相应中心 $H^2$ 的主齐集，由因子系乘以中心二余循环给出作用。改变 $E$ 为 $\eta\cdot E$，其中 $\eta\in H^2(Q,\widetilde Z_0)$，会令降下的类变为 $\overline\eta\cdot[E/K]$，因为二余循环也逐项映到 $Z_0$。为使之仍移到 $[G]$，$\gamma$ 改为 $\gamma-\overline\eta$。但长正合列有 $\delta(\overline\eta)=0$，故 $\delta(\gamma)$ 独立于选择。

**d)** 对诱导分支群同构的覆叠群，必要性是取其为 $E$，此时 $E/K\simeq G$，故 $\gamma=0$。若 $\delta(\gamma)=0$，正合性给出 $\eta\in H^2(Q,\widetilde Z_0)$ 映到 $\gamma$。把 $E$ 扭为 $\eta\cdot E$，得到 $E'$ 满足 $E'/K\simeq G$，且这个扩张同构在 $N$ 与 $Q$ 上皆为恒等。给 $E'$ 的每个分支以从 $\widetilde N$ 平移来的李群流形结构。分支间乘法、反演在各坐标中由 $\widetilde N$ 的运算、因子系的常元素及自同构的提升组成，都是光滑的。于是 $E'$ 为李群，$E'\to E'/K\simeq G$ 是题意所需的覆叠同态，分支群同构且单位分支上为 $p_0$。

若不要求分支群同构，取四元数中的 $G=\operatorname{Pin}(2)=S^1\cup jS^1$，其中 $jzj^{-1}=\bar z$、$j^2=-1$。这里 $Q=\mathbb Z/2$ 以取反作用于 $S^1$、$\mathbb R$ 及 $K=\mathbb Z$。$\widetilde N=\mathbb R$ 的外作用有分裂扩张，故第一障碍为零。$G$ 对应的二类非零，因为每个非单位分支的代表均平方为 $-1$，不能构成二阶截面。$H^2(Q,\mathbb R)=0$（有限群对实向量系数可平均），故连接同态把这个非零二类送到非零 $\delta(G)$。但是 $\mathbb R\rtimes\mathbb Z\to G$，$(t,n)\mapsto e^{2\pi it}j^n$，是满射李群同态（$\mathbb Z$ 经奇偶性作用为取反），其单位分支上的限制正是普遍覆叠。它满足题面的字面条件，虽有 $\delta(G)\ne0$。

---
