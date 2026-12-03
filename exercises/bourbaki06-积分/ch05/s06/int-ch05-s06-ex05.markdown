## 题面

**a)** 设 $\rho$ 与 $\sigma$ 为 $\mathbf{R}$ 上的两个正测度。证明：若 $\rho(]a,b]) = \sigma(]a,b])$ 对每个半开区间 $]a,b]$ 成立，则 $\rho = \sigma$。

**b)** 设 I 为 $\mathbf{R}$ 的一个区间，左端点为 $\alpha$，右端点为 $\beta$，并设 $\psi$ 为定义在 I 上的递增有限数值函数；以任意方式把 $\psi$ 延拓到 $\mathbf{R}$。为使 $\psi$ 对测度 $\varphi_{\mathrm{I}} \cdot \mu$（$\mu$ 为 $\mathbf{R}$ 上的 Lebesgue 测度）是逆紧的，必须且只需下列两个条件成立：$1^{\circ}$ 或者 $\alpha$ 有限，或者 $\alpha = -\infty$ 且 $\lim_{x \to -\infty} \psi(x) = -\infty$；$2^{\circ}$ 或者 $\beta$ 有限，或者 $\beta = +\infty$ 且

$\lim_{x\to +\infty}\psi (x) = +\infty .$

假设这些条件已验证。对每个 $y \in \mathbf{R}$，设 $\theta(y)$ 为 $x \in I$ 中使 $\psi(x) \leqslant y$ 成立者所成之集的上确界（若该集为空，则上确界等于 $\alpha$）。证明 $\theta$ 是 $\mathbf{R}$ 中的有限数值函数，递增且右连续。若 $\nu$ 为 $\varphi_{\mathrm{I}} \cdot \mu$ 在 $\psi$ 下的像，则 $\nu(]a,b]) = \theta(b) - \theta(a)$ 对每个半开区间 $]a,b]$（在 $\mathbf{R}$ 中）成立。

**c)** 反之，证明对每个有限数值函数 $\theta$（在 $\mathbf{R}$ 中递增且右连续），存在唯一的一个正测度 $\nu$（在 $\mathbf{R}$ 上），使 $\nu(]a,b]) = \theta(b) - \theta(a)$ 对每个半开区间 $]a,b]$（属于 $\mathbf{R}$）成立（“$\mathbf{R}$ 上由 $\theta'$ 定义的 Stieltjes 测度”；用 $\int f d\theta$ 代替 $\int f d\nu$ 来记）；此外，$\mathbf{R}$ 上的每个正测度都可这样得到。在什么条件下测度 $\nu$ 是弥散的？此时 $\nu$ 在 $\theta$ 下的像是什么？

## 解答

---
