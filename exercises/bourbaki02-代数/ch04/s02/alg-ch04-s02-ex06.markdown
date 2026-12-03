## 题面

设K是一个含有q个元素的有限域。

a) 在环 $\mathbf{K}[\mathbf{X}_1, \mathbf{X}_2, \ldots, \mathbf{X}_n]$ 中，令 $\mathfrak{a}$ 为由 $n$ 个多项式

$X_{i}^{q}-X_{i}\quad(1\leqslant i\leqslant n)$ 所生成的理想。证明若 $f\in\mathfrak{a}$ ，则 $f(x_{1},x_{2},\ldots,x_{n})=0$ 对所有 $(x_{i})\in\mathbf{K}^{n}$ 成立（注意乘法群 $K^{*}$ 的阶为 q-1）。

b) 若 $f$ 为 $\mathbf{K}[\mathbf{X}_1, \mathbf{X}_2, \ldots, \mathbf{X}_n]$ 中任意多项式，证明存在恰好一个多项式 $\vec{f}$ ，使得 $\deg_i \vec{f} \leqslant q - 1$ （对 $1 \leqslant i \leqslant n$ ），且 $f \equiv \vec{f} \pmod{\mathfrak{a}}$ 。于是有 $\deg \vec{f} \leqslant \deg f$ ；若 $f$ 使得 $f(x_1, x_2, \ldots, x_n) = 0$ （对每个 $(x_i) \in \mathbf{K}^n$ ），则 $f$ 属于理想 $\mathfrak{a}$ ，因而该理想是同态 $f \mapsto \vec{f}$ 下 0 的原像（利用习题1）。

c) 设 $f_1, f_2, \ldots, f_m$ 为 $\mathbf{K}[\mathbf{X}_1, \mathbf{X}_2, \ldots, \mathbf{X}_n]$ 中的非零多项式，使得 $f_i(0, 0, \ldots, 0) = 0 (1 \leqslant i \leqslant m)$ ，且这些 $f_i$ 的总次数之和 $< n$ 。证明存在一个元素 $(x_1, x_2, \ldots, x_n) \in \mathbf{K}^n$ ，它异于 $(0, 0, \ldots, 0)$ ，使得

$$
f _ {i} (x _ {1}, x _ {2}, \dots , x _ {n}) = 0 \quad \text { for } \quad 1 \leqslant i \leqslant m.
$$

（观察到如果并非如此，则多项式 $\prod_{i=1}^{m} (1 - f_i^{q-1})$ 将模 a 与多项式 $\prod_{i=1}^{n} (1 - X_i^{q-1})$ 同余，并利用 $b$ ).

## 解答

**(a)** 对 $x\in K^\times$，因该乘法群有阶 $q-1$，$x^{q-1}=1$，因此 $x^q=x$。$x=0$ 也满足。故各理想生成元在每个点均消失，理想中的每个多项式也如此。

**(b)** 模 $\mathfrak a$，若单项式中 $X_i$ 的指数至少为 $q$，可用 $X_i^q\equiv X_i$ 将该指数减去 $q-1$。各指数逐步降低，得到代表 $\vec f$，且任何替换都不增加总次数。若有两个所求代表，其差在 $K^n$ 上处处为零且各变量次数至多 $q-1$，由第 1 题以各 $H_i=K$ 推出它们相等。于是代表唯一，$\deg\vec f\leqslant\deg f$。若 $f$ 在所有点消失，则 $\vec f$ 也消失，再用第 1 题得 $\vec f=0$，即 $f\in\mathfrak a$。因此 $\mathfrak a$ 恰为归约映射的零纤维。该映射是 $K$-线性的；若给代表空间用归约后相乘的商乘法，它也是环同态。

**(c)** 假设唯一的公共零点为原点。$P=\prod_i(1-f_i^{q-1})$ 在共同零点取值 $1$，在其他点取值 $0$。$Q=\prod_{j=1}^n(1-X_j^{q-1})$ 在 $K^n$ 上有同样的值，故由 (b)，$P\equiv Q\pmod{\mathfrak a}$。$Q$ 本身已满足各变量次数界，所以 $Q=\vec P$。但 $\deg Q=n(q-1)$，而 $\deg P\leqslant(q-1)\sum_i\deg f_i<n(q-1)$，与 $\deg\vec P\leqslant\deg P$ 矛盾。故必有原点之外的公共零点。

---
