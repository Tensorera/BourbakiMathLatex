## 题面

设 A 是 $R^{n}$ 中的闭集，具有下列性质：对每个 $x \in R^{n}$，存在一点且仅一点 $y \in A$，使 $d(x, y) = d(x, A)$，其中 d 是欧氏距离。证明：A 是凸的。（用反证法，考察 A 中以 a、b 为端点且含一点 $c \in \complement A$ 的闭线段；存在一个以 c 为中心、含于 $\complement A$ 的闭球 B；考察包含 B 且其内部不与 A 相交的闭球 S 所成之集；证明这些球的半径上有界，并由此推出其中存在一个球 $S_{0}$，其半径 $\rho$ 尽可能大。然后证明 $S_{0}$ 只能与 A 交于一点，而这蕴含 B 中存在一个半径 $> \rho$ 的球，由此得出矛盾。）

## 解答

记最近点为 $P(x)$，距离为 $\delta(x)$. $P$ 连续：若 $x_j\to x$，则最近点 $P(x_j)$ 有界，其任何聚点在闭集 $A$ 中，且由距离函数的连续性必为 $P(x)$；有限维紧性遂得收敛。由分别用 $P(x)$ 与 $P(x+h)$ 作为另一中心的竞争点，得到
$$
2\langle x-P(x+h),h\rangle+\|h\|^2
\le \delta(x+h)^2-\delta(x)^2
\le 2\langle x-P(x),h\rangle+\|h\|^2 .
$$
故当 $\delta(x)>0$ 时，$\delta$ 可微，梯度为 $(x-P(x))/\delta(x)$。

若存在 $a,b\in A$ 与 $c=(1-\lambda)a+\lambda b\notin A$，$0<\lambda<1$，取 $0<r<\delta(c)$。考察中心 $x$、半径 $R$ 满足 $\|x-c\|+r\le R\le\delta(x)$ 的球。它们正是包含闭球 $\overline B(c,r)$ 且内部不遇 $A$ 的球。由
$$
R^2\le(1-\lambda)\|x-a\|^2+\lambda\|x-b\|^2
=\|x-c\|^2+\lambda(1-\lambda)\|a-b\|^2
$$
和 $\|x-c\|\le R-r$，知 $R$ 一致有界，故可行 $(x,R)$ 构成非空紧集，在 $(x_*,R_*)$ 处取得最大半径，必有 $R_*=\delta(x_*)>0$。

设 $u=(x_*-P(x_*))/R_*$。沿 $x_*+t u$ 移动，$\delta$ 的导数为 $1$，所以距离变大。若原先 $\|x_*-c\|+r<R_*$，移动充分小仍可行。若等号成立，因 $r<\delta(c)$ 知 $x_*\ne c$，且 $(x_*-c)/\|x_*-c\|\ne u$；否则 $P(x_*)$ 恰在 $\overline B(c,r)$ 的边界，与该球和 $A$ 不交矛盾。因此
$$
\left.\frac{d}{dt}\right|_{0}\bigl(\delta(x_*+t u)-\|x_*+t u-c\|-r\bigr)>0 .
$$
小的正移动也可行，且最大许可半径增大。两种情形均矛盾，故 $A$ 凸。

---
