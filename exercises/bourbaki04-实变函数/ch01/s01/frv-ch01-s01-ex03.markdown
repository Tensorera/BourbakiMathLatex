## 题面

设 $\mathcal{C}(\mathrm{I})$ 是定义在紧区间 $\mathrm{I} = [a,b]$（含于 $\mathbf{R}$）上的连续实值有限函数所成的完备空间，并给 $\mathcal{C}(\mathrm{I})$ 赋予一致收敛拓扑（Gen.~Top., X, p.~277）。设 A 是 $\mathcal{C}(\mathrm{I})$ 中由满足如下条件的函数 $x$ 组成的子集：至少存在一点 $t\in [a,b[$（依赖于函数 $x$），使函数 $x$ 在该点有有限的右导数。证明 A 是 $\mathcal{C}(\mathrm{I})$ 中的瘦集（Gen.~Top., IX, p.~192），因而其余集，即在 $[a,b[$ 的任何一点都没有有限右导数的连续函数所成之集，是 $\mathcal{C}(\mathrm{I})$ 的一个贝尔子空间（Gen.~Top., IX, p.~192）。（设 $\mathrm{A}_n$ 是由这样的函数 $x\in \mathcal{C}(\mathrm{I})$ 组成的集：至少存在 $t$ 的一个值，满足 $a\leqslant t\leqslant b - 1 / n$（且依赖于 $x$），使得 $|x(t') - x(t)|\leqslant n|t' - t|$ 对 $t'$ 的每个满足 $t\leqslant t'\leqslant t + 1 / n$ 的值都成立。证明每个 $\mathrm{A}_n$ 都是 $\mathcal{C}(\mathrm{I})$ 中的闭的无处稠密集：注意在 $\mathcal{C}(\mathrm{I})$ 中每个球都含有一个在 $[a,b[$ 上具有有界右导数的函数；另一方面，对每个 $\varepsilon >0$ 和每个整数 $m > 0$，I 上存在一个连续函数，它在 $[a,b[$ 的每一点都有有限右导数，使得对一切 $t\in [a,b[$ 有 $|y(t)|\leqslant \varepsilon$ 与 $|y_r'(t)|\geqslant m$。）

## 解答

有限右导数在某点存在，就使该点的右差商在足够短的区间中有共同界，故 $A\subset\bigcup_n A_n$。每个 $A_n$ 闭：若 $x_j\to x$ 一致，选其见证 $t_j\in[a,b-1/n]$，沿子列 $t_j\to t$。对每个 $0\le h\le1/n$，在 $t_j,t_j+h$ 套用不等式并取极限，即得 $x$ 的见证 $t$。

给定一个非空一致开球，先在其中取一条分段仿射线 $u$，其右导数有界，设模不超过 $M$。加入一个振幅任意小、折线斜率交替为 $m$ 与 $-m$ 的三角波 $v$，周期取得足够小以保持在开球内，且 $m>M+n$。其右导数在每一点（包括折点）都存在且模为 $m$，于是 $u+v$ 的右导数的模处处大于 $n$，故不属于 $A_n$。所以 $A_n$ 无处稠密。

$C(I)$ 完备，故诸 $A_n$ 的补的交是稠密 $G_\delta$，自身为 Baire 空间。它包含于 $C(I)\setminus A$，并在后者中稠密。含有稠密 Baire 子空间的空间仍为 Baire，因为一列稠密开集限制到该子空间仍稠密开，在那里用 Baire 性再取回稠密结论。

---
