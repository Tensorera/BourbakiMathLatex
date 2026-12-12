## 题面

**第 1 题**

设 K 为域；对于 K 的每个子环 A，令 L(A) 表示 A 的局部环 $A_{p}$ 所成的集合，其中 p 遍历 A 的素理想（把这些局部环视为 K 的子环）。

**(a)** K 的局部子环 M 要支配 $A_{p} \in L(A)$ 中的一个环，当且仅当 $A \subset M$；被 M 支配的局部环 $A_{p}$ 是唯一的，并对应于素理想 $p = m(M) \cap A$。

**(b)** 设 M、N 是 K 的两个局部子环，P 是由 $M \cup N$ 生成的 K 的子环。证明下列条件等价：

$(\alpha)$ 存在素理想 $\mathfrak{p}$，属于 $\mathbf{P}$，使得 $\mathfrak{m}(\mathbf{M}) = \mathfrak{p} \cap \mathbf{M}$，$\mathfrak{m}(\mathbf{N}) = \mathfrak{p} \cap \mathbf{N}$。

(β) 理想 $\mathfrak{a}$ 是 $\mathbf{P}$ 中由 $\mathfrak{m}(\mathbf{M}) \cup \mathfrak{m}(\mathbf{N})$ 生成的，且不同于 $\mathbf{P}$。

(γ) 存在 K 的一个同时支配 M 和 N 的局部子环 Q。

若这些条件满足，则称 M 和 N 相关联。

**(c)** 设 A、B 是 K 的两个子环，C 是由 A ∪ B 生成的 K 的子环。证明下列条件等价：

$(\alpha)$ 对每个包含 A、B 的局部环 $\mathbf{Q} \subset \mathbf{K}$，都有 $\mathbf{A}_{\mathfrak{p}} = \mathbf{B}_{\mathfrak{q}}$，其中 $\mathfrak{p} = \mathfrak{m}(\mathbf{Q}) \cap \mathbf{A}$，$\mathfrak{q} = \mathfrak{m}(\mathbf{Q}) \cap \mathbf{B}$。

(β) 对 C 的每个素理想 r，都有 $A_{p} = B_{q}$，其中 $p = r \cap A$，$q = r \cap B$。

(γ) 若 M ∈ L(A) 且 N ∈ L(B) 相关联，则二者相同。

(δ) L(A) ∩ L(B) = L(C)。

（使用 (a) 和 (b)。）

## 解答

**(a)** 若 $M$ 支配 $A_\mathfrak p$，显然含 $A$，且 $\mathfrak p=\mathfrak m(M)\cap A$。反之若 $A\subseteq M$，令 $\mathfrak p$ 为该收缩。$A\setminus\mathfrak p$ 在 $M$ 中全为单位，所以 $A_\mathfrak p\subseteq M$；再按分式的分子判断极大理想收缩，得到支配性及唯一性。

**(b)** $(\alpha)$ 蕴含 $(\beta)$，因为 $\mathfrak a\subseteq\mathfrak p$。若 $\mathfrak a$ 真，取包含它的极大理想 $\mathfrak p$；它收缩到 $M,N$ 的真理想分别包含各自的极大理想，故相等。于是 $P_\mathfrak p$ 同时支配两者，给出 $(\gamma)$。反过来，任意共同支配者 $Q$ 含 $P$，其极大理想收缩到 $P$ 即给 $(\alpha)$。

**(c)** 若 $(\alpha)$，应用于 $Q=C_\mathfrak r$ 得 $(\beta)$。若 $(\beta)$，对任意 $Q$ 将其极大理想收缩到 $C$，便得 $(\alpha)$。由 (a)，共同支配者若存在，支配的两个局部环就是 $(\alpha)$ 中取相应收缩得到的环，故 $(\alpha)$ 与 $(\gamma)$ 等价。若 $(\beta)$，则对每个 $\mathfrak r$，$C_\mathfrak r$ 同时含 $A_\mathfrak p=B_\mathfrak q$；因后者含 $C$，且其极大理想收缩到 $C$ 恰为 $\mathfrak r$（由 $C_\mathfrak r$ 对它的支配），反向亦含 $C_\mathfrak r$，从而 $C_\mathfrak r=A_\mathfrak p=B_\mathfrak q$。另一方面，若 $M$ 同时在 $L(A)$ 与 $L(B)$ 中，它含 $C$；取 $\mathfrak r=\mathfrak m(M)\cap C$，则 $C_\mathfrak r\subseteq M$，且因 $M=A_\mathfrak p$，$\mathfrak p=\mathfrak r\cap A$，有 $M\subseteq C_\mathfrak r$。这给 $(\delta)$。若 $(\delta)$，则 $C_\mathfrak r$ 同时为某个 $A_\mathfrak p$ 和 $B_\mathfrak q$；由 (a)，$\mathfrak p,\mathfrak q$ 必是 $\mathfrak r$ 的收缩，得 $(\beta)$。

---
