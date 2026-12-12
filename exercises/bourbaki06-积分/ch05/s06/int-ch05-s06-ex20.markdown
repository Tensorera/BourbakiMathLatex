## 题面

设 $\mathrm{T},\mathrm{X},\mathrm{Y}$ 为三个局部紧空间，$\mu$ 为 $\mathrm{T}$ 上的正测度，$t\mapsto \lambda_t$ 为 $\mu$ -适宜的映射，把 $\mathrm{T}$ 映入 $\mathcal{M}_{+}(\mathrm{X})$ 中，令 $\nu = \int \lambda_t d\mu (t)$，并设 $\pi$ 为 $\nu$ -逆紧映射（把 $\mathrm{X}$ 映入 $\mathrm{Y}$ 中）。假设下列假设之一成立：a) $\mathrm{Y}$ 无穷远处可数且 $\nu$ 是适度的；b) $\mathrm{Y}$ 无穷远处可数且 $\lambda_t$ 在 $\mathrm{T}$ 中局部几乎处处有界。则 $\pi$ 是 $\lambda_t$ -逆紧的（在 $\mathrm{T}$ 中局部几乎处处），映射 $t\mapsto \pi (\lambda_t)$ 是 $\mu$ -适宜的，且其积分等于 $\pi (\mu)$。

## 解答

题末的像测度应为 \(\pi(\nu)\)，因为 \(\pi\) 的定义域是 \(X\)，而 \(\mu\) 在 \(T\) 上。

若满足 (a)，由 §3 命题 4(a)，\(\pi\) 作为 \(\nu\)-可测映射，对局部 \(\mu\)-几乎所有 \(\lambda_t\) 可测。取 \(Y\) 的递增共尾紧集列 \(K_n\)。函数 \(1_{\pi^{-1}(K_n)}\) 本质 \(\nu\)-可积，且在适度的 \(\nu\) 下实际可积。由 §3 命题 5(a)，\(\lambda_t^\bullet(\pi^{-1}(K_n))\) 局部几乎处处有限。对可数个 \(n\) 同时排除异常集，得到 \(\pi\) 对这些 \(\lambda_t\) 适当。若满足 (b)，§3 命题 4(c) 同样给出局部几乎处处的可测性，且在 \(\lambda_t\) 有限时，可测即适当，故也得到所需。

在异常集上把 \(\pi(\lambda_t)\) 定为零，记所得核为 \(\Gamma\)。任取 \(0\le\eta\le\mu\)，令 \(\nu_\eta=\int\lambda_t\,d\eta(t)\le\nu\)。\(\pi\) 对 \(\nu_\eta\) 仍适当，且对应的 (a) 或 (b) 仍成立。对任意非负下半连续 \(f\) 于 \(Y\)，\(f\circ\pi\) 对 \(\nu_\eta\) 可测，且
\(\Gamma(t)^\bullet(f)=\lambda_t^\bullet(f\circ\pi)\) 局部 \(\eta\)-几乎处处。用 §3 命题 5(a) 或 (c) 得此参数函数可测，且
\[
 \int^\bullet\Gamma(t)^\bullet(f)\,d\eta(t)
 =\nu_\eta^\bullet(f\circ\pi)
 =\pi(\nu_\eta)^\bullet(f).
\]
对非负连续紧支撑测试函数，右端有限，故 \(\Gamma\) 标量本质可积，积分测度为 \(\pi(\nu_\eta)\)。一般 \(f\) 的等式正给 \(\eta\)-预适宜。对所有 \(\eta\le\mu\) 成立，故 \(\Gamma\) \(\mu\)-适宜，取 \(\eta=\mu\) 得 \(\int\Gamma(t)\,d\mu(t)=\pi(\nu)\)。

---
