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

**(a)** 取大小为 $\mathfrak a$ 的集合 $X$。所有可良序的 $X$ 的子集及其良序关系构成一个集合，可编码在 $\mathfrak P(X)\times\mathfrak P(X\times X)$ 中。取其中底集基数小于 $\mathfrak a$ 的那些关系的序型，由替换公理得到一个集合。任一大小小于 $\mathfrak a$ 的序数都有这种代表，故这就是 $W(\mathfrak a)$。同理，基数不超过一个给定基数的所有序数也成集合。

**(b)** 上述后一个序数集是一段真初段，其上确界为大于该基数的最小初始序数。题中的超限递归因此在每一步有意义，并得到初始序数。若 $\eta<\xi$，在第 $\xi$ 步所取的序数集合至少含所有与 $f_\alpha(\eta)$ 等势的序数。其并及上确界不能仍有该基数：大小为该基数的任意无限序数的后继仍有同基数，所以这些序数没有最大一个；若上确界也在同一集合中，便产生矛盾。故 $\operatorname{Card}f_\alpha(\eta)<\operatorname{Card}f_\alpha(\xi)$。不同终点的递归在重叠部分逐步给同一值（超限归纳），所以 $\omega_\xi$ 和 $\aleph_\xi$ 定义良好。严格递增性蕴含 $\omega_\xi\ge\xi$。

**(c)** 令 $\lambda$ 为基数 $\mathfrak a$ 的最小序数代表。$W(\mathfrak a)$ 正是 $\lambda$ 的真初段，而无限初始序数不能是后继（无限序数与其后继等势），故其上确界为 $\lambda$。取使 $\omega_\mu\ge\lambda$ 的最小 $\mu$，存在性来自 $\omega_\mu\ge\mu$。对每个 $\eta<\mu$，归入第 $\mu$ 步定义的序数其基数至多 $\aleph_\eta<\mathfrak a$，所以都小于 $\lambda$，从而 $\omega_\mu\le\lambda$。若 $\mu=0$，则 $\lambda$ 是最小无限初始序数 $\omega$。故总有 $\omega_\mu=\lambda$，$\aleph_\mu=\mathfrak a$。按递增性，指标前段与不超过 $\aleph_\alpha$ 的**无限**基数序同构；有限基数不在此枚举中。

若 $\alpha$ 为非零极限序数，则递归给出 $\omega_\alpha=\sup_{\eta<\alpha}\omega_\eta$，因为定义中的第 $\eta$ 个上界为 $\omega_{\eta+1}$，而 $\eta+1<\alpha$。对题设共尾 $(\sigma_\xi)_{\xi<\beta}$，$\sup_\xi\aleph_{\sigma_\xi}=\aleph_\alpha$，且 $|\beta|\le|\alpha|\le\aleph_\alpha$。故其基数和既至少此上确界又至多 $|\beta|\aleph_\alpha=\aleph_\alpha$。若把“没有直接前元”也包括 $0$，该式须另排除 $0$，因为空和为零。

**(d)** $\xi\mapsto\omega_\xi$ 严格递增且在每个非零极限序数处连续，这就是正规序数函数的定义。

---
