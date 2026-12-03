## 题面

我们保留上一习题的记号。假设 A 包含单位圆 $U$ （$\mathbf{C}$ 中的），且 $0 \notin A$ 。用 $\varphi_{A}$ 表示 A 的特征函数。

**a)** 映射

$$
\ell \colon f \mapsto \frac {1}{2 i \pi} \int_ {\mathbf {U}} f (z) d z
$$

是 B(A) 上的一个连续线性形式。

**b)** 设 $h$ 是 B(A) 的有限秩自同态，满足 $h(f) = \ell(f)\varphi_{\mathrm{A}}$ 。$u - h$ 的本质谱异于 $u$ 的本质谱。（证明它包含 0。）

## 解答

a) 单位圆的长度为 $2\pi$，故 $|\ell(f)|\le\|f\|_\infty$。在 $A$ 上 $\varphi_A$ 就是常函数 1。

b) 对任意 $\lambda\notin A$ 且 $|\lambda|<1$，$g_\lambda(z)=(z-\lambda)^{-1}$ 属于 $B(A)$，且由圆周的 Cauchy 积分 $\ell(g_\lambda)=1$。于是 $(u-h-\lambda)g_\lambda=0$。因为 $0\notin A$ 且 $A$ 紧，这种 $\lambda$ 包括零的一个邻域，故 0 是 $u-h$ 谱的非孤立点，属于其本质谱；由习题 1，0 不属于 $u$ 的本质谱。

---
