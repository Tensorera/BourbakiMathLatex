## 题面

设 G 为局部紧交换群，采用加法记号；μ 为 G 上的 Haar 测度，A、B 为两个可积子集。

**a)** a) 对每个 $s \in \mathbf{G}$，令

$$
\mathrm{A} ^ {\prime} = \sigma_ {s} (\mathrm{A}, \mathrm{B}) = \mathrm{A} \cup (\mathrm{B} + s), \quad \mathrm{B} ^ {\prime} = \tau_ {s} (\mathrm{A}, \mathrm{B}) = (\mathrm{A} - s) \cap \mathrm{B}.
$$

证明 $\mu (\mathrm{A}^{\prime}) + \mu (\mathrm{B}^{\prime}) = \mu (\mathrm{A}) + \mu (\mathrm{B})$ 且 $\mathrm{A}' + \mathrm{B}'\subset \mathrm{A} + \mathrm{B}$

**b)** 假设 0 属于 $\mathbf{A} \cap \mathbf{B}$。称 $(\mathbf{A}', \mathbf{B}')$（$\mathbf{G}$ 的可积子集）由 (A, B) 导出，如果存在元素的序列 $(s_k)_{1 \leqslant k \leqslant n}$，其元素属于 $\mathbf{G}$，和两个子集序列 $(\mathbf{A}_k)_{0 \leqslant k \leqslant n}$、$(\mathbf{B}_k)_{0 \leqslant k \leqslant n}$，它们属于 $\mathbf{G}$，使得 $\mathbf{A}_0 = \mathbf{A}$、$\mathbf{B}_0 = \mathbf{B}$、$\mathbf{A}_k = \sigma_{s_k}(\mathbf{A}_{k-1}, \mathbf{B}_{k-1})$、$\mathbf{B}_k = \tau_{s_k}(\mathbf{A}_{k-1}, \mathbf{B}_{k-1})$ 对 $1 \leqslant k \leqslant n$ 成立，$s_k \in \mathbf{A}_{k-1}$ 对 $1 \leqslant k \leqslant n$ 成立，且 $\mathbf{A}' = \mathbf{A}_n$、$\mathbf{B}' = \mathbf{B}_n$。证明存在一列有序对 $(\mathrm{E}_n, \mathrm{F}_n)$，使得 $\mathbf{E}_0 = \mathbf{A}$、$\mathbf{F}_0 = \mathbf{B}$、$(\mathrm{E}_{n+1}, \mathrm{F}_{n+1})$ 由 $(\mathrm{E}_n, \mathrm{F}_n)$ 导出，并且 $\mu((\mathrm{E}_n - s) \cap \mathrm{F}_n) \geqslant \mu(\mathrm{F}_{n+1}) - 2^{-n}$ 对每个 $n$ 和每个 $s \in \mathrm{E}_n$ 成立。置 $\mathbf{E}_{\infty} = \bigcup_{n} \mathbf{E}_n$、$\mathbf{F}_{\infty} = \bigcap_{n} \mathbf{F}_n$。证明对每个 $s \in \mathrm{E}_{\infty}$，

$$
\mu \big ((\mathrm{E} _ {\infty} - s) \cap \mathrm{F} _ {\infty} \big) = \mu (\mathrm{F} _ {\infty}).
$$

**c)** 假设 $\mu (\mathrm{F}_{\infty}) > 0$。证明函数

$$
f (s) = \mu \big ((\mathrm{E} _ {\infty} - s) \cap \mathrm{F} _ {\infty} \big)
$$

它只能取 0 和 $\mu(\mathrm{F}_{\infty})$ 这两个值；并且集合 C 由满足 $s \in G$ 且 $f(s) = \mu(\mathrm{F}_{\infty})$ 的点组成，既开又闭，满足 $\mu(C) = \mu(\mathrm{E}_{\infty})$，且是 $\mathrm{E}_{\infty}$ 的闭包（利用 Exer. 20 a) 和 b)）。另一方面，令 D 为满足 $s \in \mathrm{F}_{\infty}$ 且 $\mathrm{F}_{\infty}$ 与 $s$ 的每个邻域的交的测度为 $>0$ 的点所成的集合。证明 $\mu(D) = \mu(\mathrm{F}_{\infty})$，并且

$$
\mathbf {E} _ {\infty} + \mathbf {D} \subset \mathbf {C};
$$

由此推出 D 包含于 Exer. 22 所定义的子群 H(C)，且 H(C) 是 G 的紧开子群。最后证明 C + H(C) = C，$\mu(C) \geqslant \mu(A) + \mu(B) - \mu(H(C))$，以及 C ⊂ A + B（对每个 c ∈ C，考虑 E∞ ∩ (c - F∞) 的测度）。

**d)** 由 c) 推出，对于 G 的两个可积子集 A、B：或者 $\mu_{*}(A+B)\geqslant\mu(A)+\mu(B)$；或者存在 G 的一个紧开子群 H，使得 $A+B$ 包含 H 的一个陪集，此时 $\mu_{*}(A+B)\geqslant\mu(A)+\mu(B)-\mu(H)$。考虑 G 连通的情形。

## 解答

---
