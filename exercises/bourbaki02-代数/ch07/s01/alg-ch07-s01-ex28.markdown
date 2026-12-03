## 题面

a) 设K是一个代数闭的交换域，设f是K[X]中的一个非常数的首一多项式，并设g是K[X, Y]中的一个多项式；假设对于f的每一个根 $\alpha_{i}$ ，都存在一个根 $\beta_{i}$ ——即 $g(\alpha_{i}, \mathbf{Y}) = 0$ 的根——使得 $\frac{\partial g}{\partial \mathbf{Y}} (\alpha_{i}, \beta_{i}) \neq 0$ 。则证明存在一个多项式 $h(\mathbf{X}) \in \mathbf{K}[\mathbf{X}]$ 使得 $g(\mathbf{X}, h(\mathbf{X})) \equiv 0 \pmod{f(\mathbf{X})}$ （利用命题4，化归到情形 $f(\mathbf{X}) = \mathbf{X}^{m}$ （对某个 $m \geqslant 1$ ）；注意环 $K[X]/(X^{m})$ 同构于商环 $K[[X]]/(X^{m})$ ，并利用 IV 第 37 页的推论）。

b) 特别地证明，若 m 是不被 K 的特征整除的整数，则对每一对互素的首一多项式 f 和 $f_{0}$ （在 K[X] 中），存在一个多项式 $h(\mathbf{X})$ （在 K[X] 中），使得 $(h(\mathbf{X}))^{m} \equiv f_{0}(\mathbf{X}) \pmod{f(\mathbf{X})}$ 。

## 解答

**(a)** 写 $f(X)=\prod_i(X-\alpha_i)^{r_i}$，其中 $\alpha_i$ 两两不同。由中国剩余定理，只需为每个 $i$ 解出模 $(X-\alpha_i)^{r_i}$ 的同余式。固定 $i$，令 $t=X-\alpha_i$，从 $h_1=\beta_i$ 出发，有 $g(X,h_1)\equiv0\pmod t$。若已构造 $h_k$ 使 $h_k(\alpha_i)=\beta_i$ 且 $g(X,h_k)\equiv0\pmod{t^k}$，设其 $t^k$ 系数为 $d_k$。对任意 $c\in K$，按第二变量展开得
$$
g(X,h_k+ct^k)\equiv g(X,h_k)+ct^k g_Y(\alpha_i,\beta_i)\pmod{t^{k+1}},
$$
因为 $2k\ge k+1$。由 $g_Y(\alpha_i,\beta_i)\ne0$，取 $c=-d_k/g_Y(\alpha_i,\beta_i)$，就得到所需的 $h_{k+1}$。递推至 $k=r_i$，再将各局部同余类用中国剩余定理合并，即得所求 $h$。

**(b)** 先设 $m>0$ 且其在 $K$ 中非零。取 $g(X,Y)=Y^m-f_0(X)$。若 $f$ 是常数 $1$，同余条件自动成立；否则 $f$ 的每个根 $\alpha_i$ 都满足 $f_0(\alpha_i)\ne0$。代数闭性给出 $\beta_i^m=f_0(\alpha_i)$，且 $\beta_i\ne0$，于是 $g_Y(\alpha_i,\beta_i)=m\beta_i^{m-1}\ne0$。由 (a) 即得所求。若将 $m<0$ 也包括在内，负幂按商环的单位群理解：先对 $-m>0$ 求一个 $(-m)$ 次根，其在商环中可逆，因为 $f_0$ 可逆，再取所得根的逆并用一个多项式代表即可。

---
