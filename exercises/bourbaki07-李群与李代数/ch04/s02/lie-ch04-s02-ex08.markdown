## 题面

**第 8 题**

设 $(\mathrm{G},\mathrm{B},\mathrm{N},\mathrm{S})$ 为一个 Tits 系统；置 $T=B\cap N$，W=N/T。令 $\tilde{G}$ 为包含 G 为正规子群的一个群。假设对所有 $h\in\tilde{G}$，都存在 $g\in G$，使得 $hBh^{-1}=gBg^{-1}$ 且 $hNh^{-1}=gNg^{-1}$。令 $\hat{B}$（分别为 $\hat{N}$）为 $\tilde{G}$ 中 B（分别为 N）的正规化子；置 $\Gamma=\hat{B}\cap\hat{N}$、$\hat{N}=\Gamma.N$ 和 $\tilde{T}=\tilde{N}\cap B$。

**a)** 证明 $\tilde{\mathbf{G}} = \Gamma .\mathbf{G}$、$\hat{\mathbf{B}} = \Gamma .\mathbf{B}$、$\Gamma \cap \mathrm{B} = \Gamma \cap \mathrm{G}$ 以及 $\tilde{\mathbf{T}} = (\Gamma \cap \mathbf{B}).\mathbf{T}$。因此，群 $\Omega = \Gamma /(\Gamma \cap \mathrm{B})$、$\tilde{\mathbf{G}} /\mathbf{G}$ 和 $\hat{\mathbf{B}} /\mathbf{B}$ 典范同构。若 $\varPhi \subset \varOmega$，且 $\mathbf{H}$ 是 $\mathbf{G}$ 的包含 $\Gamma \cap \mathrm{B}$ 的子群，则以 $\varPhi \mathrm{H}$ 表示子集 $\varphi \mathrm{H}$（其中 $\varphi \in \varPhi$）的并集。

**b)** 证明 $\tilde{T}$ 在 $\tilde{N}$ 中正规（为证明 $n\gamma n^{-1} \in \tilde{N}$ 对 $n \in \tilde{N}$ 和 $\gamma \in \Gamma \cap B$ 成立，使用习题 5 a)），并且 $N \cap \tilde{T} = T$、$\Gamma \cap \tilde{T} = \Gamma \cap B$。因此，将 N（分别为 $\Gamma$）嵌入 $\tilde{N}$，可将 W（分别为 $\Omega$）认作 $\tilde{W} = \tilde{N}/\tilde{T}$ 的一个子群。证明 $\Omega$ 正规化 S，且 $\tilde{W}$ 是 $\Omega$ 与 W 的半直积。

**c)** 证明对所有 $s \in S$ 和所有 $u \in \tilde{W}$，

$$
\mathrm{BsBuB} \subset (\mathrm{BuB}) \cup (\mathrm{BsuB}).
$$

**d)** 证明映射 $u \mapsto BuB$ 是从 $\tilde{W}$ 到 $B\backslash\tilde{G}/B$ 的双射（使用定理 1 以及 $\Gamma$ 正规化 B 这一事实）。

**e)** 令 $\mathfrak{B}$ 为二元组 $(\varPhi, X)$ 的集合，其中 $\varPhi$ 是 $\Omega$ 的子群，且 $X$ 是 $X$ 的子集并被 $\varPhi$ 正规化。置 $G_{(\varPhi, X)} = \varPhi G_X = B \varPhi W_X B$（沿用第 5 项的记号）。证明映射 $(\varPhi, X) \mapsto G_{(\varPhi, X)}$ 是从 $\mathfrak{B}$ 到 $\tilde{G}$ 中包含 $B$ 的子群集合的双射。推广第 5 项定理 3 的断言 $b)$ 和 $c)$，以及命题 2。

证明 $\mathrm{G}_{(\varPhi,\mathrm{X})}$ 在 $\tilde{G}$ 中的正规化子是子群 $\mathrm{G}_{(\varPhi',\mathrm{X})}$，其中 $\varPhi'$ 是 $\Omega$ 中同时正规化 $\varPhi$ 和 X 的元素所成的集合。

**f)** 证明 $G_{(\Phi, \mathsf{X})}$ 是 $\tilde{\mathbf{G}}$ 的极大子群，当且仅当以下两个条件之一得到满足：

**(i)** $X = S$ 且 $\varPhi$ 是 $\varOmega$ 的极大子群；

**(ii)** $\Phi = \Omega$ 且 $\Phi$ 在 $S - X$ 上传递地作用（该集合非空）。

证明 $G_{(\Phi,X)}$ 在不包含 G 的 $\tilde{G}$ 的子群集合中是极大子群，当且仅当

**(iii)** $X \neq S$，$\Phi$ 是 $X$ 在 $\Omega$ 中的正规化子，且在 $S - X$ 上传递地作用。

$g)$ 设 $\Phi$ 为 $\Omega$ 的正规子群，并置 $G' = \Phi G$、$B' = \Phi B$、$N' = \Phi N$ 和 $T' = B' \cap N'$。证明 $T' = \Phi \tilde{T}$，且 $T'$ 在 $N'$ 中正规，当且仅当 $\Phi$ 的每个元素都与 $W$ 的每个元素交换。证明此时 $G'$ 在 $\tilde{G}$ 中正规，且 $N$ 到 $N'$ 的嵌入定义了同构 $j$，它从 $W$ 到 $W' = N'/T'$；并且 $(G', B', N', S')$（其中 $S' = j(S)$）是 Tits 系统。

## 解答

---
