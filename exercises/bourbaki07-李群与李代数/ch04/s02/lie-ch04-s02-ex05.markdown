## 题面

**第 5 题**

设 $\Sigma = (G, B, N, S)$ 为一个 Tits 系统。置 $T = B \cap N$，并令 $\tilde{N}$ 为 $N$ 的正规化子。

**a)** 设 $b \in B \cap \hat{N}$。证明 $bnb^{-1}n^{-1} \in B \cap N$ 对所有 $n \in N$ 成立（置 $bn = n'b$，并使用定理 1），且 b 属于共轭子群的交 $\tilde{T}$，其中共轭子群为 $nBn^{-1}$（对所有 $n \in N$）。证明 $\tilde{T} \cap N = T$。

若 $\tilde{\mathrm{T}} = \mathrm{T}$，则称 $\Sigma$ 是饱和的。

**b)** 置 $\tilde{N} = N.\tilde{T}$。证明 $\tilde{N}$ 是 G 的一个子群，包含 $\tilde{T}$ 这个正规子群，且 $\tilde{N} \cap B = \tilde{T}$。证明 N 到 $\tilde{N}$ 的嵌入定义了从 $\Sigma$ 的 Weyl 群 W 到 $\tilde{N}/\tilde{T}$ 的同构。

**c)** 证明 $(\mathbf{G},\mathbf{B},\tilde{\mathbf{N}},j(\mathbf{S}))$ 是一个饱和的 Tits 系统，称为与 $\Sigma$ 相关的 Tits 系统。

## 解答

**a)** 若 $b\in B$ 且正规化 $N$，则 $n'=bnb^{-1}\in N$ 与 $n$ 在同一 $B$ 双陪集。Bruhat 唯一性给 $n'n^{-1}\in T$。于是 $n^{-1}bn\in B$ 对所有 $n\in N$ 成立，故 $b\in\widetilde T=\bigcap_{n\in N}nBn^{-1}$。因为 $T$ 在 $N$ 中正规而 $\widetilde T\subset B$，有 $\widetilde T\cap N=T$。

**b)** 为避免题面重用符号，令 $N^*=N\widetilde T$。$N$ 置换上述交的因子，故正规化 $\widetilde T$，从而 $N^*$ 是群且 $\widetilde T$ 正规。若 $n t\in B$、$t\in\widetilde T$，则 $n\in N\cap B=T$，故 $N^*\cap B=\widetilde T$。商群同构由 $N\cap\widetilde T=T$ 得到。

**c)** Weyl 群代表仍可选于 $N$，因此双陪集与全部 Tits 公理保持。又
$$
\bigcap_{a\in N^*}aBa^{-1}=\bigcap_{n\in N}nBn^{-1}=\widetilde T ,
$$
因为右因子 $\widetilde T$ 包含于 $B$。这正是饱和性。

---
