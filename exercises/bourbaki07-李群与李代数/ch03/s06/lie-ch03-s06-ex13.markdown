## 题面

**第 13 题**

设 $\mathbf{G}$ 是实李群, $\mathbf{L} = \mathbf{L}(\mathbf{G})$, 且 $\phi: \mathbf{L} \to \mathbf{G}$ 是在 0 处可微的映射, 满足 $\mathrm{T}_0(\phi) = \mathrm{Id}_{\mathrm{L}}$, 并且对所有 $\phi(nx) = \phi(x)^n$$x \in \mathbf{L}$ 和 $n \in \mathbf{Z}$ 有 . 则 $\phi = \exp_0$. (令 $\mathbf{V}$ 为 $\mathbf{L}$ 中 0 的一个邻域, $\mathbf{W}$ 为 $e$$\mathbf{G}$ 中 e 的一个邻域, 使得 $0 = \exp_0 | \mathbf{V}$ 是从 $\mathbf{V}$ 到 $\mathbf{W}$ 的解析同构. 令 $\psi = \theta^{-1} \circ (\phi | \phi^{-1}(\mathbf{W}))$. 则 $\mathrm{T}_0(\psi) = \mathrm{Id}_{\mathrm{L}}$, 从而利用当 x 充分接近 0 且  时的等式 , 得 $\psi = \mathrm{Id}_{\mathrm{L}}$.$\psi\left(\frac{1}{n}x\right) = \frac{1}{n}\psi(x)$$x$$n \in \mathbf{Z} - \{0\}$

## 解答

$n=0$ 的等式给出 $\phi(0)=1$。在单位的指数坐标中记 $\psi=\log\phi$，则 $\psi(x)=x+o(\|x\|)$。固定足够小的 $x$。对正整数 $n$ 足够大时，$\phi(x)=\phi(x/n)^n$，且 $n\psi(x/n)\to x$，故所有需要的指数都在局部坐标域内。指数沿单一直线的乘法式给出 $\psi(x)=n\psi(x/n)$，再取极限便得 $\psi(x)=x$。所以在零点邻域 $\phi=\exp_0$。

对任意 $x\in L(G)$，选正整数 $n$ 使 $x/n$ 在这一邻域，则
$\phi(x)=\phi(x/n)^n=\exp_0(x/n)^n=\exp_0(x)$。
故全局相等。

---
