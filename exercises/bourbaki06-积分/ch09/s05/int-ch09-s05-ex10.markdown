## 题面

设 T 是一个完全正则空间；用 S 表示 T 上满足下列性质的实函数 $f \geqslant 1$ 所成的集合：对每个实数 c，使 $f(t) \leqslant c$ 的 T 的点 t 所成的集合是紧的。 对每个 $f \in S$，用 $\mathcal{M}_f$ 表示 T 上有界测度 $\mu$（满足 $|\mu|^{\bullet}(f) \leqslant 1$）所成的集合。

**a)** 为使 $\mathcal{M}^{b}(T)$ 的子集 H 满足 Prokhorov 条件，必要且充分的是存在 $f \in S$，使得 $H \subset M_{f}$（对必要性，取 f 形如 $c(1 + \sum_{n \geqslant 1} n \cdot f_{n})$，其中 $f_{n}$ 是这样的集合 $U_{n}$ 的特征函数：$\mathrm{T} - \mathrm{U}_n$ 是紧的，且 $\sup_{\mu \in \mathbf{H}} |\mu|^{\bullet} (\mathrm{U}_n) \leqslant 2^{-n}$。

**b)** 假设 T 是局部紧的。为使 $\mathcal{M}^{b}(T)$ 的子集 H 是相对紧的（对紧拓扑），必要且充分的是存在连续函数 $f \in S$，使得 $H \subset M_{f}$。

**c)** 设 C 是 $\mathcal{M}_{+}^{b}(\mathrm{T})$ 中一个闭凸锥。证明 $\mathrm{C} \cap \mathcal{M}_{f}$ 对每个 $f \in \mathcal{S}$ 都是 C 的一个帽（TVS, II, §7, No. 2, Def. 3），并由此推出 C 是它的帽的并。用 E 表示 C 的极端生成元的并。假设 T 是 Souslin 空间。证明对每个 $\pi \in \mathrm{C}$，存在 $\mathcal{M}_{+}^{b}(\mathrm{T})$ 中包含于 E 的一个 Borel 子集 B 与 B 上一个总质量为 1 的正测度 P，使得 $\pi = \int_{\mathrm{B}} \mu d\mathrm{P}(\mu)$（应用 Choquet 积分表示定理）。

## 解答

**a)** 若有 $H\subset\mathcal M_f$，因 $f\ge1$，总变差质量至多为 1。由 $K_c=\{f\le c\}$ 紧，另有 $|\mu|(T\setminus K_c)\le1/c$，给出 Prokhorov 条件。

反向如坚持 $f$ 是有限实值，原说法至少还须假设 $T$ 为 $\sigma$ 紧。任一这样的 $f$ 意味着 $T=\bigcup_n\{f\le n\}$，而一个不可数离散空间上的单个 Dirac 测度已经满足 Prokhorov 条件。可修正为允许 $f:T\to[1,+\infty]$，或另加 $T$ 为 $\sigma$ 紧。为证之，选递增紧集 $K_n$ 使 $\sup_{\mu\in H}|\mu|(T\setminus K_n)\le2^{-n}$。在 $\sigma$ 紧的版本可顺便令它们覆盖 $T$。置
\[
v=1+\sum_{n\ge1}n\,\mathbf1_{T\setminus K_n}.
\]
它下半连续，且 $\{v\le c\}$ 闭并包含于任一 $n>c$ 的 $K_n$，故紧。它在 $\bigcup_n K_n$ 上有限；若允许扩展值，余下取 $+\infty$。由单调积分，$\sup_{\mu\in H}|\mu|^\bullet(v)$ 至多为统一的总变差质量上界加 $\sum n2^{-n}$。设 $L$ 是这个有限上界与 1 的较大者。为了保持题给的要求 $f\ge1$，直接按比例缩小虽可能低于 1，但可在需要时用 $\max(1,v/L)$。若题面确切要求积分阈值为 1，仍须注意质量的归一化：例如 $H=\{2\delta_t\}$ 已含质量 2，不存在所需 $f$。正确的无归一化断言是 $\sup_H|\mu|^\bullet(f)<\infty$，或将 $H$ 同时缩放一个共同正数后再放入某 $\mathcal M_f$。

**b)** 即使忽略常数归一化，一般局部紧性也不足以给有限连续 $f$，同样可用不可数离散空间上的单个 Dirac 测度。任意局部紧空间上，对复测度还不能仅从相对紧性推得统一变差紧性。反例是序数空间 $T=[0,\omega_1)$。对每个非零后继序数 $\alpha$ 取 $\delta_\alpha-\delta_{\alpha+1}$，再添入 0，得到紧集：它是紧空间 $[0,\omega_1]$ 的连续像，把各极限序数与两个端点送到 0，其余按所给公式。确实趋于某个可数极限序数时，两点趋向同一个极限；任一连续实函数在 $[0,\omega_1)$ 某个尾部恒定，所以在 $\omega_1$ 处也连续。后一事实由如下方式见得：若对固定 $\varepsilon>0$ 每个尾部都能找两点使函数值之差至少 $\varepsilon$，递归选取相继的这样的点，其可数上确界处的连续性给出矛盾。再对可数个 $\varepsilon\downarrow0$ 取上确界就得恒定。每个 $T$ 中紧集序数有界，故上述测度的变差可完全逃出任一给定紧集。

若 $T$ 局部紧且 $\sigma$ 紧，则相对紧的复测度族确实满足 Prokhorov 条件。总变差一致有界由对 Banach 空间 $\mathcal C^b(T)$ 的一致有界原理得到。若统一紧性失败，就可沿递增紧穷竭 $K_n$ 选 $\mu_n\in H$ 及 $f_n\in\mathcal K(T)$，使 $\|f_n\|_\infty\le1$，$\operatorname{supp}f_n\subset T\setminus K_n$，且 $|\mu_n(f_n)|\ge\varepsilon>0$。每步把该支集放进 $\operatorname{int}K_{n+1}$；$f_n$ 的选取来自 $T\setminus K_n$ 上变差的连续紧支集测试公式。于是这些支集两两不交且局部有限。映射 $\theta\mapsto(\theta(f_n))_n$ 取值于 $\ell^1$，并对两边的弱拓扑连续，因为对于 $b\in\ell^\infty$，$\sum_n b_nf_n$ 是有界连续函数。其像前述相对紧集后仍弱相对紧，而弱紧的 $\ell^1$ 集合具有一致小尾。可直接见后一性质：若某个序列尾部持续有正质量，先取坐标逐点收敛子序列，弱紧性迫使该子序列弱收敛至同一坐标极限；若范数仍不收敛，就进一步选一列并把其差的主要质量分别截在依次不交的有限坐标块，对每块以对应项的复符号配成一个有界序列，得到一个配对始终远离 0 的 $\ell^\infty$ 测试，矛盾。特别各坐标必须一致趋零，与 $|\mu_n(f_n)|\ge\varepsilon$ 矛盾。

反过来 Prokhorov 给出相对紧性，并可在局部紧 $\sigma$ 紧空间上把 **a)** 的控制函数取得连续：取 $K_n$ 还满足 $K_n\subset\operatorname{int}K_{n+1}$，取连续 $0\le u_n\le1$，在 $K_n$ 为零，在 $T\setminus\operatorname{int}K_{n+1}$ 为一。则 $v=1+\sum_n n u_n$ 是局部有限的连续函数，具有紧子水平集，积分仍有上述统一有限上界。这证明经 **a)** 所述常数修正后的版本。

**c)** 对每个给定的 $f$，$D=C\cap\mathcal M_f$ 是凸且闭的，因为 $\mu\mapsto\mu^\bullet(f)$ 在正测度上为下半连续的仿射函数；允许扩展值时它是非负线性的扩展。由 **a)** 的充分性以及 Prokhorov，$D$ 紧。其在 $C$ 中的补集由 $\mu^\bullet(f)>1$ 给出，仍凸，故 $D$ 为帽。任意 $\pi\in C$ 都在某一帽内：对 $H=\{\pi\}$，用 **a)** 的扩展值紧子水平函数 $v$ 得到 $\pi^\bullet(v)<\infty$，再用帽 $C\cap\{\mu:\mu^\bullet(v)\le\max(1,\pi^\bullet(v))\}$。这也处理了原文 $\mathcal S$ 为空时不能只靠题列帽的情形。

现在设 $T$ 为 Souslin。它有可数网络，因而在完全正则条件下存在可数个有界连续函数分离点：对每对可用有界连续函数分开其值域的网络集，选一个这样的函数；任意两点由完全正则性和网络公理被其中一对分开。用这一族把 $T$ 连续单射入 $[0,1]^{\mathbb N}$（各函数先归一化）。像测度映射是单射，因为任一紧集的像紧，其原像恰为原紧集；所以像测度相等意味着原测度在所有紧集上一致。目标空间的连续函数有可数稠密集，其拉回的可数测试函数因此分离原测度。取一个包含 $\pi$ 的上述紧帽 $D$，这些测试坐标使 $D$ 与一个可度量紧空间同胚。

在该可度量紧凸帽上，用 Choquet 定理把 $\pi$ 表为承载在 $\operatorname{Ext}(D)$ 上的概率测度之重心。极点集在 $D$ 中为 Borel：非极点是对各个 $m$，由一对距离至少 $1/m$ 的点取中点所得的紧集之可数并。每个非零极点位于 $C$ 的一条极端射线上：若其 $v$ 积分小于截断阈值，则可沿射线用两不同倍数取平均；若积分等于阈值，把任意正锥分解的两项分别归一化到阈值，则极点条件强迫它们均在同一射线上。于是取 $B=\operatorname{Ext}(D)\subset E$（极端射线含其原点），便有 $\pi=\int_B\mu\,dP(\mu)$，按每个有界连续测试函数理解。若 $C=\{0\}$，结论是 $\pi=0$ 由 $\delta_0$ 表示，并按此平凡情形将 $0$ 纳入 $E$；若把空射线族的并严格定义为空，必须单列这一情形。

---
