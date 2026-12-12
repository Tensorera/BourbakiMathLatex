## 题面

设 $G$ 为一个非幺模的局部紧群。

**a)** 证明存在一个有界正测度 $\mu$ （$\mathbf{G}$ 上的），使得 $\Delta_{\mathbf{G}} \cdot \mu$ 不是有界的（取 $\mu$ 为离散的）。

**b)** 设 $\mu'$ 是 G 上的一个左 Haar 测度。那么 $\mu$ 与 $\mu'$ 可卷积 (Prop. 5)。证明 $\mu'$ 与 $\mu$ 不可卷积。

## 解答

**a)** 非幺模时可取 $g$ 使 $q=\Delta_G(g)>1$。令 $\mu=\sum_{n\ge1}q^{-n}(\varepsilon_{g^n}+\varepsilon_{g^{-n}})$。它是有界正测度，而 $\int\Delta_G\,d\mu=\infty$，并且 $\int\Delta_G^{-1}\,d\mu=\infty$。

**b)** 记左 Haar 测度为 $\alpha=\mu'$。$\mu*\alpha=\mu(G)\alpha$。对于 $f\in\mathcal K_+(G)$ 且 $\alpha(f)>0$，右平移换元给出
$$
\iint f(st)\,d\alpha(s)d\mu(t)
=\alpha(f)\int\Delta_G(t)^{-1}\,d\mu(t)=+\infty .
$$
故 $\alpha,\mu$ 不可卷积。这里按本书的约定，右乘 $t$ 对 Haar 测度的推前因子是 $\Delta_G(t)^{-1}$，所以 **a)** 中同时令两个方向的积分发散。只知 $\int\Delta_G\,d\mu=\infty$ 对任意给定的 $\mu$ 并不足以推出 **b)**，例如只保留上式的正幂点质量时，反幂积分有限。

---
