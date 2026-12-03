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

---
