## 题面

¶ 设 A 是一个体，E 是有限维向量空间，Q 是 E 上的退化二次型；设 M 是 E 中 E $^{0}$ 的一个补子空间，B 是 Q 在 M 上的限制的（半单）克利福德代数。

a) 先设 A 的特征 ≠ 2。设 L 是 Q 在 E⁰ 上的限制的克利福德代数（同构于 ∧ E⁰），R₀ 是它的根基（由 E⁰ 在 L 中生成的理想，在 L 中余维数为 1）；证明 C(Q) 的根基 R （在相差一个同构的意义下）是这样得到的：按定理 1 的推论 4 中的方式在 $B \otimes_{A} R_{0}$ 上定义代数结构；并证明 C(Q)/R 同构于 B，且 C(Q) 是 B 与 R 的直和。

b) 设 A 的特征为 2。设 F 是 $\mathbf{E}^0$ 中由奇异向量 $x \in \mathbf{E}^0$ 组成的子空间，N 是 F 在 $\mathbf{E}^0$ 中的一个补。若 $(a_i)_{1 \leqslant i \leqslant d}$ 是 N 的一个基，且 $\mathrm{Q}(a_i) = \alpha_i$ ，则诸元素 $\alpha_i^{1/2}$ （取在 A 的一个代数闭包中）在 A 上线性无关。设 $(\alpha_i^{1/2})_{1 \leqslant i \leqslant e}$ 是域 $\mathrm{A}_1 = \mathrm{A}(\alpha_1^{1/2}, \ldots, \alpha_d^{1/2})$ 在 A 上的一个 2-基（第五章 § 8，习题 1），并令 $h = \dim F$ 。若 $\mathrm{B}_1$ 是中心单代数 $\mathrm{B} \otimes_{A} \mathrm{A}_1$ ，证明 $\mathrm{C(Q)}$ 同构于代数 $\mathrm{B}_1 \otimes_{A_1} \mathrm{L}_1$ ，其中 $\mathrm{L}_1$ 是一个维数为 $h + d - e$ 的向量空间在 $\mathrm{A}_1$ 上的外代数。若 $\Re_1$ 是 $\mathrm{L}_1$ 的根基（余维数为 1（在 $\mathrm{A}_1$ 上），于 $\mathrm{L}_1$ 中），则根基 $\Re$ （$\mathrm{C(Q)}$ 的）同构于代数 $\mathrm{B}_1 \otimes_{A_1} \Re_1$ ，$\mathrm{C(Q)/R}$ 同构于 $\mathrm{B}_1$ ，且 $\mathrm{C(Q)}$ 是 $\mathrm{B}_1$ 与 $\Re$ 的一个直和。

c) 假设仍如 $b$ ；再设 $h=0$ ， $d=1$ ， $e=0$ （这蕴含 dim M 为偶数）。若 Q $_{0}$ 是 Q 在 M 上的限制，证明 C $^{+}$ (Q) 同构于 C(Q $_{0}$ )。

## 解答

**(a)** 在特征不同于 $2$ 时，$Q$ 在极化根空间 $E^0$ 上为零，故 $L=\bigwedge E^0$，其正次数理想 $R_0$ 幂零且商为 $A$。由正交直和公式，$C(Q)=B\widehat\otimes_A L$（乘法中的符号依习题 1）。理想 $B\otimes R_0$ 幂零，商为半单代数 $B$，故它恰为根基。常数次数嵌入 $B$ 给出所求直和。

**(b)** 若 $\sum \lambda_i\sqrt{\alpha_i}=0$，平方得 $Q(\sum\lambda_i a_i)=0$，于是 $\sum\lambda_i a_i\in F\cap N=0$。这给出线性无关。特征 $2$ 下正交因子交换，故 $C(Q)=B\otimes_A L$。取 $F$ 的基 $b_1,\ldots,b_h$，则 $L$ 是交换多项式代数关于 $a_i^2=\alpha_i,\ b_j^2=0$ 关系的商。由 $2$-基条件，前 $e$ 个 $a_i$ 生成的子代数同构于 $A_1$（其标准单项式基映为 $A_1$ 的 $2$-基单项式）。对 $i>e$，令 $t_i=a_i-\sqrt{\alpha_i}$，取根在这个子代数内，则 $t_i^2=0$。故 $L$ 作为 $A_1$-代数，是 $t_i,b_j$ 共 $h+d-e$ 个变量的外代数（特征 $2$）。因此 $C(Q)\simeq B_1\otimes_{A_1}L_1$。同 (a)，正次数理想张量上 $B_1$ 后幂零，商为中心单代数 $B_1$，且常数部分给出分裂。

**(c)** 此时 $E^0=Aa$，$Q(a)=c^2$ 且 $c\in A^*$。令 $v=a/c$，则 $v$ 为中央奇元且 $v^2=1$。偶部等于 $B^+\oplus B^-v$，故映射 $b_++b_-\mapsto b_++b_-v$ 是从 $B$ 到偶部的线性同构。因 $v$ 中央且平方为 $1$，它保持乘法。

---
