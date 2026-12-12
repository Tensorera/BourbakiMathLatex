## 题面

设 $\mathrm{T}$ 是一个交换幺半群（A, I, § 2.1），带有一个预序关系 $x \leqslant y$，使得若 $x \leqslant y$，则 $x + z \leqslant y + z$ 对一切 $z \in \mathrm{T}$ 成立。一个映射 $f$（$\mathrm{T}$ 到 $\mathbf{R} \cup \{-\infty\}$ 中的）称为加性的（相应地，次加的、超加的），如果我们有

$$
f (x + y) = f (x) + f (y) \quad (\text { resp. } f (x + y) \leqslant f (x) + f (y), \quad \text { resp. } f (x + y) \geqslant f (x) + f (y))
$$

对任意的 $x, y$（$\mathbf{T}$ 中的）。

**a)** 若 $g$ 在 $\mathbf{T}$ 中是次加的且递增的，则函数 $h(x) = \inf_{n > 0} g(nx) / n$ 是次加的且递增的；我们有 $h \leqslant g$，且 $h(0) = 0$ 若 $g(0) \geqslant 0$。

**b)** 在同样的假设下，再设存在两个元素 $x_{1}, x_{2}$（$T$ 的）与两个实数 $\xi_{1}, \xi_{2}$，使 $\xi_{1} < g(x_{1}), \xi_{2} < g(x_{2})$ 且 $g(x_{1} + x_{2}) < \xi_{1} + \xi_{2}$。设 $y_{1}, y_{2}, z_{1}, z_{2}$ 是属于 $T$ 的四个元素，$n_{1}, n_{2}$ 是两个整数 $\geqslant 0$，并设 $\alpha_{1}, \alpha_{2}$ 是两个实数，使得

$$
\begin{array}{l} n _ {1} \xi_ {1} + g (z _ {1}) <   \alpha_ {1}, y _ {1} \leqslant n _ {1} x _ {1} + z _ {1} \\ n _ {2} \xi_ {2} + g (z _ {2}) <   \alpha_ {2}, y _ {2} \leqslant n _ {2} x _ {2} + z _ {2}. \end{array}
$$

证明：此时有 $g(n_2y_1 + n_1y_2) < n_2\alpha_1 + n_1\alpha_2$。

**c)** 设 $\omega$ 是 T 上的一个超加函数，满足 $\omega(0) = 0$，并设 $\Omega$ 是 T 上的一个递增次加函数，满足 $\omega(x) \leqslant \Omega(x)$ 在 T 中成立。证明：存在 T 上的递增加性函数 $f$，使 $\omega(x) \leqslant f(x) \leqslant \Omega(x)$ 在 T 中成立。（注意：递增次加函数 $g$（T 上的、使 $\omega(x) \leqslant g(x) \leqslant \Omega(x)$ 在 T 中成立的）所成之集，对关系 $\geqslant$ 而言是非空的且归纳的，取该集的一个极小元素作为 $f$；利用 $a$ ) 证明 $f(0) = 0$。为证不可能存在 T 的元素对 $(x_1, x_2)$，使 $f(x_1 + x_2) < f(x_1) + f(x_2)$，注意：若 $\xi_j \in \mathbf{R}$，且 $h_j(x) = \inf(n\xi_j + f(y))$，其中 $n$ 取遍整数 $\geqslant 0$ 之集，而 $y$ 取遍 T 中使 $x \leqslant nx_j + y$ 的元素所成之集，则 $h_j$ 在 T 中递增且次加（$j = 1, 2$），$h_j(x_j) \leqslant \xi_j$，且 $h_j(x) \leqslant f(x)$ 对一切 $x \in T$ 成立。然后利用 $f$ 的定义与 $b$ ) 得出矛盾。）

## 解答

**a)** 对每个 $x$，$n\mapsto g(nx)$ 是次加序列，故由次加序列引理 $g(nx)/n$ 的极限等于其下确界（允许 $-\infty$）。证明该引理的方法是把 $n$ 以任意固定的正整数 $m$ 作商余分解，用次加性得上极限至多 $g(mx)/m$；若某项为 $-\infty$，其后的所有项也为 $-\infty$。令 $n\to\infty$ 于
$$
g(n(x+y))\le g(nx)+g(ny)
$$
得 $h$ 次加，递增同理直接比较；$n=1$ 给出 $h\le g$。若 $g(0)\ge0$，则 $h(0)=\inf_{n\ge1}g(0)/n=0$。

**b)** 设至少一个 $n_j>0$。由递增及次加性，
$$
g(n_2y_1+n_1y_2)
\le n_1n_2 g(x_1+x_2)+n_2 g(z_1)+n_1g(z_2)
<n_2\alpha_1+n_1\alpha_2.
$$
这里零倍的项直接省略，因为实际对应幺元，若某一正倍项为 $-\infty$，不等式立即成立。两 $n_j$ 均为零时原式不成立，例如 $T=\mathbf Z$（取等号预序）、$g=|\cdot|$，$x_1=1,x_2=-1$，$\xi_1=\xi_2=1/2$，$y_j=z_j=0,\alpha_j=1$；所要求的严格不等式变为 $0<0$。后续仅用两 $n_j>0$ 的情形。

**c)** 考虑所有介于 $\omega,\Omega$ 间的递增次加函数。非空（含 $\Omega$），向下的链逐点取下确界仍满足条件。对次加性可在链中统一逼近两点的下确界，因为链全序，再用原函数的次加性；有某个下确界为 $-\infty$ 时用任意低的界，另一点仍有一个固定上界。故由 Zorn 引理取极小元 $f$。由超加性 $\omega(nx)\ge n\omega(x)$，对 $f$ 用 a) 得到的 $h$ 仍在族中，且 $h\le f$，所以 $h=f$，因而 $f(0)=0$。

若 $f(x_1+x_2)< f(x_1)+f(x_2)$，则 $f(x_i)$ 都有限，可取有限 $\xi_i<f(x_i)$ 且 $f(x_1+x_2)<\xi_1+\xi_2$。定义
$$
h_i(x)=\inf_{n\ge0,\ x\le n x_i+z}\bigl(n\xi_i+f(z)\bigr).
$$
叠加两组可行数据及对 $f$ 用次加性给出 $h_i$ 的次加性；单调性来自可行域包含。取 $n=0,z=x$ 得 $h_i\le f$，而取 $n=1,z=0$ 得 $h_i(x_i)\le\xi_i<f(x_i)$。由最小性 $h_i$ 不能在全域大于等于 $\omega$，所以可找 $y_i$、$\alpha_i<\omega(y_i)$ 和可行 $(n_i,z_i)$，使 $n_i\xi_i+f(z_i)<\alpha_i$。$n_i$ 必为正，因为若 $n_i=0$，则 $f(z_i)\ge f(y_i)\ge\omega(y_i)$。由 b) 与超加性，
$$
f(n_2y_1+n_1y_2)<n_2\alpha_1+n_1\alpha_2
< n_2\omega(y_1)+n_1\omega(y_2)\le \omega(n_2y_1+n_1y_2),
$$
与下界矛盾。故 $f$ 加性。

---
