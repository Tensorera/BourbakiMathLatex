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

记同时正规化 $B,N$ 的群为 $\Gamma$，令 $N^*=\Gamma N$、$T^*=N^*\cap B$，以区别题面的两个 $\hat N$ 记号。令 $\Gamma_\Phi$ 表示 $\Phi\subset\Omega$ 在 $\Gamma$ 的原像。

**a)** 对 $h\in\widetilde G$，题设的 $g^{-1}h$ 在 $\Gamma$，得 $\widetilde G=\Gamma G$。若 $h$ 正规化 $B$，可取其分解中的 $G$ 因子也正规化 $B$，而 $B$ 在 $G$ 中自正规化，故 $\widehat B=\Gamma B$，且 $\Gamma\cap G=\Gamma\cap B$。若 $\gamma n\in B$ 则 $\gamma\in\Gamma\cap G=\Gamma\cap B$，且 $n\in T$。故 $T^*=(\Gamma\cap B)T$。这也给出三个自然商群等同。

**b)** $\Gamma$ 同时正规化 $B,N,T$，所以 $N^*=\Gamma N$ 是群。$n\in N,\ \gamma\in\Gamma\cap B$ 时，习题 5(a) 给 $\gamma n\gamma^{-1}n^{-1}\in T$，进而 $n\gamma n^{-1}\in T(\Gamma\cap B)$。故 $T^*$ 在 $N^*$ 中正规，两个交分别为 $T$ 与 $\Gamma\cap B$。商中 $W$ 正规、与 $\Omega$ 交平凡，且生成全商，故 $\widetilde W=W\rtimes\Omega$。$\Gamma$ 保持双陪集乘法，尤其保持“$B$ 与一双陪集的并构成真子群”的性质，故 $\Omega$ 置换 $S$。

**c)、d)** 写 $u=w\omega$ 并选择代表 $n\gamma$。因 $\gamma$ 正规化 $B$，有 $BuB=C(w)\gamma$。右乘 $\gamma$ 于原 Tits 包含即得 c)。$\widetilde G/G$ 区分不同 $\omega$，固定 $\omega$ 时右乘 $\gamma^{-1}$ 化为原 Bruhat 分解，证明双射。

**e)** 这里 $X\subset S$。若 $H\supset B$，有 $H\cap G=G_X$。对 $h=\gamma g\in H$，因 $hBh^{-1}\subset G_X$，有 $gBg^{-1}\subset G_{\gamma^{-1}X}$。用第 5 项命题 3 得 $g\in G_{\gamma^{-1}X}$，故 $h\in G_X\gamma$，于是 $\gamma\in H$。因此 $H=\Gamma_\Phi G_X$，其中 $\Phi$ 是 $H$ 在 $\widetilde G/G$ 的像；它正规化 $X$，因为 $H$ 正规化 $H\cap G$。反之每对这样的 $(\Phi,X)$ 给出子群，且参数由上述交与像唯一恢复。其双陪集标签正是 $\Phi W_X$。因此包含等价于两个坐标分别包含，任意交由参数分别取交得到。第 5 项命题 2 的推广是
$$
G_{(\Phi,X)}uG_{(\Psi,Y)}
= B\,(\Phi W_X)u(\Psi W_Y)\,B ,
$$
右边按标签取并。对 $\Omega$ 代表乘法是精确的，对两侧简单字母可逐步用 c) 及其右版本得到包含；每个要求的标签积由代表元实现，得反向。

若 $h$ 正规化 $H=G_{(\Phi,X)}$，它也正规化 $G_X$。写 $h=\gamma g$，和前面一样从 $hBh^{-1}\subset G_X$ 得 $h=x\gamma$，$x\in G_X$。于是 $\gamma$ 必须正规化 $X$，并在商中正规化 $\Phi$。反向这两条件显然足够，故正规化子参数为 $(\Phi',X)$。

**f)** 若 $X=S$，极大性恰为商子群 $\Phi$ 极大。若 $X\ne S$ 且 $H$ 极大，则必须 $\Phi=\Omega$，否则 $G_{(\Phi,S)}$ 为真中间群。在 $\Phi=\Omega$ 时，真子群极大恰要求补集 $S\setminus X$ 为单个轨道。若只在不包含 $G$ 的子群中比较，先可把 $\Phi$ 扩到 $N_\Omega(X)$，所以极大者须已如此；随后能否保持 $X$ 真子集而扩大，恰由补集是否有多个 $\Phi$-轨道决定，得 (iii)。

**g)** 用 $G'=\Gamma_\Phi G$、$B'=\Gamma_\Phi B$、$N'=\Gamma_\Phi N$ 解释原像。因 $N^*$ 中的元素用 $\gamma n$ 表示，比较其商的 $\Omega$ 坐标及与 $B$ 的交，得到 $T'=B'\cap N'=\Gamma_\Phi T^*$。在 $N^*/T^*=W\rtimes\Omega$ 中，$T'/T^*=\Phi$。在对应子群 $W\rtimes\Phi$ 中，$\Phi$ 正规等价于其作用于 $W$ 平凡：交换时明显，反过来与 $W$ 的交换子同时在 $W$ 与 $\Phi$，只能为一。$G'$ 是 $\widetilde G/G$ 中正规子群的原像，故正规。此时 $N'/T'\simeq W$。生成与阶条件保留，且 $B'$ 由 $B$ 和正规化 $B$ 的 $\Gamma_\Phi$ 生成。$\Phi$ 中心化 $W$ 意味着简单代表与 $\Gamma_\Phi$ 可交换到因子 $T^*\subset B$ 为止，故用原 (T3) 即给 $B'$ 的 (T3)。原 (T4) 的反例元仍有效，因为 $B'\cap G=B$，遂为 Tits 系统。

---
