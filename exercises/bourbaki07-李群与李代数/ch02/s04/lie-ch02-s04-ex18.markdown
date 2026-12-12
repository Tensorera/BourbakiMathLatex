## 题面

**第 18 题**

在下列习题中，字母 G 表示一个群。

群 G 的上中心列 $(Z_{i}G)$ 递归定义如下：

**(i)** $Z_{i}G = \{e\}$ 当 $i \leqslant 0$ 时；

**(ii)** $Z_{i}G/Z_{i-1}G$ 是 $G/Z_{i-1}G$ 的中心。

于是 $\{e\} = Z_0G \subset Z_1G \subset \cdots$，且 $Z_1G$ 是 G 的中心；$Z_iG$ 是 G 的特征子群。

**(a)** 证明 $\mathbf{G}$ 是类 $\leqslant c$ 的幂零群，当且仅当 $\mathbf{G} = \mathbf{Z}_c\mathbf{G}$。

**(b)** 证明 $(\mathbf{C}^n\mathbf{G},\bar{\mathbf{Z}}_m\mathbf{G})\subset \mathbf{Z}_{m - n}\mathbf{G}.$

**(c)** 假设 G 是幂零且 P-无挠的（P 是素数集合，参见~习题 14）。证明 $Z_{1}G$ 是 P-饱和的。（只需对 $Z_{1}G$ 验证；若 n 是 P-整数，且 $g \in G$ 满足 $g^{n} \in Z_{1}G$，则 $xg^{n}x^{-1} = g^{n}$ 对所有 $x \in G$ 成立，由习题 14 (c) 得 $xgx^{-1} = g$，从而 g 属于 $Z_{1}G$。）

## 解答

**(a)** 按定义 $[G,Z_iG]\subset Z_{i-1}G$。若 $G=Z_cG$，由 $C^1G=G$ 递推得到 $C^jG\subset Z_{c-j+1}G$，故 $C^{c+1}G=1$。反向若 $C^{c+1}G=1$，则 $C^cG$ 中每个元素与 $G$ 交换，属于 $Z_1G$。再向下递推，若 $C^{j+1}G\subset Z_iG$，则 $[G,C^jG]\subset Z_iG$，所以 $C^jG\subset Z_{i+1}G$。最后得到 $G\subset Z_cG$。

**(b)** 对 $n\ge1$ 归纳，$n=1$ 是上中心列的定义。假设对所有 $m$ 已有 $(C^nG,Z_mG)\subset Z_{m-n}G$。模去正规子群 $Z_{m-n-1}G$，有
$$
((C^nG,Z_mG),G)=1,\qquad ((Z_mG,G),C^nG)=1,
$$
前者用上中心定义，后者用归纳假设在 $m-1$ 的情形。由三子群引理（Hall–Witt 恒等式的推论），$((G,C^nG),Z_mG)=1$ 在此商中成立，即 $(C^{n+1}G,Z_mG)\subset Z_{m-n-1}G$。这就是所求，指标非正时按题设为单位群。

**(c)** 设 $g^s\in Z_1G$，$s$ 为 $P$-整数。对任意 $x\in G$，$(xgx^{-1})^s=xg^s x^{-1}=g^s$。由第 14 题 (c)，$P$-无挠的幂零群中此指数的根唯一，故 $xgx^{-1}=g$。所以 $g\in Z_1G$，中心为 $P$-饱和。

---
