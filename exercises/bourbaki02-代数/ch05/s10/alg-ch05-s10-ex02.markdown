## 题面

设 K 为一个域， $f_{0}$ 为 K[X] 中一个次数为 n 的不可约且可分的多项式；设 $\alpha_{i}$ ( $1 \leqslant i \leqslant n$ ) 为它在 N 中的根，其中 N 是 $f_{0}$ 的一个分裂域。设 F 为有理分式域 $\mathrm{N}(\mathbf{X}_{1}, \mathbf{X}_{2}, \ldots, \mathbf{X}_{n})$ ，E 为 F 的子域 $\mathrm{K}(\mathbf{X}_{1}, \mathbf{X}_{2}, \ldots, \mathbf{X}_{n})$ ；F 是 E 的伽罗瓦扩张，且 $\operatorname{Gal}(\mathrm{E}/\mathrm{F})$ 典范同构于 $\operatorname{Gal}(\mathrm{N}/\mathrm{K})$ (V，第 71 页，定理 5；V，第 154 页，习题 8)。证明若 $\theta = \alpha_{1}\mathbf{X}_{1} + \alpha_{2}\mathbf{X}_{2} + \cdots + \alpha_{n}\mathbf{X}_{n}$ ，则 $\mathrm{F} = \mathrm{E}(\theta)$ ，并且极小多项式 $g_{1}$ （ $\theta$ 在 E[T] 中的）是该多项式的一个不可约因子

$$
f (T) = \prod_ {\sigma \in \mathfrak {S} _ {n}} \left(T - \alpha_ {1} X _ {\sigma (1)} - \alpha_ {2} X _ {\sigma (2)} - \dots - \alpha_ {n} X _ {\sigma (n)}\right).
$$

每个置换 $\sigma \in \mathfrak{S}_n$ 定义了 E 的一个 K-自同构，仍记为 $\sigma$ ，由条件 $\sigma(X_i) = X_{\sigma(i)}$ （对 $1 \leqslant i \leqslant n$ ）给定；证明 $\operatorname{Gal}(N/K)$ 同构于 $\mathfrak{S}_n$ 的由置换 $\sigma$ （满足 $\sigma(g_1) = g_1$ ）组成的子群。进一步地，若 $f = g_1g_2 \ldots g_r$ 是 $f$ 在 E[T] 中的不可约因子分解，证明对每个指标 $j$ （满足 $1 \leqslant j \leqslant r$ ）存在一个置换 $\sigma_j \in \mathfrak{S}_n$ 使得 $\sigma_j(g_1) = g_j$ .

## 解答

题中的 $\operatorname{Gal}(E/F)$ 应为 $\operatorname{Gal}(F/E)$。每个 $N/K$ 的自同构固定不定元而扩到 $F$，而代数独立性使 $K$ 的任一向量空间基在扩标后仍独立，故 $[F:E]=[N:K]$。所以这些自同构正好是全部。若一个自同构固定 $\theta$，比较各 $X_i$ 的系数知它固定全部 $\alpha_i$，故为恒等。于是 $\theta$ 的轨道大小为 $[F:E]$，从而 $F=E(\theta)$。

给每个 $\sigma\in S_n$ 记 $L_\sigma=\sum_i\alpha_iX_{\sigma(i)}$。这些线性式两两不同。令 $G\subseteq S_n$ 为 Galois 群在根上的像。系数自同构 $g\in G$ 将 $L_\sigma$ 送到 $L_{\sigma g^{-1}}$。所以 $f=\prod_\sigma(T-L_\sigma)$ 的系数在 $E$ 内，且其不可约因子对应于集合 $\sigma G$，$g_1$ 对应于 $G$ 本身。变量置换 $\tau$ 将 $L_\sigma$ 送到 $L_{\tau\sigma}$，故保持 $g_1$ 当且仅当 $\tau G=G$，也就是 $\tau\in G$。同一事实还说明变量置换传递地置换所有不可约因子。

---
