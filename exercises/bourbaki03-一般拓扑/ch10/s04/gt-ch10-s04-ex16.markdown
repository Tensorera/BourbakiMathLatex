## 题面

¶ 我们保留习题 15 的假设与记号。

a) 设 a 是环 A 中的闭理想。证明：在商环 A/a 中，A 中函数 $f \geqslant 0$ 的典范像所成之集 P，是关于某个使 A/a 成为格序环的序的、元素 $\geqslant 0$ 所成之集[利用习题 15 e) 注意：若 f 与 g 属于 a，则 $|f| + |g|$ 以及每个函数 $h \in A$ （它使 $|h| \leqslant |f|$ ）也属于 a。常值函数所成之集在 A/a 中的典范像作为一个有序域同构于 R。

b) 特别地，对每个 $x \in \beta X$ ，域 $\mathrm{A}/\Im(x)$ 典范地赋有一个有序域结构。称极大理想 $\Im(x)$ 为实的，如果 $\mathrm{A}/\Im(x)$ 同构于 R；否则称为超实的。$\Im(x)$ 是超实的，其充分必要条件是：$x \in \beta X - X$ 且存在单位 $f \in A$ 使 $\lim_{y \to x, y \in X} f(y) = 0$ 。由此推出：A 的所有极大理想都是实的，当且仅当 X 是伪紧的（第 IX 章，§1，习题 21）。

c) 对每个 $x \in \beta\mathbf{X}$ ，设 $\varphi_x$ 是典范同态 $\mathbf{A} \to \mathbf{A}/\Im(x)$ 。为使 $\varphi_x(f)$ 是 $\geqslant 0$ 的（在 $\mathbf{A}/\Im(x)$ 中），必须且只需存在 $g \in \Im(x)$ 使 $f(y) \geqslant 0$ 在 $\overline{g}^{-1}(0)$ 中成立[注意关系 $\varphi_x(f) \geqslant 0$ 等价于 $f \equiv |f|\pmod{\Im(x)}$ ]。为使 $\varphi_x(f)$ 是 $>0$ 的，必须且只需存在 $g \in \Im(x)$ 使 $f(y) > 0$ 在 $\overline{g}^{-1}(0)$ 中成立。[注意：若 $f \notin \Im(x)$ ，则存在 $g \in \Im(x)$ 使 $\overline{f}^{-1}(0) \cap \overline{g}^{-1}(0) = \emptyset$ （利用习题 15）。]

d) 证明：若 $\Im(x)$ 是超实的，则域 $\mathbf{A}/\Im(x)$ 在 $\mathbf{R}$ 上的超越次数至少等于 $\mathfrak{c}=\operatorname{Card}(\mathbf{R})$ 。[设 $f>0$ 是 $\mathbf{A}$ 的单位，使 $\varphi_x(f)=u$ 关于 $\mathbf{R}$ 是无穷大。证明：当 $r$ 跑遍 $\mathbf{R}$ 在 $\mathbf{Q}$ 上的一个基（由数 $>0$ 组成）中的元素时，元素 $\varphi_x(f^r)$ （ $\mathbf{A}/\Im(x)$ 的）是代数无关的。]

\* e) 对每个点 $a = (a_{1}, \ldots, a_{n}) \in \mathbb{R}^{n}$ ，用 $f_{a}(\mathbf{X})$ 表示多项式 $\mathbf{X}^{n} + a_{1}\mathbf{X}^{n-1} + \cdots + a_{n}$ 。对每个实数 $\xi$ ，令 $\nu(\xi)$ 为零点 $z$ （ $f_{a}$ 在 $\mathbf{C}$ 中的）中使 $\mathrm{R}(z) = \xi$ 者的重数之和；又对每个整数 $k$ （它使 $\mathrm{i} \leqslant k \leqslant n$ ），令 $\rho_{k}(a)$ 为最小的实数 $\xi$ ，使得 $\sum_{\eta \leqslant \xi} \nu(\eta) \geqslant k$ 。证明每个函数 $\rho_{k}$ 都在 $\mathbb{R}^{n}$ 上连续（利用鲁歇定理）。

f) 证明：对每个 $x \in \beta X$ ，有序域 $A/\Im(x)$ 是实闭的。[设 $F(X) = X^{n} + f_{1}X^{n-1} + \cdots + f_{n}$ 是系数在 A 中的奇数次多项式；函数 $g_{k}(y) = \rho_{k}(f_{1}(y), \ldots, f_{n}(y))$ （其中 $\rho_{k}$ 是 e) 中定义的函数）在 X 上连续，且对每个 $y \in X$ 存在指标 k 使 $F(g_{k}(y)) = 0$ ；由此推出乘积 $F(g_{1}) \cdots F(g_{n})$ 属于 $\Im(x).]$ *

g) 设 X 是无限离散空间，$y \to F_y$ 是 X 到 X 的有限子集所成之集上的一个双射；对每个 $z \in X$ ，令 $M_z$ 为一切 $y \in X$ 中使 $z \in F_y$ 者所成之集；这些集构成 X 上一个滤子 F 的基。设 x 是 $\beta X$ 中的点，使 X 上对应的超滤子（第 I 章，§9，习题 27）比 F 细。设 B 是 A 的子集，使 Card (B) ≤ Card (X)，并设 $y \to g_y$ 是满射 $X \to B$ 。对每个 $z \in X$ ，令 $f(z) = \mathrm{i} + \sup_{y \in \mathbb{F}_z} g_y(z)$ 。证明 $f(z) > g_y(z)$ 对一切 $z \in M_y$ 成立，并由此推出 $\varphi_x(f) > \varphi_x(g_y)$ 对一切 $y \in Y$ 成立[利用 c)]。由此得出结论：Card $A/\Im(x)$ > Card X。

## 解答

---
