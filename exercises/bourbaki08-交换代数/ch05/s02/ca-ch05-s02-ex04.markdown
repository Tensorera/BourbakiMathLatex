## 题面

**第 4 题**

设 A 是 Noether 环，$\rho: A \to B$ 是使 B 成为有限生成 A-模的环同态，N 是有限生成 B-模。证明：诸素理想 $\mathfrak{p} \in \operatorname{Ass}(\rho_{*}(N))$ 恰是在 $\rho$ 之下诸素理想 $\mathfrak{q} \in \operatorname{Ass}(N)$ 的原像。

## 解答

若 $\mathfrak q=\operatorname{Ann}_B(n)$ 是 $N$ 的伴随素理想，则同一元素作为 $A$-模的零化子恰为 $\rho^{-1}(\mathfrak q)$，给出一向。

反之，设 $\mathfrak p=\operatorname{Ann}_A(n)$，令 $M=(0:_N\mathfrak p)$。这是有限 $B$-模，并受 $\mathfrak p B$ 零化。用 $S=A\setminus\mathfrak p$ 局部化时 $n/1\ne0$，所以 $S^{-1}M$ 有伴随素理想 $\mathfrak Q$。它包含 $\mathfrak p S^{-1}B$，故在 $A_{\mathfrak p}$ 上的收缩为 $\mathfrak p A_{\mathfrak p}$。由于 $B$ 为有限 $A$-代数，$B$ Noether；伴随素理想的局部化公式给出 $\mathfrak Q=S^{-1}\mathfrak q$，其中 $\mathfrak q\in\operatorname{Ass}_B(M)$，故也在 $\operatorname{Ass}_B(N)$ 中。该 $\mathfrak q$ 收缩为 $\mathfrak p$，所求成立。

---
