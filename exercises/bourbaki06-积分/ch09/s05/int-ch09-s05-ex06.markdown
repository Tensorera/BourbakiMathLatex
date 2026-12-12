## 题面

设 $\mathbf{T}$ 为一个拓扑空间，$\mathbf{H}$ 为 $\mathbf{T}$ 上正测度组成的一个集合；假设下列条件成立：

**(V)** $\mathbf{T}$ 的每个点都有一个开邻域 $\mathbf{W}$，使得 $\sup_{\mu \in \mathbf{H}} \mu^{\bullet}(\mathbf{W})$ 有限。

最后，设 $\mathfrak{U}$ 为 H 上的一个超滤子。

**a)** 设 $\mathbf{K}$ 是 $\mathbf{T}$ 的一个紧子集。证明诱导测度 $\mu_{\mathbf{K}} (\mu \in \mathbf{H})$ 关于 $\mathfrak{U}$ 淡收敛到一个测度 $\pi^{\mathbf{K}}$（在 $\mathbf{K}$ 上）。

**b)** 设 $\mathbf{K}$ 与 $\mathbf{L}$ 是 $\mathbf{T}$ 的两个紧子集，且 $\mathbf{K} \subset \mathbf{L}$；证明 $(\pi^{\mathbf{L}})_{\mathbf{K}} \geqslant \pi^{\mathbf{K}}$。

**c)** 对 T 的每个紧子集 K，用 $i^{\mathbf{K}}$ 表示 K 到 T 中的典范单射。证明测度族 $i^{\mathbf{K}}(\pi^{\mathbf{K}})$ 有一个上确界 $\pi$（在 $\mathcal{M}_{+}(\mathrm{T})$ 中）。

**d)** 设 $f$ 是 $\mathbf{T}$ 上的一个下半连续正函数，$g$ 是 $\mathbf{T}$ 上具有紧支撑的一个上半连续正函数。证明 $\pi^{\bullet}(f) \leqslant \lim_{\mu, \mathfrak{U}} \mu^{\bullet}(f)$ 与 $\pi^{\bullet}(g) \geqslant \lim_{\mu, \mathfrak{U}} \mu^{\bullet}(g)$。

## 解答

**a)** 用满足 (V) 的有限多个开邻域覆盖 $K$，得到 $M_K=\sup_{\mu\in H}\mu^\bullet(K)<\infty$。紧空间 $K$ 上总质量至多 $M_K$ 的正测度集合淡紧（由 Riesz 表示和 Banach–Alaoglu），故诱导测度沿超滤子收敛到其中的 $\pi^K$。

**b)** 对 $0\le f\in\mathcal C(K)$，把 $f$ 在 $L\setminus K$ 上延拓成 0，得到 $L$ 上非负有界上半连续函数 $f^0$。因此
\[
\pi^K(f)=\lim_{\mu,\mathfrak U}\mu_L(f^0)\le\pi^L(f^0)=((\pi^L)_K)(f).
\]

**c)** 这些像测度由于 **b)** 有向递增。若 $W$ 是 (V) 的一个开邻域，$W\cap K$ 在 $K$ 上开，故由下半连续性
\[
i^K_*\pi^K(W)\le\lim_{\mu,\mathfrak U}\mu_K(W\cap K)\le\sup_{\mu\in H}\mu(W).
\]
这给出局部一致上界，本章 §1 的递增上确界定理遂给正测度 $\pi$。

**d)** 对固定 $K$，$f|_K$ 下半连续且非负，故
\[
(i^K_*\pi^K)^\bullet(f)\le\lim_{\mu,\mathfrak U}\mu_K^\bullet(f|_K)\le\lim_{\mu,\mathfrak U}\mu^\bullet(f).
\]
对 $K$ 取上确界即得第一项。设 $K$ 包含 $g$ 的紧支集，则 $g$ 在 $K$ 上为有界上半连续函数，从而
\[
\pi^\bullet(g)\ge(\pi^K)^\bullet(g|_K)\ge\lim_{\mu,\mathfrak U}\mu^\bullet(g).
\]
这里“上半连续正函数”按有限值理解，在紧支集上自动有界。若允许 $+\infty$，第二式一般须加有界性：例如在 $[0,1]$ 上取 $\mu_n=n^{-1}\delta_{1/n}$ 和 $g(0)=+\infty,\ g(x)=x^{-2}$（$x>0$），则极限测度为 0，右边却发散。

---
