## 题面

设 $\mathbf{G}$ 为含有一个开紧子群 $\mathbf{H}$ 的局部紧群。证明对每个自同构 $\varphi$（它作用于 $\mathbf{G}$），有 mod $\varphi \in \mathbf{Q}_+^*$。（注意，$\varphi(\mathbf{H}) \cap \mathbf{H}$ 在 $\mathbf{H}$ 和 $\varphi(\mathbf{H})$ 中的指数都是有限的。）证明等式 $\Delta_{\mathbf{G}}(s) = 1$ 定义了 $\mathbf{G}$ 的一个包含 $\mathbf{H}$ 的开子群。

## 解答

令 $L=H\cap\varphi(H)$。它在两边都开，而两边紧，故各自的陪集数都有限。对左 Haar 测度 $\mu$，由各陪集等测度，
\[
\operatorname{mod}\varphi
=\frac{\mu(\varphi(H))}{\mu(H)}
=\frac{[\varphi(H):L]}{[H:L]}\in\mathbf Q_+^*.
\]
$\Delta_G$ 在紧子群 $H$ 上是到 $\mathbf R_+^*$ 的连续同态，故恒为 $1$。因此其核是包含开子群 $H$ 的子群，也开，因它是所含 $H$ 陪集的并。

---
