## 题面

¶ 设 A 是一个诺特局部环，m 是其极大理想，k = A/m。设 M 是一个非零有限生成 A-模。M 的深度，记为 prof (M)，定义为使得存在一个由 m 中元素组成的、对 M 完全切割的序列 $(x_{1}, \ldots, x_{n})$ 的整数 n 的上确界。

a) 证明 prof (M) = 0 当且仅当 m 与 M 相伴（X，第 172 页，习题 28），换句话说，如果 M 包含一个同构于 k 的子模（注意：包含在素理想并集中的理想必然包含在其中一个素理想中）。

b) 证明 prof(M) 是使得 Ext $_{A}^{n}$ (k, M) 非零的那些整数 n 的下确界（对 n 归纳论证）。如果 prof(M) = n，那么 m 中元素的每个对 M 完全切割的序列 (x $_{1}$ , …，x $_{p}$ )（p ≤ n）都可以扩充为 m 中对 M 完全切割的序列（x $_{1}$ , …，x $_{n}$ ）。 c) 如果 (x $_{1}$ , …，x $_{k}$ ) 是 m 中元素的、对 M 完全切割的序列，证明

$$
\operatorname{prof} \left(\mathbf {M} / (x _ {1} \mathbf {M} + \dots + x _ {k} \mathbf {M})\right) = \operatorname{prof} (\mathbf {M}) - k.
$$

d) 假设 M 具有有限投射维数。证明等式 dpA(M) + prof(M) = prof(A)（通过对 dpA(M) 归纳论证）。

e) 证明prof(A)是所有有限生成且具有有限投射维数的A-模的投射维数的上确界。

## 解答

在这一题的诺特局部情形，由第 7 小节定理 1 的推论 1，极大理想中的完全切割序列就是正则序列。每个初段相应的商非零（Nakayama 引理）。若逐次延长正则序列，$M$ 中由各初段生成的子模会严格递增，故由诺特性，任何给定序列都能延长至某个无法再延长的序列。

**(a)** 深度零即 $\mathfrak m$ 中每个元素都是 $M$ 的零因子。零因子集合是有限个相伴素理想之并，素理想回避说明这等价于 $\mathfrak m\in\operatorname{Ass}_A M$，也即 $\operatorname{Hom}_A(k,M)\ne0$。

**(b, c)** 若 $x\in\mathfrak m$ 在 $N$ 上正则，则 $0\to N\xrightarrow{x}N\to N/xN\to0$ 给出
$$
0\to\operatorname{Ext}_A^i(k,N)\to\operatorname{Ext}_A^i(k,N/xN)
\to\operatorname{Ext}_A^{i+1}(k,N)\to0.
$$
因为 $x$ 在第一变元 $k$ 上为零，所以相应的 Ext 乘法为零。又此时 $\operatorname{Hom}_A(k,N)=0$。因此 $\operatorname{Ext}_A^\bullet(k,N/xN)$ 的首个非零次数若为 $r$，则 $\operatorname{Ext}_A^\bullet(k,N)$ 的首个非零次数为 $r+1$。取任一个无法延长的序列，其最终商由 (a) 首个非零次数为零。逐项反推，序列长度恰是 $M$ 的首个非零 Ext 次数。故所有极大序列等长，给出 (b) 两结论。对任一正则初段直接使用同一计算，即得 (c)。

**(d)** 记 $s=\operatorname{prof}(A)$，$t=\operatorname{dp}_A(M)$。若 $t=0$，$M$ 是非零有限自由模，故深度 $s$。若 $t>0$，取极小自由满射 $F\twoheadrightarrow M$，核为 $K$。归纳得 $\operatorname{prof}(K)=s-t+1$。若 $t>1$，这个数严格小于 $s=\operatorname{prof}(F)$，且不可能为零，因为 $\operatorname{Hom}_A(k,K)\hookrightarrow\operatorname{Hom}_A(k,F)$。对 $0\to K\to F\to M\to0$ 取 $\operatorname{Ext}_A(k,-)$，于是 $M$ 的首个非零次数恰比 $K$ 小一。若 $t=1$，$K,F$ 都有限自由，且极小性使 $K\to F$ 的矩阵系数都在 $\mathfrak m$。所以在 $\operatorname{Ext}_A^s(k,-)$ 上此映射为零；若 $s=0$，与零次的单射矛盾，故 $s>0$。长正合列同样给出 $M$ 的首个非零次数 $s-1$。两种情形均得 $t+\operatorname{prof}(M)=s$。

**(e)** (d) 对所有非零待考模给出上界 $s$。取 $A$ 的长为 $s$ 的正则序列 $x$，其商 $A/(x)$ 的极小自由分解为 Koszul 复形，最高项在次数 $s$ 非零，所以投射维数为 $s$。

---
