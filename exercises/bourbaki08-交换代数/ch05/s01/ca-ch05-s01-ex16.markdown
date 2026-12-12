## 题面

**第 16 题**

设 B 为环，A 为 B 的子环，f 为 A 的理想，即 A-模 B/A 的零化子。设 U 为 $\mathbf{X} = \operatorname{Spec}(\mathbf{A})$ 中闭集 $\mathbf{V}(\mathfrak{f})$ 的余集，并设 $u = {}^{a}\rho$，其中 $\rho: A \to B$ 是典范单射。证明 u 在 ${}^{-1}(U)$ 上的限制是 ${}^{-1}(U)$ 到 U 上的同胚（对每个元素 $g \in f$，考虑环 $A_{g}$ 的谱，它与开集 $X_{g} \subset U$ 等同）。

## 解答

对每个 $g\in\mathfrak f$ 有 $gB\subset A$，故局部化后 $A_g\to B_g$ 是同构：它仍单射，而每个 $b/g^n$ 可以写成 $(gb)/g^{n+1}$。在谱上这给出 $D_B(g)\to D_A(g)$ 的同胚。各 $D_A(g)$ 覆盖 $U=\operatorname{Spec}A\setminus V(\mathfrak f)$，且 $u^{-1}(D_A(g))=D_B(g)$，这些同胚都是同一个映射的限制，因而粘成 $u^{-1}(U)\simeq U$。

---
