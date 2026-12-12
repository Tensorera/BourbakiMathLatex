## 题面

设 $G$ 为局部紧群，$\beta$ 为 $G$ 上的一个左 Haar 测度，$A$ 与 $B$ 为两个 $\beta$ -可积集，满足 $\beta(A) \leqslant \beta(B)$ 且 $\beta^{*}(A^{-1}) < +\infty$ 。证明存在

**(1)** 不相交集合 $N, K_{1}, K_{2}, \ldots$ 覆盖 $A$ ，其中 $N \beta$ -可忽略而诸 $K_{n}$ 是紧的；

**(2)** 覆盖 B 的不相交集合 $\mathbf{N}^{\prime}$ 、$\mathbf{K}_1^{\prime}$ 、$\mathbf{K}_2^{\prime}$ 、… ，其中诸 $\mathbf{K}_n^{\prime}$ 是紧的；

**(3)** 元素 $s_n \in G$ 使得 $\mathbf{K}_n^{\prime} = s_n\mathbf{K}_n$ 。

（利用 $\beta (x\mathbf{A}\cap \mathbf{B})$ 连续地依赖于 $x$ 这一事实以及

$$
\int \beta (x \mathrm{A} \cap \mathrm{B}) d \beta (x) = \beta (\mathrm{A} ^ {- 1}) \beta (\mathrm{B}),
$$

证明：若 $\beta (\mathbf{A})\neq 0$ ，则存在 $x\in \mathbf{G}$ 使得 $\beta (x\mathbf{A}\cap \mathbf{B})\neq 0$ 。）

## 解答

若 $A',B'$ 为相应余下的可积集且有正测度，则 Tonelli 及左不变性给
$$
\int_G\beta(xA'\cap B')\,d\beta(x)=\beta((A')^{-1})\beta(B')>0 .
$$
这里 $(A')^{-1}$ 可测且测度有限，因为反演保持测度类且 $A'\subset A$。因此存在 $s$ 及正测度紧集 $K\subset A'\cap s^{-1}B'$，方法是在一个正测度的交中取内紧近似。

从 $A_0=A,B_0=B$ 出发。如果 $A_n$ 还有正测度，令 $m_n$ 为所有这样的配对紧集的测度上确界，选 $K_{n+1}$ 及 $s_{n+1}$ 使 $\beta(K_{n+1})>m_n/2$。令 $K_{n+1}'=s_{n+1}K_{n+1}$，并从两侧分别移去所选紧集。由于移去的两集同测度，余集仍满足 $\beta(A_n)\le\beta(B_n)$。若穷尽后 $A_\infty$ 还有正测度，则 $B_\infty$ 也有正测度，可以从二者中选某个固定正测度的配对紧集。它在每一步都可用，迫使每次至少移去某个固定正质量，违背 $\beta(A)<\infty$。所以 $N=A\setminus\bigcup_nK_n$ 为零集，令 $N'=B\setminus\bigcup_nK'_n$ 即得三个条件。若某一步的 $A_n$ 已零，则可把随后所用紧集取为空。

---
