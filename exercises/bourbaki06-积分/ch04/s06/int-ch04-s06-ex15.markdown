## 题面

设 X 是紧空间，$\mu$ 是 X 上的正测度。对两个函数 $f, g$（$\mathcal{L}_{\mathbf{C}}^{2}$ 中的），令 $(f|g) = (\widetilde{f}|\widetilde{g}) = \int f\overline{g} d\mu$。函数序列 $f_{n} \in \mathcal{L}_{\mathbf{C}}^{2}$ 称为标准正交的，如果序列 $\widetilde{f}_{n}$ 在 Hilbert 空间 $\mathrm{L}_{\mathbf{C}}^{2}$ 中标准正交，即（TVS, V, §2）对每对指标有 $(f_{m}|f_{n}) = \delta_{mn}$（Kronecker 符号）。对每个函数 $g \in \mathcal{L}_{\mathbf{C}}^{2}$，复数 $c_{n} = (g|f_{n})$ 称为 $g$ 关于标准正交序列 $(f_{n})$ 的分量；有 $\sum_{n=0}^{\infty} |c_{n}|^{2} \leqslant \int |g|^{2} d\mu$。

对每对点 $x, y$（$X$ 的）以及每个整数 $n \geqslant 0$，令 $K_n(x, y) = \sum_{k=0}^{n} f_k(x) \overline{f_k(y)}$（第 $n$ 个核，即标准正交序列 $(f_n)$ 的核）；对每个函数 $g \in \mathcal{L}_{\mathbf{C}}^2$，

$$
s _ {n} (g) = \sum_ {k = 0} ^ {n} (g | f _ {k}) f _ {k} (x) = \int \mathrm{K} _ {n} (x, y) g (y) d \mu (y).
$$

令 $\mathrm{H}_n(x) = \int |\mathrm{K}_n(x,y)|d\mu (y)$（称为第 $n$ 个 Lebesgue 函数，指标准正交序列 $(f_n)$ 而言）。

**a)** 设 $(\alpha_{n})$ 是数 $>0$ 的递减序列，使得通项为 $\alpha_{n}$ 的级数收敛。证明对几乎每个 $x \in X$，$\sum_{k=0}^{n} |f_{k}(x)|^{2} = o(1/\alpha_{n})$（利用 §3 命题 6，证明通项为 $\alpha_{n}|f_{n}(x)|^{2}$ 的级数几乎处处收敛，并利用 GT, IV, §7 习题 10）。由此推出 $\mathrm{H}_{n}(x) = o(1/\sqrt{\alpha_{n}})$（对几乎每个 $x \in X$）。

**b)** 设 $x_0$ 是 $X$ 的一点。为使对每个复值函数 $g$（定义且连续于 $X$ 上），部分和 $s_n(g)$ 在点 $x_0$ 处有界（界依赖于 $g$ 与 $x_0$），必要且充分的是数 $H_n(x_0)$ 组成的集有界（利用命题 3 以及在 Banach 空间的对偶中每个弱有界集强有界这一事实）。

**c)** 为使对每个复值函数 $g$（定义且连续于 $X$ 上），通项为 $(g|f_n)f_n(x)$ 的级数在 $X$ 中一致收敛且有和 $g(x)$，必要且充分的是：$1^\circ$ $X$ 上每个连续复值函数都可用 $f_k$ 的线性组合一致逼近；$2^\circ$ 存在常数 $a$，使得 $|\mathrm{H}_n(x)| \leqslant a$ 对一切 $n$ 与 $x \in X$ 成立。（注意对每个 $n$，恒有 $f_n(x) = \sum_{m=0}^{\infty}(f_n|f_m)f_m(x)$；另一方面，为证条件 $2^{\circ}$ 必要，注意对整数的每个递增序列 $(n_{k})$ 与点的每个序列 $(x_{k})$（X 中的），数列 $\int \mathrm{K}_{n_k}(x_k,y)g(y)d\mu (y)$ 有界（界依赖于 $g$），并如 $b$ 那样论证。）

## 解答

**a)** 因 $\int|f_k|^2=1$，有 $\int\sum_k\alpha_k|f_k|^2=\sum_k\alpha_k<\infty$，故此级数几乎处处收敛。固定这样一个 $x$，给定 $m\le n$，由 $\alpha_n\le\alpha_k$（$k\le n$）有
$$
\alpha_n\sum_{k=0}^n|f_k(x)|^2
\le\alpha_n\sum_{k<m}|f_k(x)|^2+\sum_{k\ge m}\alpha_k|f_k(x)|^2.
$$
先让 $n\to\infty$、再让 $m\to\infty$，右方趋于零。正交性给出 $\int|K_n(x,y)|^2\,d\mu(y)=\sum_{k=0}^n|f_k(x)|^2$，故 $H_n(x)$ 不超过其平方根乘 $\mu(X)^{1/2}$，得所求估计。

**b)** 在 Banach 空间 $C(X;\mathbf C)$ 上令 $L_{n,x}(g)=s_n(g)(x)$。其对偶范数等于 $\int|K_n(x,y)|\,d\mu(y)=H_n(x)$，这是以 $K_n(x,\cdot)$ 为密度之测度的全变差，也可用有界连续函数在该全变差测度下逼近密度的反相位。因此在 $x=x_0$ 时，逐点有界与范数一致有界的等价性正是 Banach–Steinhaus 定理及其直接反向。

**c)** 若级数对每个 $g$ 一致收敛至 $g$，其部分和已给出 $1^\circ$。同时 $\sup_{n,x}|L_{n,x}(g)|<\infty$ 对每个 $g$ 成立，对所有 $(n,x)$ 一次应用 Banach–Steinhaus 得 $2^\circ$。反之，给 $g$ 取有限线性组合 $h$ 一致逼近它。充分大的 $n$ 有 $s_n(h)=h$，因而
$$
\|s_n(g)-g\|_\infty\le(\sup_{n,x}H_n(x)+1)\|g-h\|_\infty .
$$
所选 $h$ 可以任意精确，故得到所求一致收敛。

---
