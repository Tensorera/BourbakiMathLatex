## 题面

设 $(\mathbf{A}_n)$ 是 $X$ 的子集序列，使得对每个指标 $n$，存在可测集 $\mathbf{B}_n \supset \mathbf{A}_n$，且诸 $\mathbf{B}_n$ 两两不相交。证明

$$
\mu^ {*} \left(\bigcup_ {n} \mathrm{A} _ {n}\right) = \sum_ {n} \mu^ {*} (\mathrm{A} _ {n}) \quad \text { and } \quad \mu_ {*} \left(\bigcup_ {n} \mathrm{A} _ {n}\right) = \sum_ {n} \mu_ {*} (\mathrm{A} _ {n}).
$$

## 解答

对任何有限的前段并，因各 $A_n$ 位于不交可测 $B_n$ 中，反复应用习题 13 的等式得到外测度等于相应有限和。取递增极限，由外测度的从下连续性（§1 第 3 目定理 3），第一式成立。

对内测度，在有限多个 $A_n$ 内各取紧子集，其不交并为包含于总并的紧集，测度相加。用 §4 习题 7 a) 取各上确界及扩大有限指标集，得内测度至少为右边。反过来，若紧集 $K\subset\bigcup_n A_n$，则 $K\cap B_n$ 两两不交可积、覆盖 $K$，而且 $K\cap B_n=K\cap A_n$。故 $\mu(K)=\sum_n \mu(K\cap B_n)\le\sum_n\mu_*(A_n)$。再对 $K$ 取上确界，得反向不等式及内测度公式。若原测度复值，内、外测度应按全变差理解。

---
