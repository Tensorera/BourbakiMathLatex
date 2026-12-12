## 题面

**第 1 题**

设 A 为 Noether 局部环，并设 $0 \to M' \to M \to M'' \to 0$ 为 Macaulay A-模的一个正合列。证明我们有 $\dim(M') = \dim(M)$ ，且 $\dim(M'')$ 等于 $\dim(M)$ 或 $\dim(M) - 1$ 。

## 解答

在三项均非零时，$\operatorname{Ass}(M')\subset\operatorname{Ass}(M)$，而 Macaulay 局部模 $M$ 的每个相伴素点的维数 $\dim(A/\mathfrak p)$ 都等于 $\dim M$。因此 $\dim M'=\dim M=d$。深度引理给 $\operatorname{prof}M''\ge\min(\operatorname{prof}M,\operatorname{prof}M'-1)=d-1$。$M''$ 也是 Macaulay 模且为商，故 $d-1\le\dim M''\le d$。如果允许零模，须将关于各项维数的结论限制在对应项非零的情形，例如 $M'=0$ 时第一式不能照写。

---
