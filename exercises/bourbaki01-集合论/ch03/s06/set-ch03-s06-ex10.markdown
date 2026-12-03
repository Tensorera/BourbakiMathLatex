## 题面

让 $\omega$ 或 $\omega_0$ 表示序数 Ord (N) （ $\S 2$ ，练习14）。所有整数的集合于是成为一个良序集，与所有 $< \omega$ 的序数的集合同构。对于每个整数 $n$ 我们再次用 $n$ （通过滥用语言）表示序数Ord（[0, n]).

(a) 证明对于每个基数 $\mathfrak{a}$ ，关系“ $\xi$ 是一个序数且 Card $(\xi) < \mathfrak{a}$ ” 是收集性的（使用策梅洛定理）。设 $W(\mathfrak{a})$ 表示所有序数 $\xi$ （满足 Card $(\xi) < \mathfrak{a}$ ）所成的集合 .

(b) 对于每个序数 $\alpha > 0$ ，定义函数 $f_{\lambda}$ ，在良序集 $\mathrm{O}'(\alpha)$ （序数 $\leqslant \alpha$ 所成的良序集）上通过超限归纳如下： $f_{\alpha}(0) = \omega_0 = \omega$ ，并且对于每个序数 $\xi$ 使得 $0 < \xi \leqslant \alpha$ , $f_{\alpha}(\xi)$ 是由满足以下条件的序数 $\zeta$ 组成的集合的最小上界（§ 2，习题 14 (d)）：$\operatorname{Card}(\zeta) \leqslant \operatorname{Card}(f_{\alpha}(\eta))$ 至少对于一个序数 $\eta < \xi$ . 证明：如果 $0 \leqslant \eta < \xi \leqslant \alpha$ ，那么 $\operatorname{Card}(f_{\alpha}(\eta)) < \operatorname{Card}(f_{\alpha}(\xi))$ 并且，如果 $\xi \leqslant \alpha \leqslant \beta$ ，那么 $f_{\alpha}(\xi) = f_{\beta}(\xi)$ 。令 $\omega_{\alpha} = f_{\alpha}(\alpha)$ ; $\omega_{\alpha}$ 被称为指标为 $\alpha$ 的初始序数。我们有 $\omega_{\alpha} \geqslant \alpha$ 。令 $\aleph_{\alpha} = \operatorname{Card}(\omega_{\alpha})$ ; $\aleph_{\alpha}$ 被称为指标为 $\alpha$ 的aleph。特别地， $\aleph_0 = \operatorname{Card}(\mathbf{N})$ .

(c) 证明：对于每一个无限基数 $\mathfrak{a}$ ，最小上界 $\lambda$ ——序数集合 $W(\mathfrak{a})$ 的最小上界——是一个初始序数 $\omega_{\alpha}$ ，以及 $\mathfrak{a} = \aleph_{\alpha}$ （考虑最小的序数 $\mu$ 使得 $\omega_{\mu} \geqslant \lambda$ ）；换言之， $\omega_{\alpha}$ 是最小的序数 $\xi$ 使得 $\operatorname{Card}(\xi) = \aleph_{\alpha}$ 。对于每个序数 $\alpha$ ，映射 $\xi \to \aleph_{\xi}$ （定义在 $O'(\alpha)$ 上）是从良序集 $O'(\alpha)$ 到由基数组成的良序集（ $\leqslant \aleph_{\alpha}$ ）上的同构；特别地， $\aleph_{\alpha+1}$ 是最小的基数 $> \aleph_{\alpha}$ . 证明：如果 $\alpha$ 没有前驱，则对于每一个严格递增映射 $\xi \to \sigma_{\xi}$ （从序数 $\beta$ 到 $\alpha$ 中），使得 $\alpha = \sup_{\xi \in \Omega} \sigma_{\xi}$ ，我们有

$$
\sum_ {\xi <   \beta} \aleph_ {\sigma_ {\xi}} = \aleph_ {\alpha}.
$$

(d) 由(c)推出， $\omega_{\xi}$ 是一个正规序数泛函符号（§2，习题17）。

## 解答

---
