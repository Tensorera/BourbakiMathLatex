## 题面

**第 25 题**

设 A 是一个环，S 是 A 的一个乘性子集。A 的理想 a 称为 S-可逆的，如果存在 $s \in S$ 及 A 的一个理想 b，使得 ab = As；A 的两个理想 a、b 称为 S-等价的，如果存在 S 中的 s、t，使得 sa = tb。证明 A 的 S-可逆理想的 S-等价类组成一个乘法群 $C_{S}$ 。若 S 是饱和的（ $\S 2$ 习题 1），且 S 中没有元素是 A 中的零因子，证明群 $C_{S}$ 同构于 A 的全分式环 B（以及 $S^{-1}A$ ）的可逆子 $S^{-1}A$ -模的类组成的群。

## 解答

$S$-等价为等价关系：若 $s\mathfrak a=t\mathfrak b$、$s'\mathfrak b=t'\mathfrak c$，乘得 $s's\mathfrak a=tt'\mathfrak c$。它与理想乘法相容，而两个 $S$-可逆理想的乘积仍 $S$-可逆。若 $\mathfrak a\mathfrak b=As$，则 $\mathfrak b$ 也 $S$-可逆，且 $As$ 与 $A$ 等价，故 $\mathfrak b$ 的类是逆元。这证明 $C_S$ 为交换群。

设 $S$ 饱和且其元素为非零因子，置 $R=S^{-1}A$、$Q=Q(A)$。两环 $A,R$ 有同一全分式环，因为 $a/s$ 在 $R$ 中为非零因子恰当 $a$ 在 $A$ 中是非零因子（若 $a$ 的零化子非零，其元素不会被 $S$ 消去）。此时 $C_S$ 的自然识别是
$$
C_S\simeq\ker\big(\operatorname{Pic}(A)\longrightarrow\operatorname{Pic}(R)\big).
$$
具体说，它对应于可取为 $R\subset Q$ 中可逆 **$A$-子模**、且扩张到 $R$ 后等于 $R$ 的那些同构类。证明如下。

若 $\mathfrak a\mathfrak b=As$，则在 $R$ 中 $\mathfrak a$ 与 $s^{-1}\mathfrak b$ 互为分式逆。由有限和 $1=\sum_i a_i(s^{-1}b_i)$，映射 $x\mapsto(s^{-1}b_i)x\in A$ 构成对偶族，故 $\mathfrak a$ 有限投射，且局部为秩一（在任一局部环中，该和至少一个乘积为单位，于是相应 $a_i$ 生成该处的 $\mathfrak a$）。又 $\mathfrak aR=R$，所以它的类在上述核中。若两个这样的理想同构，该同构扩张到 $R$ 就是乘某个 $v\in R^\times$，故原理想也由这一乘法送到另一个。写 $v=a/s$、$v^{-1}=b/t$，因 $A\to R$ 单射，有 $ab=st\in S$，饱和性保证 $a,b\in S$。因此同构恰给 $S$-等价。

反之取秩一投射 $L$ 且 $L\otimes R\simeq R$。因为 $L$ 是自由模的直因子，$S$ 的元素在其上单射，故可将 $L$ 嵌入 $R$。清去有限多个生成元的分母，将其同构地写为 $A$ 的理想 $\mathfrak a$，其扩张为 $R$。将 $\operatorname{Hom}_A(\mathfrak a,A)$ 用局部化后的标量乘法识别为 $\mathfrak a^{-1}=\{v\in R:v\mathfrak a\subseteq A\}$。配对是满射，因为在各极大理想处秩一自由时满射，所以 $\mathfrak a\mathfrak a^{-1}=A$。对有限生成的 $\mathfrak a^{-1}$ 再取 $t\in S$ 清分母，得到理想 $\mathfrak b=t\mathfrak a^{-1}\subseteq A$，满足 $\mathfrak a\mathfrak b=At$，即为 $S$-可逆。

题末若按字面指所有可逆 $R$-子模的类，则结论不成立，因为 $\mathfrak aR$ 对每个 $S$-可逆理想都已等于 $R$。具体取 $S=A^\times$（饱和），令 $A$ 为第 11 题中的环。此时 $R=A$，$S$-可逆理想只有 $A$，而第 11 题构造的非主可逆理想给出全分式域内一个非平凡的可逆 $R$-子模类。

---
