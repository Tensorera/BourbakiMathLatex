## 题面

**第 9 题**

设 A 为一个环，M 为有限表示的 A-模。对于每个 $\mathfrak{p} \in \operatorname{Spec}(A)$，置 $\kappa(\mathfrak{p}) = A_{\mathfrak{p}} / \mathfrak{p} \cdot A_{\mathfrak{p}}$。证明对于所有 $k \in \mathbf{N}$，集合 $\mathfrak{p} \in \operatorname{Spec}(A)$ 中满足 $\dim_{\kappa(\mathfrak{p})} (M \otimes_A \kappa(\mathfrak{p})) \geqslant k$ 的元素构成 $\operatorname{Spec}(A)$ 的闭子集。（可以取 M 的表示 $\mathrm{A}^m \xrightarrow{u} \mathrm{A}^n \longrightarrow \mathrm{M} \longrightarrow 0$，并考察矩阵 $u$ 的子式。）

## 解答

取有限表示 $A^m\xrightarrow{u}A^n\to M\to0$。张量到 $\kappa(\mathfrak p)$ 后，右正合性给
$$
\dim_{\kappa(\mathfrak p)}(M\otimes_A\kappa(\mathfrak p))
=n-\operatorname{rank}_{\kappa(\mathfrak p)}u(\mathfrak p).
$$
对 $1\le k\le n$，这至少为 $k$，当且仅当所有大小 $n-k+1$ 的子式都在 $\mathfrak p$ 中，故集合是这些子式生成理想的闭集。$k=0$ 时为全谱，$k>n$ 时为空集，也闭。

---
