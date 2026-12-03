## 题面

设 $n \in \mathbf{N}$ 。我们用 $(x_1, \ldots, x_n)$ 表示 $\mathbf{R}^n$ 的典范基的对偶基。

**a)** 设 $c \geqslant 0$ 与 r > 0 是实数。存在在 $R^{n}$ 中 0 的开邻域 U 上定义且解析的函数 u 使得

$$
\left(r - \sum_ {j = 1} ^ {n - 1} x _ {j} - u\right) \partial_ {n} u - c r \sum_ {j = 1} ^ {n - 1} \partial_ {j} u = c r
$$

在 U 上成立，并且 $u(x,0)=0$ 对 $x\in\mathbf{R}^{n-1}$ （满足 $(x,0)\in\mathrm{U}$ ）。（先考虑 n=2 的情形。）

**b)** 设 U 是 $\mathbf{R}^{n}$ 中 0 的开邻域。设 $(a_{1},\ldots,a_{n-1},b)$ 是从 $\mathrm{U}\times\mathbf{R}$ 到 $\mathbf{C}$ 的一组函数，它们在 $(0,0)\in\mathrm{U}\times\mathbf{R}$ 的一个邻域中解析。我们用 Q 表示从 U 上解析函数所成的向量空间到其自身的映射，使得

$$
\mathrm{Q} (u) = \partial_ {n} u - \sum_ {j = 1} ^ {n - 1} a _ {j} (x _ {1}, \dots , x _ {n - 1}, u) \partial_ {j} u + b (x _ {1}, \dots , x _ {n - 1}, u).
$$

至多存在一个函数 $v$ ，它在 0 的开邻域 $V$ （含于 $U$ ）中定义且解析，使得 $Q(v) = 0$ 并且 $v(x,0) = 0$ 对所有 $x \in \mathbf{R}^{n-1}$ （满足 $(x,0) \in V$ ）。（验证这样的解 $v$ 在 0 处的泰勒展开的系数被唯一确定。）

**c)** 设 $f$ 与 $g$ 是 $\mathbf{C}[[z_1, \ldots, z_n]]$ 中的形式幂级数。称 $f$ 优控 $g$ ，并记作 $f \ll g$ ，如果

$$
f = \sum_ {\alpha \in \mathbf {N} ^ {n}} a _ {\alpha} z ^ {\alpha}, \qquad g = \sum_ {\alpha \in \mathbf {N} ^ {n}} b _ {\alpha} z ^ {\alpha}
$$

其中 $|a_{\alpha}| \leqslant b_{\alpha}$ 对所有 $\alpha \in \mathbf{N}^{n}$ 。若形式级数 g 在 $R^{n}$ 中 0 的一个邻域中收敛，则 f 亦然。

$d)$ 若存在在 0 的邻域中解析的一组函数 $(\widetilde{a}_1, \ldots, \widetilde{a}_{n-1}, \widetilde{b})$ ，使得 $a_j \ll \widetilde{a}_j$ 对 $1 \leqslant j \leqslant n-1$ 且 $b \ll \widetilde{b}$ （即在 0 处的相应泰勒展开满足这些条件的意义下），并且若方程

$$
\partial_ {n} v - \sum_ {j = 1} ^ {n - 1} \widetilde {a} _ {j} (x _ {1}, \dots , x _ {n - 1}, v) \partial_ {j} v + \widetilde {b} (x _ {1}, \dots , x _ {n - 1}, v) = 0
$$

关于未知函数 $v$ 在 0 的一个邻域中有解析解，则方程 $\mathrm{Q}(v) = 0$ 在 0 的一个邻域中有唯一的解析解。

**e)** 方程 $Q(v) = 0$ 存在唯一的在 0 的邻域中解析的解（“柯西–柯瓦列夫斯卡娅定理”）。

## 解答

写 $x'=(x_1,\ldots,x_{n-1})$、$t=x_n$、$S=\sum_{j<n}x_j$。

**(a)** 对 $n\ge1$，在原点附近选由下式确定、且当 $t=0$ 为零的解析根 $u$：
$$
(r-S)u-\frac n2u^2=cr t.
$$
原点处关于 $u$ 的偏导为 $r\ne0$，故可由解析隐函数定理取根；也可直接用二次公式。隐式求导给出
$$
u_t=\frac{cr}{r-S-nu},\qquad u_{x_j}=\frac{u}{r-S-nu}\quad(j<n).
$$
代入即得方程。当 $c=0$，取 $u=0$。当 $c>0$，二次公式与 $1-\sqrt{1-z}$ 的正系数展开还表明 $u$ 的 Taylor 系数非负：$u$ 是正系数的各项 $(cr t)^l(r-S)^{-(2l-1)}$ 之和。

**(b)** 将解写作 $v=\sum_{m\ge1}v_m(x')t^m$。将方程写成 $\partial_t v=\sum a_j(x',v)\partial_j v-b(x',v)$，则右端的 $t^m$ 系数只依赖 $v_1,\ldots,v_m$。故系数比较唯一确定 $(m+1)v_{m+1}$，从而形式解唯一。解析解由 Taylor 展开决定，故唯一性在芽的意义下成立，即两个局部解在某共同邻域上相同。初值 $v(x',0)=0$ 是这项唯一性及 (d,e) 所需的条件。

**(c)** 在正坐标取一个充分小的点，使非负系数幂级数 $g$ 收敛。对更小的多圆盘，$f$ 的绝对值级数逐项被 $g$ 在该点的级数控制。因此 $f$ 收敛并定义解析函数。

**(d)** 比较系数时，右端的无未知导数项须以非负级数取优控，故正确的优控方程是
$$
\partial_t w=\sum_{j<n}\widetilde a_j(x',w)\partial_j w+\widetilde b(x',w),
\qquad w(x',0)=0 .
$$
原题在把 $\widetilde b$ 移到左端时，符号应为负。由于优控系数全非负，从 (b) 的递推可先证明 $w$ 的形式系数非负，再逐级对每项应用三角不等式。乘积、空间导数及对零初值级数的复合都保持系数优控，故得到 $v\ll w$。若这个优控解解析，则由 (c) 原形式解也解析，且代入其收敛幂级数得到实际解。下问 (e) 的构造独立给出原方程的存在性，因此也给出题面字面蕴含；只是题面带正号的左端方程本身不能充当上述逐项优控。

**(e)** 取充分小的 $r>0$。由解析性和 Cauchy 估计，存在 $c$ 使 $a_j,b$ 的所有 Taylor 系数都被 $M(x',z)=cr/(r-S-z)$ 的对应系数控制。确实，前者有 $c r^{-d}$ 的界（$d$ 为总次数），而后者的相应系数至少为 $c r^{-d}$。取所有优控系数均为 $M$，则 (d) 的优控方程正是 (a) 的方程。由 (a) 有解析优控解，因而原方程有解析解，由 (b) 唯一。这就是题设零初值的 Cauchy–Kowalevski 定理。

---
