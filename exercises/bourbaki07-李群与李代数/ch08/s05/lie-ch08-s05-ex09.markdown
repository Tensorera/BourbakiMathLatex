## 题面

**第 9 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 R 为既约根系，B 为 R 的一个基，且 $(\mathfrak{g}_{0}, \mathfrak{h}_{0}, \mathrm{B}, (X_{\alpha})_{\alpha \in \mathrm{B}})$ 为相应的带标架半单李代数（§4）。令 $\bar{k}$ 为 k 的代数闭包，令 $\rho : \operatorname{Gal}(\bar{k}/k) \to \operatorname{Aut}(\mathrm{R}, \mathrm{B})$ 为连续同态（参见~习题8）；若 $\sigma \in \operatorname{Gal}(\bar{k}/k)$，以 $\rho_{\sigma}$ 表示 $\bar{g}_{0} = \bar{k} \otimes_{k} g_{0}$ 的 k-线性自同构，使得 $\rho_{\sigma}(X_{\alpha}) = X_{\rho(\sigma)\alpha}$。另一方面，$\operatorname{Gal}(\bar{k}/k)$ 在 $\bar{k}$ 上的自然作用可以延拓为在 $\bar{g}_{0}$ 上的作用。令 g 为 $\bar{g}_{0}$ 的子集，由满足 $\rho_{\sigma}(x) = \sigma^{-1}.x$ 对所有 $\sigma \in \operatorname{Gal}(\bar{k}/k)$ 成立的元素 x 构成。

**a)** 证明 $\mathfrak{g}$ 是 $k$-李子代数，包含于 $\bar{\mathfrak{g}}_0$；并且 $\mathfrak{g}$ 到 $\bar{\mathfrak{g}}_0$ 的嵌入延拓为从 $\bar{k} \otimes_k \mathfrak{g}$ 到 $\bar{\mathfrak{g}}_0$ 的一个同构。特别地，$\mathfrak{g}$ 是半单的。

**b)** 令 $\mathfrak{b}_0$ 为 $\mathfrak{g}_0$ 的子代数，它由 $\mathfrak{h}_0$ 和 $X_{\alpha}$ 生成。置

$$
\bar {\mathfrak {b}} _ {0} = \bar {k} \otimes_ {k} \mathfrak {b} _ {0}, \quad \mathfrak {h} = \mathfrak {g} \cap \bar {\mathfrak {b}} _ {0}, \quad \bar {\mathfrak {h}} _ {0} = \bar {k} \otimes_ {k} \mathfrak {h} _ {0}, \quad \mathfrak {h} = \mathfrak {g} \cap \bar {\mathfrak {h}} _ {0}.
$$

证明 $\bar{k}\otimes_{k}b=\bar{b}_{0}$ 且 $\bar{k}\otimes_{k}h=\bar{h}_{0}$，从而 b 是 g 的 Borel 子代数，而 h 是包含于其中的嘉当子代数。

**c)** 证明与代数 g 相关联的同态 $\pi$（参见~习题8）等于 $\rho$。

## 解答

**a)** 用带标架的生成元和关系构造图自同构 $\rho_\sigma$，它由 $k$ 上的自同构延拓而来，故与系数上的 Galois 作用交换。于是 $d_\sigma=\sigma\rho_\sigma$ 构成半线性作用，并保持李括号。题设 $\mathfrak g$ 正是该作用的不动点。取有限 Galois 扩张 $L/k$，使 $\operatorname{Gal}(\bar k/L)\subseteq\ker\rho$。先对此开正规子群取不动点得到 $L\otimes_k\mathfrak g_0$，再用有限扩张 $L/k$ 的线性 Galois 下降，得到 $L\otimes_k\mathfrak g\simeq L\otimes_k\mathfrak g_0$。延拓到 $\bar k$ 即所求，且 Killing 形式在延拓后非退化，所以 $\mathfrak g$ 半单。

**b)** 第一个写为 $\mathfrak h$ 的交应为 $\mathfrak b=\mathfrak g\cap\bar{\mathfrak b}_0$。因为 $d_\sigma$ 保持 $\bar{\mathfrak b}_0$ 和 $\bar{\mathfrak h}_0$，在各子空间上同样作下降即可。Borel 和嘉当性质可在 $\bar k$ 上检验。

**c)** 以 b) 得到的一对计算典则根基上的作用。系数 Galois 作用逐个保持原分裂根，而 $\rho_\sigma$ 把标记 $\alpha$ 送到 $\rho(\sigma)\alpha$，故 $\pi=\rho$。

---
