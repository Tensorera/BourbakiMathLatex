## 题面

设 G 是一个连通图，其顶点集 S 非空。我们称 $\operatorname{diam}(G)$（度量空间 (S, $d_{\mathrm{G}}$) 的直径）为 G 的直径。

**a)** 证明 $\text{diam}(G) \leqslant \text{Card}(S)-1$。对哪些图该不等式取等号？

**b)** 设 v 是一个整数 $\geqslant 2$，使得 G 的每个顶点的次数至多为 v。证明 $\text{Card}(S) \leqslant v^{\text{diam}(G)}$。对哪些图该不等式取等号？

**c)** 设 n 是一个满足 $n \geqslant 2$ 的整数。设 $T_{n}$ 是 $S_{n}$ 中由支集为 $\{m, m + 1\}$（$m \in \{1, \ldots, n - 1\}$）的对换组成的子集。证明 Cayley 图 $\mathcal{G}(\mathfrak{S}_{n}, \mathrm{T}_{n})$ 的直径等于 $n(n - 1)/2$。

**d)** 设 n 是一个满足 $n \geqslant 2$ 的整数。设 $\tau$ 是支集为 $\{1,2\}$ 的对换，$\sigma$ 是循环 $(1,2,\ldots,n) \mapsto (2,3,\ldots,n,1)$，它属于群 $S_n$。设 $G_n$ 是 Cayley 图 $\mathcal{G}(\mathfrak{S}_n,\{\sigma,\tau\})$。证明 $n(n-1)/6 \leqslant \text{diam}(G_n) \leqslant 3n(n-1)/2$。（设 T 是由序列 $(x,y,z)$（元素取自 $\{1,\ldots,n\}$，满足 $x \textless{} y \textless{} z$）构成的集合。若 $t=(x,y,z)\in\text{T}$，称置换 $\lambda\in S_n$ 保持 t 的循环次序，如果有 $\lambda(x)<\lambda(y)<\lambda(z)$，或 $\lambda(y)<\lambda(z)<\lambda(x)$，或 $\lambda(z)<\lambda(x)<\lambda(y)$。注意置换 $\sigma$ 保持 T 的每个元素的循环次序，而置换 $\tau$ 保持 T 的每个不形如 $(1,2,x)$ 的元素的循环次序。由此推出从恒同置换到置换 $(1,\ldots,n) \mapsto (n,n-1,\ldots,1)$ 的距离至少等于 $n(n-1)/6$。）

## 解答

---
