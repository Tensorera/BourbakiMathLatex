## 题面

¶ 设 A 是一个阿廷环，$\overline{\mathrm{A}}$ 是环 $\mathrm{A} / \Re (\mathrm{A})$。我们取 A 的一个分解，把它分解为不可分解理想 $\mathrm{Ae}_i$（$i\in \mathrm{I}$）的直和，其中诸 $e_i$ 是正交幂等元（VIII, 第 179 页，习题 6, d)）。用 $\mathrm{I} = \cup_{\alpha \in \mathrm{R}}\mathrm{I}_{\alpha}$ 表示 I 的这样一个分拆：I 的两个元素 $i,j$ 属于同一个集合 $\mathrm{I}_{\alpha}$，当且仅当模 $\mathrm{Ae}_i$ 与 $\mathrm{Ae}_j$ 同构。$\overline{\mathrm{A}}$-模 $\bigoplus_{i\in \mathrm{I}_{\alpha}}\overline{\mathrm{A}}\overline{e}_i$ 是 $\overline{\mathrm{A}}$ 的同型分量（VIII, 第 179 页，习题 6, d) 与 7, a)）

a) 证明：若环 A 是自内射的（VIII, 第 53 页，习题 8），则存在 R 的一个置换 $\sigma$，使得每个右理想 $e_i\mathrm{A}$（对 $i\in \mathrm{I}_{\alpha}$）都包含唯一一个同构于 $\overline{e}_j\overline{\mathrm{A}}$ 的极小右理想（对 $j\in \mathrm{I}_{\sigma (\alpha)}$）（注意幂等元 $e$ 的右零化理想是 $(1 - e)\mathrm{A}$）。由此推出 A 的左底座 $\mathfrak{s}$ 包含于其右底座 $\mathfrak{t}$（证明每个右理想 $e_i\mathfrak{s}$ 都是极小的，为此证明它是一个极大左理想的零化理想，参见 VIII, 第 178 页，习题 2）。最后断定 $\mathfrak{s} = \mathfrak{t}$，并且每个左理想 $\mathrm{Ae}_i$（对 $i\in \mathrm{I}_{\sigma (\alpha)}$）都包含唯一一个同构于 $\overline{\mathrm{A}}\overline{e}_j$ 的极小左理想（对每个 $j\in \mathrm{I}_{\alpha}$）。

b) 反之，若每个左理想 $Ae_{i}$ 都包含唯一的极小左理想，且每个右理想 $e_{i}A$ 都包含唯一的极小右理想，则环 A 是自内射的。（利用 VIII, 第 179 页的习题 7 证明 s 的每个足都是一个极小双边理想。由此推出 t 包含 s，进而 s = t。最后证明 VIII, 第 53 页习题 8 的条件 $\beta$ ) 得到满足。）

c) 设 A 是一个交换域上的有限次数代数，并且是一个自内射环。设 $\alpha \in R$，$i \in I_{\alpha}$，$j \in I_{\sigma(\alpha)}$。证明与 A-模 $Ae_{j}$ 相伴的 A 的线性表示同构于 $A^{\circ}$ 的线性表示（与右 A-模 $e_{i}A$ 相伴的线性表示）的转置。（设 $U_{i}$ 是 $A^{*}$ 的作为 $(1 - e_{i})A$ 的正交的那个左子模。由 VIII, 第 179 页的习题 7, d) 推出 $U_{i}$ 同构于 $Ae_{j}$ 的一个商模，从而有 long $e_{i}A \leqslant long e_{j}A$。断定这两个长度相等，于是 $U_{i}$ 同构于 $Ae_{j}$。利用 b) 与习题 2, a) 证明该命题的一个逆命题。）

## 解答

记 $P_i=Ae_i,\ Q_i=e_iA,\ \bar A=A/J$。

a) 自内射的双零化子对偶使极大左理想和极小右理想互换。$P_i$ 的简单顶 $P_i/JP_i$ 由左理想 $J+A(1-e_i)$ 给出，它的 $A$-对偶是 $Q_i$ 的唯一简单子模。显式地，$e_i\mathfrak s=\operatorname{ann}_r(J+A(1-e_i))$ 是极小右理想，因此在 $\mathfrak t$ 中。对各 $i$ 求和得 $\mathfrak s\subseteq\mathfrak t$，交换左右得相等。$A$-对偶给简单左、右类型之间的双射，结合 $\bar A$ 左右类型按同一块编号，得置换 $\sigma$。所以 $Q_i$ 的底座为右类型 $\sigma(\alpha)$；右顶取 $A$-对偶，给 $P_j$（$j\in I_{\sigma(\alpha)}$）的底座为左类型 $\alpha$。

b) 题面的条件不足。取二阶上三角矩阵代数。$P_1=Ke_{11}$、$P_2=Ke_{12}+Ke_{22}$ 的唯一极小左理想分别是 $Ke_{11},Ke_{12}$；$Q_1=Ke_{11}+Ke_{12}$、$Q_2=Ke_{22}$ 的唯一极小右理想分别是 $Ke_{12},Ke_{22}$。但左底座为 $Ke_{11}+Ke_{12}$，右底座为 $Ke_{12}+Ke_{22}$，由 a) 可知它并非自内射。

c) 记 $D_K$ 为线性对偶。$U_i=D_K(Q_i)$，因为 $A=Q_i\oplus(1-e_i)A$ 为右模直和。$U_i$ 的顶是 $Q_i$ 底座的对偶，左类型 $\sigma(\alpha)$，所以 $P_j$ 满射到它：选顶的非零 $e_j$ 分量并提升，Nakayama 引理保证生成。于是 $\ell(Q_i)=\ell(U_i)\le\ell(P_j)$。相反，$D_K(P_j)$ 的顶是 $P_j$ 底座的对偶，右类型 $\alpha$，故 $Q_i$ 满射到它，给反向长度不等式。两满射都是同构，得转置表示结论。

一个有效的逆命题是：若对覆盖全部类型的置换有 $P_j\simeq D_K(Q_i)$，则 $A$ 自内射。右投射模的线性对偶左内射，故所有 $P_j$ 内射；在线性对偶下交换左右同样成立。每个简单模嵌入相应的正则模，因为它是某个对侧简单顶的对偶，而所有不可分解对偶均由同构列出。于是两侧正则都是内射余生成元：对非零元素，先在其循环子模取一个不消掉生成元的简单商，再嵌入正则并延拓。将此分离性用于正则模对任何单边理想的商，给出双零化子等式，即书中的自内射判据。

---
