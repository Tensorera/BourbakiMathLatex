## 题面

**第 26 题**

设 B 为交换环，A 为 B 的完备 Noether 半局部子环。设 n 为 B 的理想，包含 A 的 Jacobson 根的某个幂，且 B 上的 n-进拓扑是 Hausdorff 的。证明 A 上的拓扑由 B 上的 n-进拓扑诱导（使用第 2 节，第 7 节，命题 8）。

## 解答

令 $\mathfrak r=\operatorname{Jac}(A)$，并取 $s$ 使 $\mathfrak r^s\subseteq\mathfrak n$，故 $\mathfrak r^{sk}\subseteq A\cap\mathfrak n^k$，说明诱导拓扑不比原拓扑细。反过来，令 $I_k=A\cap\mathfrak n^k$。它们为 $A$ 的下降理想族，交为零，由 $B$ 分离；且关于 $\mathfrak r$-进拓扑闭，由 Zariski 性。$A$ 在此拓扑严格线性紧（§2 第 22 题），所以由 §2 第 16 题 (d)，
$$
\bigcap_k(I_k+\mathfrak r^j)=\mathfrak r^j .
$$
在 Artin 模 $A/\mathfrak r^j$ 中，该下降列稳定，故某个 $I_k\subseteq\mathfrak r^j$。这给出另一粗细关系，因而拓扑相同。

---
