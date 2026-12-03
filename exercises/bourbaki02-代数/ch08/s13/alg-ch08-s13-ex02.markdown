## 题面

设 $A_{1}$ 与 $A_{2}$ 是 K-代数，A 是代数 $A_{1} \otimes_{K} A_{2}$，$M_{i}$ 是一个 $A_{i}$ -模（对 i = 1, 2），M 是 A-模 $M_{1} \otimes_{K} M_{2}$。

a) 假设 $A_{1}$ -模 $M_{1}$ 绝对无根。证明包含关系 $\mathfrak{R}_{\mathrm{A}}(\mathrm{M}) \subset \mathrm{M}_{1} \otimes_{\mathrm{K}} \mathfrak{R}_{\mathrm{A}_{2}}(\mathrm{M}_{2})$。

b) 若模 $M_{1}$ 与 $M_{2}$ 都绝对无根，则 A-模 M 亦然。

## 解答

**(a)** 先设 $M_2=S$ 是单模，记 $D=\operatorname{End}_{A_2}(S)$，$Z=Z(D)$。$Z$ 作用在 $S$ 上，扩张其 $K$ 向量空间结构。$A_1\otimes_K A_2$ 的每个子模 $U$ 在 $1\otimes Z$ 下也稳定：对某个 $u=\sum_i m_i\otimes s_i\in U$ 及 $z\in Z$，由 $A_2$ 在 $S$ 上作用的 Jacobson 稠密性，可选 $a_2\in A_2$ 同时满足 $a_2s_i=zs_i$，因为 $z$ 与 $D$ 的作用交换。所以 $(1\otimes z)u=(1\otimes a_2)u\in U$。因此扩大到 $Z$ 后子模格不变，可以把模写成
$$
(M_1)_{(Z)}\otimes_Z S
$$
并视为 $(A_1)_{(Z)}\otimes_Z(A_2)_{(Z)}$ 的模，$A_2$ 的扩标量通过给定 $Z$ 作用。作为扩标量代数的模，$S$ 仍为单模且其交换子仍是 $D$，因 $Z$ 在 $D$ 的中心。

按假设 $(M_1)_{(Z)}$ 无根。给定上式中的非零元素，将它按第二因子的一族线性无关向量展开，再取 $(M_1)_{(Z)}$ 的一个单商 $T$ 检测其中一个非零系数。该元素在 $T\otimes_Z S$ 中的像非零。单模张量的根公式给出此目标模无根：若 $D_T$ 为 $T$ 的交换子，则 $D_T\otimes_Z D$ 的根由两个中心的张量积的根生成，而该中心张量积为 $Z(D_T)\otimes_Z Z=Z(D_T)$，是域。因此给定非零元素能被单商检测，原模无根。这证明了 $M_2$ 单时的结论。

对一般 $M_2$，每个极大子模 $N$ 给出无根商 $M_1\otimes_K(M_2/N)$，故 $\mathfrak R_A(M)$ 落在每个 $M_1\otimes N$ 内。取交并用域上张量积与子空间交相容（也可按第一因子的基逐系数检查）得
$$
\mathfrak R_A(M)\subset M_1\otimes_K\bigcap_NN
=M_1\otimes_K\mathfrak R_{A_2}(M_2).
$$

**(b)** 对任意 $L/K$，两扩标量模在 $L$ 上仍绝对无根，因为后续扩域可视为 $K$ 的扩域。应用 (a)，右侧为零，故 $(M_1\otimes_K M_2)_{(L)}$ 无根。于是张量积绝对无根。

---
