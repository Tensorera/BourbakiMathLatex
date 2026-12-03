## 题面

**第 17 题**

沿用习题 15 和 16 的假设及记号。取 $\varphi \in \mathfrak{I}$，将典范室 $C$（属于 $A_0$，见 $\S 1$，习题 16）映到典范室 $C_e$（属于 $I$），并如习题 15 $d$）中那样，以 $N$ 表示公寓 $\varphi(A_0) \in \mathfrak{U}$ 在群 $G$ 中的稳定子群。对任意子集 $D$（属于 $A_0$），以 $B_D$ 表示 $G$ 中固定 $\varphi(D)$ 的所有点的子群：有 $B = B_C$ 且 $B \cap N = B_{A_0}$。

**a)** 设 $\alpha$ 是包含 C 的 $A_0$ 的一个半部。证明 $B_{\alpha}$ 在 I 中与 $\varphi(\alpha)$ 不同且其墙为 $\varphi(\alpha)$ 的墙 L 的半公寓集合上传递地作用（令 X 为这样的半公寓，F 为包含于 L 中的面板，$C'$ 为包含 F 的 $\varphi(\alpha)$ 的一个室；使用习题 16 c) 和习题 13 a) 证明存在 $g \in G$，使得 $g(X \cup \varphi(\alpha)) = \varphi(A_0)$ 且 $g(C') = C'$；证明 $g(F) = F$，并由 §1 习题 22 c) 推出 $g \in B_{\alpha}$。推出 $B_L$ 在墙为 L 的半公寓上二重传递地作用，且 $(B_L, B_{\alpha}, B_L \cap N)$ 是 Weyl 群阶为 2 的 Tits 系统（参见习题 7）。

**b)** 设 $D_{1}$ 和 $D_{2}$ 是 $A_{0}$ 的两个凸子集，满足 $C \subset D_{1} \subset D_{2}$，并且存在唯一的半部 $\alpha$（属于 $A_{0}$），使得 $D_{1} \subset \alpha$ 而 $D_{2} \not\subset \alpha$：于是 $D_{1} = D_{2} \cap \alpha$（§1，习题 21 c)）。证明 $B_{D_{1}} = B_{\alpha}B_{D_{2}}$，且 $B_{\alpha} \cap B_{D_{2}} = B \cap N$（考虑一个最短廊，其一个端点等于 C，另一个端点包含点 $a \in D_{2} - D_{1}$，证明存在两个相邻室 $C_{1}'$ 和 $C_{2}'$（属于 $A_{0}$），满足 $C_{1}' \subset D_{1}$、$C_{2}' \subset D_{2}$、$C_{2}' \not\subset D_{1}$，且 $C_{1}' \cap C_{2}'$ 包含于墙 $L'$（属于 $\alpha$）中。置 $C_{i} = \varphi(C_{i}')$、$F = \varphi(C_{1}' \cap C_{2}')$ 和 $L = \varphi(L')$。证明 $D_{1} \cup C_{2}'$ 的凸包等于 $D_{2}$。令 $b \in B_{D_{1}}$：则 $b(C_{1}) = C_{1}$，因而 $b(F) = F$ 且 $b(C_{2}) \neq C_{1}$。推出 $b(C_{2}) \cup L$ 的凸包是异于 $\varphi(\alpha)$ 且墙为 L 的半公寓 X，并且存在 $b' \in B_{\alpha}$，使得

$$
b ^ {\prime} (\varphi (A _ {0})) = X \cup \varphi (\alpha).
$$

证明 $b'b(a) = a$ 对所有 $a \in \varphi(\mathrm{D}_1 \cup \mathrm{C}_2')$ 成立，且 $b'b \in \mathrm{B}_{\mathrm{D}_2}$ 。

**c)** 令 $(\alpha_{i})_{1\leqslant i\leqslant q}$ 为包含 C 的 $A_0$ 的半部，并对其编号，使得映射

$$
j \mapsto \bigcap_ {1 \leqslant i \leqslant j} \alpha_ {i}
$$

$\mathbf{B} = \mathbf{B}_{\alpha_1} \ldots \mathbf{B}_{\alpha_q}$。证明若 $b_i, b_i' \in \mathbf{B}_{\alpha_i}$ 且 $b_1 \ldots b_q = b_1' \ldots b_q'$，则 $b_i' \in b_i(\mathbf{B} \cap \mathbf{N})$ 对 $1 \leqslant i \leqslant q$ 成立。

## 解答

---
