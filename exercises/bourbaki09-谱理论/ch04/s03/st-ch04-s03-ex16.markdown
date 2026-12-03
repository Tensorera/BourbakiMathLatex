## 题面

设 $n \geqslant 1$ 与 $k \geqslant 1$ 是整数。设 $p \geqslant 1$ 是实数。设 U 是 $\mathbf{R}^n$ 的有界开子集。

**a)** 假设 $n \neq kp$ 。设 q 是满足 $1 \leqslant q \leqslant np/(n-kp)$ 的实数。$\mathcal{D}(U)$ 到 $L^{q}(U)$ 中的单射容许一个连续延拓 $i$ （从 $W_{0}^{k,p}(U)$ 到 $L^{q}(U)$ 中）。

**b)** 假设 $1 \leqslant q \leqslant np/(n-kp)$ 。线性映射 $i$ 是紧的（“雷利希–孔德拉绍夫定理”）。

**c)** 假设 $k \geqslant 1$ 且 $q = np/(n - p)$ 。线性映射 i 不是紧的。

## 解答

设 $U\ne\varnothing$。当 $kp<n$ 时，记 $q_*=\frac{np}{n-kp}$。连续嵌入成立于 $1\le q\le q_*$，紧嵌入成立于 $1\le q<q_*$。题面 (b) 包含了不紧的临界端点，而 (c) 的临界式中少了 $k$。下面一并证明，并说明 $kp\ge n$ 的有限 $q$ 情形。

**(a)** 先证全空间一阶 Sobolev 估计。对 $n>1$ 和紧支撑光滑函数 $f$，沿第 $i$ 个坐标用基本微积分，得 $|f(x)|\le F_i(\widehat x_i)$，其中 $F_i(\widehat x_i)=\int_{\mathbb R}|\partial_i f(x)|\,dx_i$。取乘积得
$$
\int_{\mathbb R^n}|f|^{n/(n-1)}
\le \int_{\mathbb R^n}\prod_{i=1}^n F_i(\widehat x_i)^{1/(n-1)}
\le \prod_{i=1}^n\left(\int_{\mathbb R^{n-1}} F_i\right)^{1/(n-1)}.
$$
末步是逐次 Hölder。可按维数归纳：先沿 $x_n$ 对 $i<n$ 的 $n-1$ 项作 Hölder，再在剩余变量对 $F_n^{1/(n-1)}$ 及其他项作指数 $n-1$ 与 $(n-1)/(n-2)$ 的 Hölder，而余下乘积恰为 $n-1$ 维的同一估计；二维为直接分离积分。于是 $\|f\|_{n/(n-1)}\le C_n\|\nabla f\|_1$。

对 $1<p<n$，将此估计用于 $|f|^a$，其中 $a=p(n-1)/(n-p)>1$。设 $p^*=np/(n-p)$，则 $(a-1)p'=p^*$。链式法则及 Hölder 给
$$
\|f\|_{p^*}^{a}\le C_n a\,\|f\|_{p^*}^{a-1}\|\nabla f\|_p.
$$
故得到一般一阶估计。对各阶偏导数重复使用一阶估计，依次采用 $1/p_j=1/p-j/n$（$0\le j\le k$），得到 $kp<n$ 时 $\|f\|_{q_*}\le C\|f\|_{k,p}$。对 $\mathcal D(U)$ 作零延拓应用；因 $U$ 有限测度，其余 $q\le q_*$ 从 Hölder 得到。由定义的稠密性和第 13 题，估计延拓到 $W_0^{k,p}(U)$，其像是原来的函数类。

原题 $kp>n$ 时所写上界为负，事实上没有满足该上界的 $q$。正确的一般结论在 $kp\ge n$ 时包括每个有限 $q$：若 $k<n$，选 $1\le p'<n/k$ 足够接近 $n/k$，且 $p'\le p$，有界支持给 $W^{k,p}$ 到 $W^{k,p'}$ 的估计，后者的临界指数可任意大。若 $k\ge n$，对紧支撑函数沿全部坐标依次积分得 $\|f\|_\infty\le\|\partial_1\cdots\partial_n f\|_1$。再用支持的有限测度和稠密性，也得到所有有限 $q$ 的估计（实际还得到 $L^\infty$ 估计）。

**(b)** 将 $W_0^{k,p}(U)$ 的一个有界族零延拓，支撑都在固定紧集，且由基本微积分及稠密性，
$$
\|f(\cdot+h)-f\|_p\le |h|\,\|\nabla f\|_p.
$$
所以用半径 $\delta$ 的固定核磨光时，磨光误差在整个族上一致为 $O(\delta)$。对固定 $\delta>0$，磨光族有共同紧支撑，函数与一阶经典导数的上确界由卷积的 Hölder 估计一致有界。由 Arzelà–Ascoli，它在 $L^p$ 中相对紧。用小 $\delta$ 的一致误差可得原族在 $L^p$ 中全有界，因而相对紧。对 $q\le p$，由有界支持知它在 $L^q$ 中也相对紧。对 $p<q<q_*$，选 $q<r\le q_*$；在 $kp\ge n$ 时可为任一有限 $q>p$ 选 $r>q$。用 (a) 给的 $L^r$ 一致界和 $L^p$ 收敛子列，再按 Hölder 插值不等式 $\|g\|_q\le\|g\|_p^\theta\|g\|_r^{1-\theta}$，得到 $L^q$ 收敛子列。

**(c)** 若 $kp<n$，取 $x_0$ 为 $U$ 内点、$\psi\in\mathcal D(B(0,1))$ 非零，对充分小的 $\eta>0$ 令
$$
f_\eta(x)=\eta^{k-n/p}\psi((x-x_0)/\eta).
$$
它们属于 $\mathcal D(U)$。$|\alpha|$ 阶导数的 $L^p$ 范数为 $\eta^{k-|\alpha|}\|\partial^\alpha\psi\|_p$，所以在 $W_0^{k,p}$ 有界。$L^{q_*}$ 范数却是固定的正数 $\|\psi\|_{q_*}$，而 $\eta\to0$ 时除 $x_0$ 外点态趋零。因此不能有 $L^{q_*}$ 强收敛子列，即临界处不紧。当 $k=1$ 时，题面 (c) 的 $np/(n-p)$ 正是此临界指数；若 $k>1$ 且 $p<n$，这个数反而处在本题已证的紧嵌入范围。若 $U$ 为空则各空间皆零，嵌入总是紧的。

---
