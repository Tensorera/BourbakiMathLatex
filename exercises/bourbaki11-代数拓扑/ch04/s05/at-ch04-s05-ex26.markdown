## 题面

在数值平面 $\mathbf{R}^2$ 中，令 $\mathrm{D}_0$ 为中心为 $(0,0)$、半径为 1 的圆盘，令 $\mathrm{C}_0$ 为其边界；置 $a_0 = (-1,0)$。令 $g$ 是满足 $\geqslant 1$ 的自然整数，令 $r$ 是严格正实数，令 $(v_1,\ldots,v_g)$ 是实数序列，满足 $r < \inf (v_{1} + 1,(v_{2} - v_{1}) / 2,\dots,(v_{g} - v_{g - 1}) / 2,1 - v_{g})$。对于所有 $j\in \{1,\ldots,g\}$，记 $\mathrm{D}_j$ 为中心为 $(0,v_j)$ 的闭圆盘

半径为 $r$，并令 $\mathrm{C}_j$ 为中心为 $(0,v_j)$、半径为 $r$ 的圆；再置 $a_{j}=(-r,v_{j})$。令 X 为空间 $\mathrm{D}=\bigcup_{j=1}^{g}\mathring{\mathrm{D}}_{j}$。

对每个 $j \in \{1, \ldots, j\}$，令 $u_j$ 为 $\varpi(\mathrm{X})$ 中一条起点为 $a_0$、终点为 $a_j$ 且像为线段 $[a_0, a_j]$ 的道路的道路类；也记 $c_j \in \pi_1(\mathrm{X}, a_j)$ 为由 $t \mapsto (-r \cos(2\pi t), -r \sin(2\pi t) + v_j)$ 给出的圈的道路类，并令 $\gamma_j = u_j c_j u_j^{-1}$。

**a)** 令 $\gamma_{0}$ 为 X 中由 $t \mapsto (-\cos(2\pi t), -\sin(2\pi t))$ 给出的圈的道路类。证明有 $\gamma_{0} = \gamma_{1} \ldots \gamma_{g}$。

**b)** 证明从以 $x_{1},\ldots,x_{j}$ 为生成元的自由群到 $\pi_{1}(X,a_{0})$ 的唯一同态（将 $x_{j}$ 映为 $\gamma_{j}$）是群同构。（将范坎彭定理应用于 X 与半平面 $R_{+}\times R$ 和 $R_{-}\times R$ 的交所定义的覆盖。）

**c)** 令 $f \colon \mathrm{X} \to \mathbf{R}_+$ 是连续函数，满足 $f^{-1}(0) = \bigcup_{j=0}^{g} \mathrm{C}_j$，令 Y 为 $\mathbf{R}^3$ 中的点 $(x, y, z)$ 所成的子空间，这些点满足 $z^2 = f(x, y)$。记 $i_+$（分别为 $i_-$）为从 X 到 Y 的连续映射，分别由 $(x, y) \mapsto (x, y, \sqrt{f(x, y)})$（分别由 $(x, y) \mapsto (x, y, -\sqrt{f(x, y)})$）给出。对于 X 中的每个道路类 $\gamma$，在 $\varpi(\mathrm{Y})$ 中定义道路类 $\gamma^+ = (i_+)_{*}(\gamma)$ 和 $\gamma^- = (i_-)_*(\gamma)$。

对于每个 $j \in \{1, \ldots, g\}$，最后在 $\pi_1(Y, a_0)$ 中定义元素 $\delta_j = u_j^+ u_j^-$。证明有关系 $\gamma_j^+ \delta_j = \delta_j \gamma_j^-$（$1 \leqslant j \leqslant g$），以及 $\gamma_1^+ \ldots \gamma_g^+ = \gamma_1^- \ldots \gamma_g^-$。

**d)** 令 $\varphi$ 为从具有 2g 个生成元 $x_{1},\ldots ,x_{g},y_{1},\ldots ,y_{g}$ 的自由群到 $\pi_1(\mathrm{Y},a_0)$ 的唯一同态，它把 $x_{j}$ 映为 $\gamma_j^+$，把 $y_{j}$ 映为 $\delta_{j}$。证明同态 $\varphi$ 是满射，且其核是包含元素

$$
(x _ {1} ^ {- 1} y _ {1} x _ {1}) (x _ {2} ^ {- 1} y _ {2} x _ {2}) \dots (x _ {g} ^ {- 1} y _ {g} x _ {g}) (y _ {1} \dots y _ {g}) ^ {- 1}.
$$

（将范坎彭定理应用于 Y 与半空间 $R^{2} \times R_{+}$ 和 $R^{2} \times R_{-}$ 的交所定义的覆盖。）

**e)** 令 $\varphi'$ 为从具有 2g 个生成元 $x_1, \ldots, x_g, y_1, \ldots, y_g$ 的自由群到 $\pi_1(Y, a_0)$ 的唯一同态，对于每个 $j$，它把 $x_j$ 映为

$$
(\gamma_ {1} ^ {+} \dots \gamma_ {j - 1} ^ {+}) ^ {- 1} \delta_ {j} (\gamma_ {1} ^ {+} \dots \gamma_ {j - 1} ^ {+})
$$

并把 $y_{j}$ 映为 $\gamma_{j}^{+}$。证明同态 $\varphi'$ 是满射，且其核是包含元素

$$
\left(x _ {1} ^ {- 1} y _ {1} ^ {- 1} x _ {1} y _ {1}\right) \dots \left(x _ {g} ^ {- 1} y _ {g} ^ {- 1} x _ {g} y _ {g}\right).
$$

## 解答

---
