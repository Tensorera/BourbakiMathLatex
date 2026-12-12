## 题面

设 $\mathbf{T}$ 是一个波兰空间，$(\mu_n)$ 是 $\mathbf{T}$ 上一列紧收敛到测度 $\mu$ 的有界正测度。用 $\mathfrak{C}$ 表示具有下列性质的子集 $\mathbf{A}$（$\mathbf{T}$ 的）所成的集合：对每个 $\varepsilon > 0$，存在紧子集 $\mathbf{K}$（$\mathbf{A}$ 的），使得 $\sup_{n} \mu_n(\mathbf{A} - \mathbf{K}) < \varepsilon$。用 $\mathfrak{D}$ 表示子集 $\mathbf{A}$（$\mathbf{T}$ 的，与其余集一起都属于 $\mathfrak{C}$）所成的集合。

**a)** 若集合 A 与 A' 属于 C，则 $A \cup A'$ 与 $A \cap A'$ 也属于 C；由此推出 D 是 T 的子集所成的一个集环。

**b)** T 的每个边界为 $\mu$ -可忽略的子集 A 都属于 $\mathfrak{D}$（对 A 的内部应用 Prokhorov 定理，并利用 Exer. 2 e)）。

**c)** 每个 $\mathbf{A} \in \mathfrak{D}$ 都是序列 $(\mu_n)$ 的收敛集（cf. Exer. 2）；反之，每个开或闭的收敛集都属于 $\mathfrak{D}$。

**d)** 设 $\mathbf{A} \in \mathfrak{D}$。证明存在一列两两不相交的紧集 $\mathbf{K}_p$ 与子集 $\mathbf{N}$（$\mathbf{T}$ 的），它们具有下列性质：$\alpha$ ) 每个 $\mathbf{K}_p$ 都是序列 $(\mu_n); \beta)$ 的收敛集；$\mathbf{A} \subset \mathbf{N} \cup \bigcup_{p} \mathbf{K}_p$ 且 $\bigcup_{p} \mathbf{K}_p \subset \mathbf{A} \cup \mathbf{N}; \gamma)$ 对每个 $\varepsilon > 0$，存在开邻域 $\mathbf{U}$（$\mathbf{N}$ 的），使得 $\sup_{n}\mu_n(\mathbf{U}) < \varepsilon$（对 $\mathbf{T}$ 的一个适当的子空间（它是一列开集的交）应用 Exer. 2 f) 与 Prokhorov 定理）。

## 解答

记 $\eta=\mu+\sum_{n\ge1}c_n\mu_n$，其中 $c_n>0$ 且选得此测度有限；例如给每项总质量乘上至多 $2^{-n}$ 的权重。下面先按题中所有子集和上测度的约定处理，并注明 Borel 限制。

**a)** 若 $K\subset A$、$K'\subset A'$ 各为统一紧逼近，则 $K\cup K'$ 与 $K\cap K'$ 分别逼近 $A\cup A'$、$A\cap A'$，因为对应余差都包含于 $(A\setminus K)\cup(A'\setminus K')$。上测度次可加性控制其误差。对同时拥有此性质的集合及补集，应用这两个运算并结合 De Morgan 公式可知 $\mathfrak D$ 为集环，且对补集封闭。

**b)** 任意边界 $\mu$ 零的集合，若允许它对某个 $\mu_n$ 不可测，则原结论为假。取 $T=[0,1]^2$，令 $\mu_1$ 为底边上的 Lebesgue 测度，$\mu_n=\mu=\delta_{(0,1)}$ 对 $n\ge2$。取底边的 Vitali 子集 $A$，有正 $\mu_1$ 上测度但其每个紧子集 $\mu_1$ 测度为零。$\mu(\partial A)=0$，却 $A\notin\mathfrak C$。在 $A$ 为所有 $\mu_n$ 可测的条件下（特别是 $A$ 为 Borel 集时），原结论成立。习题 2 说明 $A^\circ$ 和 $(T\setminus A)^\circ$ 是开收敛集。其限制测度在相应开子空间也紧收敛，因从子空间送回的映射在正测度上保紧收敛（本节命题 8）。开子空间仍为波兰，Prokhorov 因而给出 $A^\circ$ 的统一紧逼近。闭集 $\partial A$ 的 $\mu_n$ 质量趋零，故对于充分大的 $n$，$A\setminus A^\circ$ 的质量可任意小；其余有限个 $n$ 则用各自的可测性和紧集内正则性，取 $A$ 中紧集补足，有限并后便得到 $A$ 的统一紧逼近。同理处理补集，得 $A\in\mathfrak D$。

**c)** 若 $A\in\mathfrak D$，对每个 $\varepsilon$ 取紧集 $K\subset A$、$L\subset T\setminus A$ 使所有 $\mu_n$ 对两个余差的上测度 $<\varepsilon$。因 $T\setminus(K\cup L)$ 开，Portmanteau 又给 $\mu(T\setminus(K\cup L))\le2\varepsilon$。沿 $\varepsilon\downarrow0$ 取一列这样的 $K,L$ 表明 $A$ 对 $\eta$ 完备可测：由两列紧集的并夹逼，所差的余集 $\eta$ 零。对每个 $0\le f\in\mathcal C^b(T)$，由 $f\mathbf1_K$ 上半连续，
\[
\limsup_n\mu_{n,A}(f)\le\mu_K(f)+\varepsilon\|f\|_\infty\le\mu_A(f)+\varepsilon\|f\|_\infty.
\]
对补集同样估计，再用 $\mu_n(f)\to\mu(f)$ 得到反向下界，令 $\varepsilon\to0$。因此限制测度收敛。若仍按习题 2 要求“收敛集”必须 Borel，则此处应加“$A$ 是 Borel”或将该词推广至各测度均可测的集合；例如 $\mu_n=\mu=0$ 时任意集合都属于 $\mathfrak D$。

反向若 $A$ 是开或闭收敛集，补集亦然。两个相应子空间都是波兰，且各自的限制测度紧收敛，Prokhorov 给出两个子空间的统一紧逼近，故 $A\in\mathfrak D$。

**d)** 从 **c)** 的逼近取递增紧集 $F_m\subset A$、$G_m\subset T\setminus A$，使
\[
\sup_n \mu_n(T\setminus(F_m\cup G_m))\le 2^{-m}.
\]
令 $G=\bigcup_mG_m$，$S=T\setminus G$ 是波兰子空间。$S\setminus A$ 包含于 $N_0=T\setminus\bigcup_m(F_m\cup G_m)$。$N_0$ 对每个 $\mu_n,\mu$ 均零，且由这些开余集一致控制。按 **c)**，在 $S$ 上的限制序列仍紧收敛。Prokhorov 给出 $S$ 的统一紧逼近，由习题 2 f) 的序列情形，将一个误差 $2^{-1}$ 的紧逼近扩大为紧收敛集 $K_1\subset S$。递归地，在开子空间 $S\setminus\bigcup_{p<j}K_p$ 上，限制序列仍收敛（因删去的有限个集合均为收敛集），且该子空间仍波兰。再选统一误差 $2^{-j}$ 的紧逼近并扩大成紧收敛集 $K_j$。这些集合在 $T$ 中也均为紧收敛集，且两两不交。令 $D=\bigcup_pK_p$，则 $\sup_n\mu_n(S\setminus D)=0$，而事实上 $\sup_n\mu_n(S\setminus\bigcup_{p\le j}K_p)\le2^{-j}$。

最后取 $N=A\triangle D$。其中 $D\setminus A\subset N_0$ 由 $T\setminus(F_m\cup G_m)$ 作一致小开外包。$A\setminus D\subset S\setminus D$ 可用开集 $T\setminus(G_m\cup\bigcup_{p\le j}K_p)$ 包含，其 $\mu_n$ 质量不超过 $2^{-j}+\mu_n(G\setminus G_m)\le2^{-j}+2^{-m}$。合并两种外包并取 $m,j$ 充分大，即得所需 $\gamma)$。其余两项由构造及 $N$ 的定义立即得到。

---
