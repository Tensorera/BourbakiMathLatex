## 题面

设 $\mathfrak{C}$ 是 $\mathbf{R}$ 上的豪斯多夫拓扑，它与 $\mathbf{R}$ 的群结构相容，且严格粗于通常拓扑 $\mathfrak{C}_0$ 。

a) 证明：关于 $\mathfrak{C}$，o 的每个开邻域在 $\mathbf{R}$ 中都无界（注意，粗于紧空间拓扑的豪斯多夫拓扑必与该拓扑一致）。

b) 设 $V \neq R$ 是关于 $\mathfrak{C}$ 的 o 的一个对称开邻域，并设 W 是关于 $\mathfrak{C}$ 的 o 的一个对称开邻域，满足 $W + W \subset V$ 。证明：若 a 是 V 的包含 o 的那个连通分支（关于 $\mathfrak{C}_{0}$）的长度，则 W 的每个连通分支（关于 $\mathfrak{C}_{0}$）的长度都 $\leqslant a$ 。此外，R - W 的内部（关于 $\mathfrak{C}_{0}$）的各连通分支的长度所成的集是有界的[利用 a) 以及存在 o 的对称开邻域 $W_{1}$ （关于 $\mathfrak{C}$）使 $W_{1} + W_{1} \subset W$ 这一事实]。

c) 由 b) 推出：$\mathbf{R}$ 在拓扑 $\mathfrak{C}$ 下是预紧的且不是局部紧的。

d) 同样证明：$\mathbf{Z}$ 在任何与其群结构相容且异于离散拓扑的拓扑 $\mathfrak{C}$ 下都是预紧的且不是局部紧的。

e) 设 $f$ 是 $\Gamma$ （$\mathbf{R}$ 的子群，不只由 o 组成，赋有由 $\mathfrak{C}_0$ 诱导的拓扑）到完备豪斯多夫群 G 中的连续同态。证明：若 $f$ 不是 $\Gamma$ 到 $f(\Gamma)$ （$\mathbf{G}$ 的子群）上的同构，则 $f(\Gamma)$ 在 $\mathbf{G}$ 中是相对紧的[利用 $c$ ) 与 $d)$]。

\* $f$ ) 对每个整数 $n \geqslant 2$ ，给出连续单射同态 $f$ （$\mathbf{R}$ 到 $\mathbf{T}^n$ 中的）的例子，使得 $f(\mathbf{R})$ 在 $\mathbf{T}^n$ 中稠密（参见第 VII 章，§ 1，第 4 小节，命题 7 的推论 1）。 *

## 解答

**(a)** 若 $\mathcal C$ 有界开邻域 $U\subset[-M,M]$，对每个 $\epsilon>0$ 都可从 $U$ 去掉紧集 $[-M,M]\setminus(-\epsilon,\epsilon)$。该紧集在较粗 Hausdorff 拓扑中闭，所以得到包含在 $(-\epsilon,\epsilon)$ 的 $\mathcal C$-开邻域。这将推出通常拓扑粗于 $\mathcal C$，矛盾。

**(b)** $V$ 的含零通常分支是有限长的对称开区间，因为 $V$ 对称而不等于 $\mathbb R$。若 $J$ 是 $W$ 的通常分支，则 $J-J$ 是含零区间，且 $J-J\subset W+W\subset V$，故 $2\,\mathrm{length}(J)\le a$。但后面的间隙长度断言在原印本的假设下不成立。

构造以下群距离。设 $M_k=2^{k!}$（$k\ge2$），令
$$
d(s,t)=\sup_{k\ge2}|\exp(2\pi i(s-t)/M_k)-1|.
$$
若 $d(s,t)=0$，则 $s-t\in M_k\mathbb Z$ 对所有 $k$ 成立，故 $s=t$；这是平移不变的群距离，并被常数倍的通常距离控制。$M_j$ 在该距离下趋于 $0$：$k\le j$ 的项为零，其余项最多为 $2\pi M_j/M_{j+1}\to0$。故此 Hausdorff 群拓扑严格较粗。取单位球 $W=\{d(t,0)<1/4\}$、$V=\{d(t,0)<1/2\}$；$W+W\subset V\ne\mathbb R$。对于固定 $k$，在 $(M_k/3,2M_k/3)$ 上第 $k$ 项大于 $1$，故该区间避开 $W$。长度趋于无穷，推翻间隙界。

**(c)** 上例也非预紧：令 $a_k=M_k/2$，则 $d(a_j,a_k)=2$（$j<k$ 时看第 $j$ 个坐标，因为 $M_j$ 整除 $M_k/2$）。如此无限个一致分离点排除任意小有限平移覆盖。但原假设确实排除局部紧性：若较粗群拓扑局部紧 Hausdorff，则 Baire 定理应用于由 $[-\epsilon/2,\epsilon/2]$ 的可数个平移所作的闭覆盖，得此区间有非空 $\mathcal C$ 内部。用其一个开子集作差，$[-\epsilon,\epsilon]$ 成为 $\mathcal C$ 邻域。对所有 $\epsilon$ 成立意味着两拓扑一致。

**(d)** 上述 $d$ 限制到 $\mathbb Z$，仍有 $M_j\to0$ 与无限一致分离的 $a_j$，因此给非离散而非预紧的反例。非局部紧性在任意非离散 Hausdorff 群拓扑下成立：若局部紧，则可数群为 Baire 空间，不能是可数个无内部的闭单点之并，故须有开单点，进而离散。

**(e)** 令 $\Gamma=\mathbb R$，把上例 $(\mathbb R,d)$ 等距嵌入以一致距离赋拓扑的圆周序列群，映射为 $t\mapsto(\exp(2\pi it/M_k))_k$。该序列群完备，因为一致 Cauchy 序列逐坐标收敛且收敛一致；取所示像的闭包为 $G$，故 $G$ 完备 Hausdorff。映射通常连续且单射，但 $M_j$ 的像趋于单位而 $M_j$ 不通常趋零，故非同构。其像含一致分离的 $a_j$ 的像，非相对紧，推翻本问断言。

**(f)** 取 $1=\alpha_1,\alpha_2,\ldots,\alpha_n$ 为有理线性无关实数，置 $f(t)=(\alpha_jt\bmod\mathbb Z)_j$。它连续，第一坐标使核元必须为整数，第二坐标的无理性进一步使核为零。若闭包为环面真闭子群，则由环面闭子群的特征标判据（VII §1 第 4 目）有非零整数向量 $m$ 在该子群上给平凡特征标；于是 $t\sum_jm_j\alpha_j\in\mathbb Z$ 对所有 $t$ 成立，强迫该和为零，违背无关性。因此像稠密。

---
