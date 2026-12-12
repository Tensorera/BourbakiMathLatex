## 题面

**a)** 设 $\rho$ 与 $\sigma$ 为 $\mathbf{R}$ 上的两个正测度。证明：若 $\rho(]a,b]) = \sigma(]a,b])$ 对每个半开区间 $]a,b]$ 成立，则 $\rho = \sigma$。

**b)** 设 I 为 $\mathbf{R}$ 的一个区间，左端点为 $\alpha$，右端点为 $\beta$，并设 $\psi$ 为定义在 I 上的递增有限数值函数；以任意方式把 $\psi$ 延拓到 $\mathbf{R}$。为使 $\psi$ 对测度 $\varphi_{\mathrm{I}} \cdot \mu$（$\mu$ 为 $\mathbf{R}$ 上的 Lebesgue 测度）是逆紧的，必须且只需下列两个条件成立：$1^{\circ}$ 或者 $\alpha$ 有限，或者 $\alpha = -\infty$ 且 $\lim_{x \to -\infty} \psi(x) = -\infty$；$2^{\circ}$ 或者 $\beta$ 有限，或者 $\beta = +\infty$ 且

$\lim_{x\to +\infty}\psi (x) = +\infty .$

假设这些条件已验证。对每个 $y \in \mathbf{R}$，设 $\theta(y)$ 为 $x \in I$ 中使 $\psi(x) \leqslant y$ 成立者所成之集的上确界（若该集为空，则上确界等于 $\alpha$）。证明 $\theta$ 是 $\mathbf{R}$ 中的有限数值函数，递增且右连续。若 $\nu$ 为 $\varphi_{\mathrm{I}} \cdot \mu$ 在 $\psi$ 下的像，则 $\nu(]a,b]) = \theta(b) - \theta(a)$ 对每个半开区间 $]a,b]$（在 $\mathbf{R}$ 中）成立。

**c)** 反之，证明对每个有限数值函数 $\theta$（在 $\mathbf{R}$ 中递增且右连续），存在唯一的一个正测度 $\nu$（在 $\mathbf{R}$ 上），使 $\nu(]a,b]) = \theta(b) - \theta(a)$ 对每个半开区间 $]a,b]$（属于 $\mathbf{R}$）成立（“$\mathbf{R}$ 上由 $\theta'$ 定义的 Stieltjes 测度”；用 $\int f d\theta$ 代替 $\int f d\nu$ 来记）；此外，$\mathbf{R}$ 上的每个正测度都可这样得到。在什么条件下测度 $\nu$ 是弥散的？此时 $\nu$ 在 $\theta$ 下的像是什么？

## 解答

**(a)** 两测度限制到 \((-m,m]\) 都有限，且在其中的半开区间上相同。这些区间构成生成相对 Borel \(\sigma\)-代数的交稳定族，有限测度唯一性定理给出两限制相等。令 \(m\to\infty\)，得到 Borel 测度相同，因而 Radon 测度相同。

**(b)** \(\psi|_I\) 单调，故 Borel 可测，其在 \(I\) 外的任意改动不影响对 \(1_I\mu\) 的可测性。若左端为 \(-\infty\)，而相应极限有限，则 \(\psi\) 把一整条左半直线送入某个紧区间，其逆像的 \(1_I\mu\) 测度无穷，因而不适当。单调性与有限取值使该端的极限不可能为 \(+\infty\)。右端对称。反之若两端条件满足，任意紧值区间的原像在无限空间端最终为空，在有限端天然有界，因而有有限 Lebesgue 测度，所以 \(\psi\) 适当。

\(\theta(y)\) 由这些端点条件知有限：若 \(\alpha=-\infty\)，所用初段非空，若 \(\beta=+\infty\)，该初段有上界。它随 \(y\) 不减。若 \(y_j\downarrow y\) 且 \(\theta(y_j)\downarrow L>\theta(y)\)，在两者之间取 \(x\in I\)。对每个 \(j\)，因为 \(x<\theta(y_j)\)，可找更大的 \(z\in I\) 使 \(\psi(z)\le y_j\)，故 \(\psi(x)\le y_j\)。令 \(j\to\infty\)，则 \(\psi(x)\le y\)，矛盾。所以 \(\theta\) 右连续。由单调性，\(\{t\in I:a<\psi(t)\le b\}\) 仅在端点归属上可能不同于端点为 \(\theta(a),\theta(b)\) 的区间，其 Lebesgue 长为 \(\theta(b)-\theta(a)\)。这就是像测度的公式。

**(c)** 给定有限单调右连续 \(\theta\)，令 \(\alpha=\lim_{x\to-\infty}\theta(x)\)，\(\beta=\lim_{x\to+\infty}\theta(x)\)。若 \(\alpha=\beta\)，取零测度。否则令 \(J=(\alpha,\beta)\)，对 \(t\in J\) 定义
\[
 \psi(t)=\inf\{x:\theta(x)\ge t\}.
\]
它有限、单调可测，且右连续性保证 \(\psi(t)\le x\) 当且仅当 \(t\le\theta(x)\)。对任意有界区间 \([a,b]\)，其逆像包含在端点为 \(\theta(a-1),\theta(b)\) 的有界区间内，故 \(\psi\) 对 \(J\) 上 Lebesgue 测度适当。以 \(\nu=\psi(1_J\mu)\) 定义，则
\[
 \nu((a,b])=\mu(\{t\in J:\theta(a)<t\le\theta(b)\})=\theta(b)-\theta(a).
\]
唯一性由 (a)。反过来给定任意正 Radon 测度 \(\nu\)，令 \(\theta(x)=\nu((0,x])\) 对 \(x\ge0\)，并令 \(\theta(x)=-\nu((x,0])\) 对 \(x<0\)。有限性、单调性和右连续性由局部有限性及可数测度连续性得出，且有上述差值。

\(\nu(\{x\})=\theta(x)-\theta(x^-)\)，故 \(\nu\) 弥散正好在 \(\theta\) 连续时。此时对 \(t\in J\)，连续性给出 \(\theta(\psi(t))=t\)。所以 \(\theta\) 对 \(\nu\) 适当，因为其与 \(\psi\) 的复合为 \(J\) 的包含且适当，并且 \(\theta(\nu)=1_J\mu\)。端点是否加入对该测度无影响。

---
