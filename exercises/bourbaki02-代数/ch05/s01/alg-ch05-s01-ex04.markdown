## 题面

设 $\mathbf{G}$ 是一个交换群，以加法书写，并设 $p$ 是一个素数。用 $\mathbf{G}\left[\frac{1}{p}\right]$ 表示交换群 $\mathbf{G} \otimes_{\mathbf{Z}} \mathbf{Z}\left[\frac{1}{p}\right]$ 。证明：若 $\mathbf{K}$ 是一个特征为 $p$ 的域，则群代数 $\mathbf{K}[\mathbf{G}]$ 的完全闭包是群代数 $\mathbf{K}^{p^{-\infty}}\left[\mathbf{G}\left[\frac{1}{p}\right]\right]$ 。

## 解答

令 $P=K^{p^{-\infty}}$、$H=G[1/p]$，并通过 $G\to H$ 与 $K\to P$ 给出 $u\colon K[G]\to P[H]$。在 $P[H]$ 上，Frobenius 逐系数取 $p$ 次幂并将基元 $[h]$ 送到 $[ph]$。$P$ 完全，且乘 $p$ 是 $H$ 的自同构，所以该 Frobenius 是双射，$P[H]$ 为完全环。

设 $B$ 是任一特征 $p$ 的完全环，且给定同态 $f\colon K[G]\to B$。$f$ 在 $K$ 上的限制唯一延拓到 $P$。另一方面，$f$ 在群基元上给出 $G\to B^\times$ 的群同态。$B^\times$ 上取 $p$ 次幂也是双射，因为一个元素的 $p$ 次幂为单位时该元素本身为单位。由 $\mathbb Z[1/p]$ 局部化的泛性质，此群同态唯一延拓到 $H$。两个延拓在交换环 $B$ 中给出唯一的群代数同态 $P[H]\to B$，并且经过 $u$ 恰为 $f$。这就是完全闭包的泛性质，即使 $G$ 中有 $p$ 挠元也适用。

---
