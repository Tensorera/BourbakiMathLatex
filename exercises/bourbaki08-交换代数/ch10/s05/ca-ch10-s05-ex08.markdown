## 题面

**第 8 题**

在以下习题中，用 B* 表示 A-模 Hom $_{A}$(B, A)，并赋予其自然的 B-模结构。

设 A 为环，P 为次数 $n$ 的 A[X] 首一多项式，B 为 A-代数 A[X]/(P)。用 $x$ 表示 X 在 B 中的类。设 $\ell: \mathrm{B} \to \mathrm{A}$ 为满足 $\ell(x^{n-1}) = 1$、且 $\ell(x^i) = 0$（$0 \leqslant i \leqslant n-2$）的 A-线性形式；用 $\tilde{\ell}: \mathrm{B}[\mathrm{X}] \to \mathrm{A}[\mathrm{X}]$ 表示 A-映射[X]-线性映射（由 $\ell$ 经纯量扩张导出）。

**a)** 设 $\sigma : B[X] \to A[X]$ 为 $A[X]$-线性映射，满足 $\sigma(x^i) = X^i$（$i = 0, \ldots, n - 1$）。证明公式 $P\tilde{\ell}(Q) = \sigma((X - x)Q)$ 对每个元素 $Q$（属于 $B[X]$）成立（对 $Q = 1, \ldots, x^{n-1}$ 验证之）。

**b)** 设 $\mathrm{P}^{*}(\mathrm{X}) = b_{n-1}\mathrm{X}^{n-1} + \ldots + b_{0}$ 为 B[X] 中使 $\mathrm{P}(\mathrm{X}) = (\mathrm{X} - x)\mathrm{P}^{*}(\mathrm{X})$ 在 B[X] 中成立的多项式。证明 $(b_{0}\ell, \ldots, b_{n-1}\ell)$ 是 $B^{*}$ 的与 B 的基 $(1, \ldots, x^{n-1})$ 对偶的基（对多项式 $x^{i}\mathrm{P}^{*}$ 应用 a)）。由此推出 B-模 $B^{*}$ 是秩 1 自由的，且 $\ell$ 构成它的一个基。

**c)** 证明等式 $\mathrm{Tr}_{\mathrm{B / A}} = \mathrm{P}'(x)\ell$（在 $\mathrm{B}^*$ 中；参见习题 7 a)）。

## 解答

**a)** 对 $0\le i<n-1$，$\sigma((X-x)x^i)=X^{i+1}-X^{i+1}=0$。对 $i=n-1$，利用 $P(x)=0$ 把 $x^n$ 写入标准基，得到 $\sigma((X-x)x^{n-1})=P(X)$。由 $A[X]$-线性得所求。

**b)** 对 $Q=x^iP^*$ 用 a)，右边为 $\sigma(x^iP)=X^iP$。首一多项式 $P$ 非零因子，因此 $\widetilde\ell(x^iP^*)=X^i$。逐系数得 $\ell(b_j x^i)=\delta_{ij}$，所以题列为对偶基。$B\to B^*,b\mapsto b\ell$ 遂满射，且两者是同秩自由 $A$-模，故同构。

**c)** 习题 7 给 $\operatorname{Tr}=\sum_i x^i b_i\ell=P^*(x)\ell$。对 $(X-x)P^*(X)=P(X)$ 求导并在 $X=x$ 代值，得 $P^*(x)=P'(x)$。

---
