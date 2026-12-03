## 题面

设 $\mu$ 是局部紧空间 X 上的测度。对每个定义在 X 上的 $\mu$ -可测数值函数 $f \geqslant 0$，映射 $f_{\mu}' : t \mapsto |\mu|^*(f([t, +\infty]))$（$\mathbf{R}_+$ 到 $\overline{\mathbf{R}}_{+}$ 的）是递减且右连续的。若 $\nu$ 是第二个局部紧空间 Y 上的测度，且 $g$ 是定义在 Y 上的 $\nu$ -可测数值函数 $\geqslant 0$，则称 $f$ 与 $g$ 等可测（分别关于 $\mu$ 与 $\nu$），如果 $f_{\mu}^{\prime} = g_{\nu}^{\prime}$。用 $f^{*}$（或 $f_{\mu}^{*}$）表示定义在 $\mathbf{R}_{+}$ 上的函数，它对每个 $s \in \mathbf{R}_{+}$，在 $\overline{\mathbf{R}}_{+}$ 中等于由数 $a$（满足 $f_{\mu}^{\prime}(a) \geqslant s$ 者）组成之集的上确界（若该集为空，则上确界等于 0）。

**a)** 证明函数 $f^{*}$ 是递减的、在 $\mathbf{R}_{+}$ 中左连续，且与 $f$ 等可测（关于测度 $\mu$ 与 $\mathbf{R}_{+}$ 上的 Lebesgue 测度）；$f^{*}$ 称为 $f$ 的递减重排。

**b)** 若 $0 \leqslant f \leqslant g$ 是两个 $\mu$ -可测函数（$X$ 上的），证明 $f^* \leqslant g^*$。若 $(f_n)$ 是由 $\mu$ -可测函数 $\geqslant 0$（$X$ 上的）组成的递增序列，且 $f = \sup_{n} f_n$，证明

即 $f^{*}(s) = \sup_{n}f_{n}^{*}(s)$ 在 $f^{*}$ 连续的每一点处成立。

**c)** 证明对每个 $\mu$ -可测数值函数 $f \geqslant 0$，有 $|\mu|^{*}(f) = \int^{*} f^{*}(s) ds$。（先考虑阶梯函数的情形，然后利用 $b$ ）。）

**d)** 设 w 是定义在 $R_{+}$ 上的数值函数，它是有限的（除点 s = 0 外）且递减。对每个定义在 X 上的 $\mu$ -可测数值函数 $f \geqslant 0$，令

$$
\lambda (f) = \left(\int^ {*} w (s) \bigl (f ^ {*} (s) \bigr) ^ {p} d s\right) ^ {1 / p} \quad (1 \leqslant p <   + \infty).
$$

证明此函数满足习题 28 的条件。（为证其凸性，先利用 c) 考察 w 为递减阶梯函数的情形，然后取极限处理一般情形。）

**e)** 沿用 $d$ ) 的记号，用 $\mathcal{L}_{\mathrm{F}}^{p,w}$ 代替 $\mathcal{L}_{\mathrm{F}}^{\lambda}$ 来记，并令 $\mathrm{N}_{p,w}(\mathbf{f}) = \lambda (|\mathbf{f}|)$（对 X 到 F 的每个 $\mu$ -可测映射 $\mathbf{f}$）。证明：若 $\mathbf{f} \in \mathcal{L}_{\mathrm{F}}^{p,w}$，且对每个 $n$，用 $\mathbf{f}_n$ 表示等于 $\mathbf{f}$（若 $|\mathbf{f}| \leqslant n$）而等于 $nf / |\mathbf{f}|$（若 $|\mathbf{f}| > n$）的函数，则序列 $(|\mathbf{f}_n|^*)$ 几乎处处趋于 $|\mathbf{f}|^*$，且有 $\lim_{n \to \infty} \mathrm{N}_{p,w}(\mathbf{f} - \mathbf{f}_n) = 0$。若 $\mathbf{f}$ 是 $\mu$ -可忽略的，则 $\mathrm{N}_{p,w}(\mathbf{f}) = 0$。

## 解答

---
