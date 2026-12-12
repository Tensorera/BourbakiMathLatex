## 题面

**a)** 设 E 是一个 (DF) 空间 (IV, 第 57 页, exerc. 2)，并设 U 是一个凸集，使得对 E 的每个有界、凸且均衡的子集 A，U ∩ A 都是 0 的一个邻域（对于 E 的拓扑在 A 上诱导的拓扑）。证明：U 是 A 中 0 的一个邻域。（设 (A $_{n}$ ) 是 E 的典范有界结构的一个可数基 (III, 第 3 页, 定义 5)。证明：可以用归纳法定义一个序列 ( $\lambda_{n}$ ) （由数 > 0 组成）以及一个序列 (V $_{n}$ ) （由闭的、凸且均衡的

0 的邻域组成），使得 $\lambda_{n}\mathrm{A}_{n} \subset \frac{1}{3}\mathrm{U}$ ，$\lambda_{n}\mathrm{A}_{n} \subset \bigcap_{j=1}^{\infty} \mathrm{V}_{j}$ ，$\mathrm{V}_{n} \cap \mathrm{A}_{n} \subset \mathrm{U}$ 对每个 $n$ 。

首先证明：若 $\lambda_{j}$ 与 $\mathrm{V}_j$ 已对 $j\leqslant n$ 构造出来，则可找到 $\lambda_{n + 1}$ 使得 $\lambda_{n + 1}\mathrm{A}_{n + 1}\subset \frac{1}{3}\mathrm{U}$ 且 $\lambda_{n + 1}\mathrm{A}_{n + 1}\subset \mathrm{V}_j$ 对 $j\leqslant n$ 。其次证明：可找到 $\mathrm{V}_{n + 1}$ 使得 $\lambda_j\mathrm{A}_j\subset \mathrm{V}_{n + 1}$ 对 $j\leqslant n + 1$ 且 $\mathrm{V}_{n + 1}\cap \mathrm{A}_{n + 1}\subset \mathrm{U}$ ；为此，设 A 表示诸 $\lambda_{j}\mathrm{A}_{j}$ （$j\leqslant n + 1$ ）的凸包，证明可取 $\mathrm{V}_{n + 1} = \overline{\mathrm{A} + \mathrm{V}}$ ，其中 V 是一个适当的凸均衡 0 邻域；我们指出，为此只需证明：若 $\mathbf{B} = \mathbf{A}_{n + 1}\cap \mathbb{C}$ U，则 0 不在集 $\mathbf{B} + 2\mathbf{A}$ 的闭包中。

**b)** 由 a) 推出：若 u 是从 E 到某个局部凸空间 F 中的线性映射，且 u 在 E 的每个有界子集上的限制都是连续的，则 u 是连续的（参见 IV, 第 50 页, exerc. 15）。

## 解答

**(a)** 结论应为 $U$ 在 $E$ 中是零邻域，题面末尾的 $A$ 在该处没有固定意义。取递增的绝对凸有界基 $A_n$。按提示归纳：已选前 $n$ 项时，由 $U\cap A_{n+1}$ 的相对邻域性和已有 $V_j$ 的吸收性质，可取 $0<\lambda_{n+1}\le1$，使 $\lambda_{n+1}A_{n+1}\subset\frac13U$ 及各旧的 $V_j$。令 $A$ 为当前有限个 $\lambda_jA_j$ 的凸包，则它绝对凸有界且在 $\frac13U$ 内。写 $B=A_{n+1}\setminus U$。

若有 $b_i+2a_i\to0$，其中 $b_i\in B,a_i\in A$，这是一有界集内的收敛；取包含其值的绝对凸有界集 $D$，由题设在 $3D$ 上的相对邻域性，最终 $b_i+2a_i\in\frac13U$。又 $-a_i\in A\subset\frac13U$，所以由凸性 $b_i\in U$，矛盾。因此 $0\notin\overline{B+2A}$。取绝对凸零邻域 $V$，使 $2V$ 与 $B+2A$ 不交，并令 $V_{n+1}=\overline{A+V}$。它包含所有已选 $\lambda_jA_j$。若 $b\in B\cap\overline{A+V}$，则由 $V$ 是邻域，$b\in A+2V$，所以 $b-a\in2V\cap(B+2A)$ 对某个 $a\in A$ 成立，矛盾。故 $V_{n+1}\cap A_{n+1}\subset U$。

完成归纳，$W=\bigcap_n V_n$ 是可数个闭绝对凸零邻域的交，并包含每个 $\lambda_nA_n$，故吸收所有有界集。由半桶型性，$W$ 是零邻域。$A_n$ 覆盖 $E$，而 $W\cap A_n\subset U$，故 $W\subset U$。

**(b)** 对 $F$ 的任一凸零邻域 $V$，$u^{-1}(V)$ 凸，且在每个绝对凸有界集上的交为相对零邻域。由 (a) 它是零邻域，故 $u$ 连续。

---
