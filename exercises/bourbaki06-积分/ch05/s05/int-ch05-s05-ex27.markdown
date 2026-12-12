## 题面

设 $\mathbf{X}$ 为局部紧空间，$\Lambda : t \mapsto \lambda_t$ 为一个标量本质 $\mu$ -可积映射，把 $\mathbf{T}$ 映入 $\mathcal{M}_+(\mathbf{X})$ 中。假设 $\Lambda$ 对每个测度 $\varphi_{\mathbf{K}} \cdot \mu$（其中 $\mathbf{K}$ 为紧集）都是预适宜的。

**a)** 证明 $\Lambda$ 对每个测度 $\varphi_{\mathrm{A}}\cdot \mu$ 都是预适宜的，其中 $\mathbf{A}$ 是一个 $\mu$ -可测子集（含于 $\mathbf{T}$ 中）（考察 $\mathbf{A}$ 的紧子集）。

**b)** 证明 $\Lambda$ 对每个测度 $f \cdot \mu$ 都是预适宜的，其中 $f$ 为正的、$\mu$ -可测且只取有限多个值的函数。

**c)** 证明 $\Lambda$ 对每个测度 $f \cdot \mu$ 都是预适宜的，其中 $f$ 为 $\mu$ -可测且介于 0 与 1 之间的函数。由此推出 $\Lambda$ 是 $\mu$ -适宜的。

## 解答

记 \(h_f(t)=\lambda_t^\bullet(f)\) 对非负下半连续 \(f\)，并以 \(\nu_\eta=\int\lambda_t\,d\eta(t)\) 表示对应的积分测度。

**(a)** 对 \(\mu\)-可测 \(A\)，有
\[
 1_A\cdot\mu=\sup_{K\subset A,\ K\text{ 紧}}1_K\cdot\mu.
\]
可对每个非负连续紧支撑测试函数用其有密度有限测度的紧内正则性核对。这是递增有向上确界。题设保证 \(h_f\) 对右侧每个测度可测，故由 §1 命题 11 的推论对左侧也可测。各核积分测度也取同一有向上确界，见 §3 命题 1。再对预适宜等式两侧用 §1 命题 11 取上确界，就得 \(\nu_{1_A\mu}^\bullet(f)=(1_A\mu)^\bullet(h_f)\)。标量本质可积性由 \(1_A\mu\le\mu\) 保持，所以预适宜。

**(b)** 写 \(u=\sum_{j=1}^m c_j1_{A_j}\)，\(c_j\ge0\)，则 \(u\mu\) 为上问各测度的有限非负线性组合。标量可积性由有限和、倍数保持；\(h_f\) 的可测性与各本质上积分的等式也可沿有限和、倍数相加。因此仍预适宜。

**(c)** 对 \(0\le u\le1\)，取非负可测简单函数 \(u_n\uparrow u\)。\(u\mu=\sup_n u_n\mu\)，核积分测度也为对应上确界。用 §1 命题 11 及其可测性推论取极限，得对 \(u\mu\) 预适宜。任一正测度 \(\eta\le\mu\) 都由 Lebesgue–Nikodym 定理写作 \(u\mu\) 且可取 \(0\le u\le1\)。故 \(\Lambda\) 对每个这样的子测度预适宜，即对 \(\mu\) 适宜。

---
