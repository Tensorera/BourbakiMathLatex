## 题面

设 $(\mathbf{G}_1, \ldots, \mathbf{G}_n)$ 与 $(\mathbf{A}_1, \ldots, \mathbf{A}_{n-1})$ 为两个群列；对每个 $i$ ，设 $\phi_i: \mathbf{A}_i \to \mathbf{G}_i$ 与 $\psi_i: \mathbf{A}_i \to \mathbf{G}_{i+1}$ 为两个单同态；通过这些同态，$\mathbf{A}_i$ 既可与 $\mathbf{G}_i$ 的一个子群等同，也可与 $\mathbf{G}_{i+1}$ 的一个子群等同。

(a) 设 $H_{1}=G_{1}, H_{2}=H_{1} *_{A_{1}} G_{2}, \ldots, H_{n}=H_{n-1} *_{A_{n-1}} G_{n}$ 。群 $H_{n}$ 称为群 $(G_{i})$ 沿子群 $(A_{i})$ 的融合和；记为 $G_{1} *_{A_{1}} G_{2} *_{A_{2}} \cdots *_{A_{n-1}} G_{n}$ 。若 T 为任意群，在 $H_{n}$ 到 T 中的同态与同态族 $(t_{1},\ldots ,t_{n})$ （其中 $t_i\colon \mathbf{G}_i\to \mathbf{T}$）之间定义一个双射，使得 $t_i\circ \phi_i = t_{i + 1}\circ \psi_i$ 对 $1\leqslant i\leqslant n - 1$ 成立。

(b) 将每个 $G_{i}$ 与 $H_{n}$ 中相应的子群等同。证明 $G_{i} \cap G_{i+1} = A_{i}$ ，并且 $G_{i} \cap G_{i+2} = A_{i} \cap A_{i+1}$ （后一交集取在 $G_{i+1}$ 中）。

## 解答

**(a)** 按构造，每一步的两个因子群都嵌入相应融合积。因此各后续粘合映射确为单射。对 $n$ 归纳。$n=1$ 时没有相容条件。对于 $n>1$，从 $H_n=H_{n-1}*_{A_{n-1}}G_n$ 到 $T$ 的同态，由一个 $H_{n-1}\to T$ 和一个 $t_n:G_n\to T$ 唯一确定，只须它们在最后粘合的 $A_{n-1}$ 上一致。用归纳假设展开第一个同态，得到 $t_1,\ldots,t_{n-1}$ 及前 $n-2$ 个相容等式。剩下的相容条件恰为 $t_{n-1}\phi_{n-1}=t_n\psi_{n-1}$。故所给对应是双射。

**(b)** 由融合积正常形，在 $H_{i+1}=H_i*_{A_i}G_{i+1}$ 中，$H_i\cap G_{i+1}=A_i$。由于 $G_i\subseteq H_i$ 且含 $A_i$，得 $G_i\cap G_{i+1}=A_i$。后续的单射不会改变这些交集。在下一步同理有 $H_{i+1}\cap G_{i+2}=A_{i+1}$。因此
$$
G_i\cap G_{i+2}=G_i\cap A_{i+1}
=(G_i\cap G_{i+1})\cap A_{i+1}
=A_i\cap A_{i+1},
$$
其中最后的交取在 $G_{i+1}$ 中。

---
