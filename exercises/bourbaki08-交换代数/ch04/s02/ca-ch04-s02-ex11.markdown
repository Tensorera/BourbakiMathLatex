## 题面

**第 11 题**

设 A 是环，M 是 A-模，N 是 M 的子模。使 M/N 上以 a 为比的位似映射为殆幂零的那些 $a \in A$ 组成的集称为 N 在 M 中的根，记作 $\mathfrak{r}_{\mathrm{M}}(\mathrm{N})$ 。证明 $\mathfrak{r}_{\mathrm{M}}(\mathrm{N})$ 是 A 的理想，且对所有 $p \in \operatorname{Ass}_{f}(\mathrm{M}/\mathrm{N})$ 有 $\mathfrak{r}_{\mathrm{M}}(\mathrm{N}) \subset p$ 。若 $N_{1}, N_{2}$ 是 M 的两个子模，则 $\mathfrak{r}_{\mathrm{M}}(\mathrm{N}_{1} \cap \mathrm{N}_{2}) = \mathfrak{r}_{\mathrm{M}}(\mathrm{N}_{1}) \cap \mathfrak{r}_{\mathrm{M}}(\mathrm{N}_{2})$ ；若 a 是 A 的理想，则 $\mathfrak{r}_{\mathrm{M}}(\mathfrak{a}\mathrm{N}) \supset \mathfrak{r}(\mathfrak{a}) \cap \mathfrak{r}_{\mathrm{M}}(\mathrm{N})$ ，且 $\mathfrak{r}_{\mathrm{A}}(\mathfrak{a}) = \mathfrak{r}(\mathfrak{a})$ 。

## 解答

由逐元素定义，
$$
\mathfrak r_M(N)=\bigcap_{x\in M}\sqrt{\operatorname{Ann}(x+N)}
=\bigcap_{\mathfrak p\in\operatorname{Ass}_f(M/N)}\mathfrak p .
$$
第二等号来自第 1 节第 17 题 (b)。这既给理想性又给所求包含。关于两个子模，某个 $a$ 若对每个 $x$ 分别有一个幂使 $x$ 落入 $N_1,N_2$，则取两指数的最大值便同时落入交；反向显然。若 $a\in\sqrt{\mathfrak a}\cap\mathfrak r_M(N)$，则对任一 $x$ 先有 $a^j x\in N$，再取 $a^k\in\mathfrak a$，得 $a^{j+k}x\in\mathfrak aN$。最后对 $A/\mathfrak a$ 取 $x=1$ 就见其模根正是 $\sqrt{\mathfrak a}$。

---
