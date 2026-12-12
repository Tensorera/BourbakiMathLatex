## 题面

¶ (a) 对每个序数 $\alpha$ 以及每个基数 $\mathfrak{m} \neq 0$ 我们拥有 $\aleph_{\alpha+1}^{\mathfrak{m}} = \aleph_{\alpha}^{\mathfrak{m}} \cdot \aleph_{\alpha+1}$ （化简为以下情形 $\mathfrak{m} < \aleph_{\alpha+1}$ 并考虑从基数 $\mathfrak{m}$ 到序数 $\omega_{\alpha+1}$ 中的映射).

(b) 从(a)推断出，对于每个序数 $\gamma$ 使得 Card $(\gamma) \leqslant m$ ，我们有 $\aleph_{\alpha + \gamma}^{m} = \aleph_{\alpha}^{m} \cdot \aleph_{\alpha + \gamma}^{\text{Card}(\gamma)}$ （对 $\gamma$ 进行超限归纳).

(c) 从(b)推出，对于每个序数 $\alpha$ 使得 $\operatorname{Card}(\alpha) \leqslant \mathfrak{m}$ ，我们有 $\aleph_{\alpha}^{\mathfrak{m}} = 2^{\mathfrak{m}} \cdot \aleph_{\alpha}^{\operatorname{Card}(\alpha)}$ .

## 解答

**(a)** 写 $\lambda=\aleph_{\alpha+1}$、$\kappa=\aleph_\alpha$、$\mu=\mathfrak m>0$。若 $\mu\ge\lambda$，则 $\lambda^\mu=\kappa^\mu=2^\mu$，由 $2\le\kappa\le\lambda\le2^\mu$ 夹逼，公式成立。若 $\mu<\lambda$，由于 $\lambda$ 正则，每个从 $\mu$ 到 $\omega_{\alpha+1}$ 的映射有有界值域。对每一个上界有至多 $\kappa^\mu$ 个映射，共有 $\lambda$ 个候选上界，故 $\lambda^\mu\le\lambda\kappa^\mu$。反向由 $\lambda^\mu$ 同时不小于 $\lambda$、$\kappa^\mu$，且无穷基数乘法取最大而得。

**(b)** 记 $B=\aleph_\alpha^\mu$、$\lambda_\gamma=\aleph_{\alpha+\gamma}$，按 $\gamma$ 归纳。$\gamma=0$ 显然；在后继步，(a) 和归纳给
\[
\lambda_{\delta+1}^\mu=\lambda_\delta^\mu\lambda_{\delta+1}
\le B\,\lambda_{\delta+1}^{|\delta|}\lambda_{\delta+1}
=B\,\lambda_{\delta+1}^{|\delta+1|}.
\]
对非零极限 $\gamma$，有 $\lambda_\gamma=\sup_{\delta<\gamma}\lambda_\delta$。若 $\mu\ge\lambda_\gamma$，$B$ 与左边都等于 $2^\mu$，且 $\lambda_\gamma^{|\gamma|}\le2^\mu$。否则 $\mu<\lambda_\gamma$ 且 $|\gamma|\le\mu$。每个映射 $u:\mu\to\omega_{\alpha+\gamma}$ 可以在各坐标先记录一个 $\delta<\gamma$，使该坐标的值小于 $\omega_{\alpha+\delta}$。记录本身至多 $|\gamma|^\mu\le2^\mu\le B$ 种。固定记录后，将坐标按 $\delta$ 分块，依归纳总选择数至多
\[
\prod_{\delta<\gamma}\lambda_\delta^\mu
\le B^{|\gamma|}\lambda_\gamma^{|\gamma|\cdot|\gamma|}
=B\,\lambda_\gamma^{|\gamma|}.
\]
得到上界。所有步骤的反向统一成立，因为左边同时不小于 $B$ 和 $\lambda_\gamma^{|\gamma|}$。

**(c)** 在 (b) 取起始指标 $0$。若 $\mu$ 无限，有 $\aleph_0^\mu=2^\mu$，即题式。若 $0<\mu<\omega$ 且 $0<|\alpha|\le\mu$，两个边也都等于 $\aleph_\alpha$。但若 $\alpha=0$ 且 $\mu$ 是正有限数，印本式左边为 $\aleph_0$，右边为 $2^\mu$，这是例外；在此情形应用 (b) 的原式即可。$\mu=0$ 时可行的 $\alpha=0$，双方均为 $1$。

---
