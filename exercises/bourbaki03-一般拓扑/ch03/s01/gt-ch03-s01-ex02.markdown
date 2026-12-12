## 题面

半拓扑群是指一个群 $\mathbf{G}$ ，带有一个拓扑，使得对每个 $a \in \mathbf{G}$ ，平移 $x \to ax$ 与 $x \to xa$ 都在 $\mathbf{G}$ 上连续，且对称 $x \to x^{-1}$ 在 $\mathbf{G}(*)$ 上连续。

a) 一个滤子 $\mathfrak{B}$ （在群 $\mathbf{G}$ 上）是 $e$ 的邻域滤子（在使 $\mathbf{G}$ 成为半拓扑群的一个拓扑中），当且仅当 $\mathfrak{B}$ 满足公理 $(\mathrm{GV}_{\mathrm{I}})$ 与 $(\mathrm{GV}_{\mathrm{III}})$ ，且滤子族

$$
\mathfrak {B} (x) = x. \mathfrak {B} = \mathfrak {B}. x \quad (x \in G)
$$

满足第一章 § 1 第 2 节的公理 $(\mathbf{V}_{\mathbf{IV}})$ 。

b) 若 G 是无限群，试证：以 $\varnothing$ 与 G 的有限子集的余集为开集的那个拓扑，使 G 成为一个非豪斯多夫的半拓扑群，其中 $\{e\}$ 是闭的，但与 G 的群结构不相容。

$^{*}c)$ 在 R 上定义一个比通常拓扑更细的拓扑，使 R 成为一个半拓扑群但不是拓扑群[考虑一个递减数列 $(r_{n})$ （诸数 >0 ，趋于 0），并取诸对称区间 ]-a, a[ 与点集 $\pm r_{n}$ 的余集的交）。 *

(*) 若 G 是局部紧的，这些条件蕴含 G 的拓扑与其群结构相容（第十章，§ 3，习题 25）。

## 解答

**a)** 英文原版列出 $(\mathrm{GV}_{\mathrm{II}})$（取逆保持滤子）而不是题面的 $(\mathrm{GV}_{\mathrm I})$（可缩小邻域使其平方落入给定邻域）。后一条件对半拓扑群一般不成立，见 b)。此外，准确的充分条件还要规定每个 $V\in\mathfrak B$ 都含 $e$，对应第一章的 $(\mathrm V_{\mathrm{III}})$；只靠原版所列的取逆、共轭和 $(\mathrm V_{\mathrm{IV}})$ 三项，不能推出它。

这些条件的必要性来自左、右平移、取逆及共轭都是同胚。反过来，滤子 $x\mathfrak B=\mathfrak Bx$ 已满足邻域系统的向上封闭、有限交及含 $x$ 条件，再加 $(\mathrm V_{\mathrm{IV}})$，故由邻域刻画确定一个拓扑。左、右平移分别把这些邻域滤子搬到平移后点的邻域滤子，取逆也如此，因为 $(xV)^{-1}=V^{-1}x^{-1}$。所以得到半拓扑群。若省去含 $e$ 条件，在 $(\mathbb R,+)$ 上取由 $(-\epsilon,\epsilon)\setminus\{0\}$ 生成的滤子。它对称、共轭不变，且每个穿孔邻域是所有充分靠近中心但不同于中心的点的通常邻域，因而 $x\mathfrak B$ 满足 $(\mathrm V_{\mathrm{IV}})$。它却不能成为任何拓扑的 $0$ 邻域滤子。

**b)** 任一双射保持余有限拓扑，故左、右平移及取逆均连续。单点闭，但两个非空开集必相交，所以不 Hausdorff。对任意两个余有限集 $U,V$ 和任意 $g\in G$，$U\cap gV^{-1}\ne\varnothing$，故 $g\in UV$，即 $UV=G$。因此无法把单位元的真邻域用两个邻域的乘积包在其中，乘法不连续。

**c)** 取严格递减的 $r_n>0$ 趋于零，设 $S=\{\pm r_n:n\ge1\}$，$B_\epsilon=(-\epsilon,\epsilon)\setminus S$。以 $x+B_\epsilon$ 为 $x$ 的基本邻域。若 $u\in B_\epsilon$、$u\ne0$，则 $u$ 在通常拓扑中有一个邻域包含于 $B_\epsilon$，因为 $S$ 的惟一聚点是 $0$；在 $u=0$ 时直接用 $B_\epsilon$。这验证了邻域公理，且各 $B_\epsilon$ 开。平移及取负保持该基，故为半拓扑群。它严格细于通常拓扑，因为 $B_1$ 含 $0$ 但不含任何通常的 $0$ 邻域。对任意 $\delta>0$，取足够小的 $r_n\in(-\delta,\delta)$。在非空开区间 $(-\delta,\delta)\cap(r_n-\delta,r_n+\delta)$ 中，避开可数集 $S\cup(r_n-S)$ 可选 $t$，于是 $t,r_n-t\in B_\delta$，而其和 $r_n\notin B_1$。故加法不连续。

---
