## 题面

**第 15 题** ¶

设 X 是完全正则拓扑空间，βX 是它的 Stone-Čech 紧化（《一般拓扑学》第 IX 章 § 1 习题 7）。对所有 $x \in \mathbf{X}$ ，用 $\mathfrak{J}(x)$ 表示环 $\mathcal{C}(\mathbf{X}; \mathbf{R})$ 中由那些 $f \in \mathcal{C}(\mathbf{X}; \mathbf{R})$ 组成的极大理想（对这些 f，$x$ 属于 X 的子集 $\bar{f}^1(0)$ 在 X 中的闭包）（《一般拓扑学》第 X 章 § 4 习题 15）；用 $\mathfrak{U}(x)$ 表示由那些 $f \in \mathcal{C}(\mathbf{X}; \mathbf{R})$ 组成的理想（对这些 f，$\bar{f}^1(0)$ 是 $x$ 在 X 中的某个邻域在 X 上的迹）；$\mathfrak{U}(x)$ 等于它的根。

理想 $\mathfrak{a}$ （ $\mathfrak{C}(\mathbf{X};\mathbf{R})$ 的）称为孤立的（相应地，绝对孤立的），如果对所有 $f\geqslant 0$ （ $\mathfrak{a}$ 中的），每个 $g$ （满足 $0\leqslant g\leqslant f$ （相应地，$|g|\leqslant f$ ）的）都属于 $\mathfrak{a}$ （参见《代数》第 IV 章 §1 习题 4）；这时 $\mathcal{C}(\mathbf{X};\mathbf{R}) / \mathfrak{a}$ 具有一个与其环结构相容的序结构（相应地，格序结构），并且其 $\geqslant 0$ 的元素是模 $\mathfrak{a}$ 的类：即 $\geqslant 0$ 的元素（ $\mathcal{C}(\mathbf{X};\mathbf{R})$ 中的）的类（同上）。

**(a)** 证明理想 $\mathfrak{a}$ （ $\mathcal{C}(\mathbf{X};\mathbf{R})$ 的、等于其自身的根的）是绝对孤立的（若 $f\in \mathfrak{a}$ 且 $|g|\leqslant |f|$ ，考虑当 $f(x) = 0$ 时等于 0、否则等于 $(g(x))^2 /f(x)$ （此时 $f(x)\neq 0$ ）的函数）。在这种情形，为使 $\mathcal{C}(\mathbf{X};\mathbf{R}) / \mathfrak{a}$ 是全序的，充分必要条件是 $\mathfrak{a}$ 为素理想；这时 $\mathcal{C}(\mathbf{X};\mathbf{R}) / \mathfrak{a}$ 的素理想集按包含关系是全序的。

**(b)** 为使孤立理想 $\mathfrak{a}$ （ $\mathcal{C}(\dot{\mathbf{X}};\mathbf{R})$ 的）满足 $\mathcal{C}(\mathbf{X};\mathbf{R}) / \mathfrak{a}$ 是全序的，必要的是 $\mathfrak{a}$ 含于唯一的极大理想 $\mathfrak{J}(x)$ 之中，且这时 $\mathfrak{a}$ 必然包含 $\mathfrak{U}(x)$ ；充分的是 $\mathfrak{a}$ 包含一个素理想，这时 $\mathfrak{a}$ 是绝对孤立的（注意这时关系 $fg = 0$ 蕴含 $f\in \mathfrak{a}$ 或 $g\in \mathfrak{a}$ ）。

**(c)** 取 $\mathbf{X} = \mathbf{R}$ ，$x = 0$ ；证明由函数 $t \mapsto |t|$ 生成的主理想含于 $\mathfrak{J}(0)$ 且包含 $\mathfrak{U}(0)$ ，但不是孤立的；由恒等映射 $t \mapsto t$ 生成的主理想含于 $\mathfrak{J}(0)$ ，包含 $\mathfrak{U}(0)$ ，并且是孤立的但不是绝对孤立的。

**(d)** 证明若 $\mathfrak{p}$ 与 $\mathfrak{q}$ 是 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 中两个素理想，则 $\mathfrak{pq} = \mathfrak{p} \cap \mathfrak{q}$ （特别地，$\mathfrak{p}^2 = \mathfrak{p}$ ），并且 $\mathfrak{p} + \mathfrak{q}$ 是素的或等于 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 。（若 $\mathfrak{p} + \mathfrak{q} \neq \mathcal{C}(\mathbf{X};\mathbf{R})$ ，注意 $\mathfrak{p} + \mathfrak{q}$ 是绝对孤立的且等于它的根，然后利用 (a)。）

**(e)** 为使 $\mathfrak{U}(x)$ 是素的，充分必要条件是：对每个函数 $f\in\mathcal{C}(\mathbf{X};\mathbf{R})$ ，在 $\beta\mathbf{X}$ 中，两个集合 $\bar{f}^{-1}\left([0,+\infty[),\bar{f}^{-1}([- \infty,0])\right)$ 之一的闭包是 $x$ 的邻域。由此推出一个使 $\mathfrak{U}(x)$ 是素的但非极大的例子（考虑与一个非平凡超滤子相伴的拓扑空间；参见《一般拓扑学》第 I 章 § 6 第 5 节）。

**(f)** 设 $x \in \mathbf{X}$ 。为使 $\mathfrak{U}(x) = \mathfrak{J}(x)$ ，充分必要条件是 $x$ 在 $\mathbf{X}$ 中的邻域的每个可数交仍是 $x$ 在 $\mathbf{X}$ 中的邻域。（参见《一般拓扑学》第 I 章 § 7 习题 7。）

**(g)** 证明 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 典范地等同于 $\mathcal{C}^{\infty}(\mathbf{X};\mathbf{R})$ 的全分式环。

## 解答

---
