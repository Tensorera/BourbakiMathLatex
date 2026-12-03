## 题面

¶ 设 A 是一个环，使得 A-模 $A_{s}$ 是一族有限的左理想 $(\mathfrak{I}_{i})_{1\leqslant i\leqslant n}$（作为 A-模彼此同构）的直和。

a) 证明在 A 中存在一族元素 $e_{i,j}$（$1 \leqslant i \leqslant n$，$1 \leqslant j \leqslant n$），使得 $e_{i,j}e_{h,k} = \delta_{j,h}e_{i,k}$，其中 $\delta_{j,h}$ 表示克罗内克符号，且 $I_i = Ae_{i,i}$（参见 VIII, 第 39 页，习题 5 及 I, §8, 第 173 页，习题 12）。反之，若在 A 中存在一族 $n^2$ 个元素 $e_{i,j}$，使得 $e_{i,j}e_{h,k} = \delta_{j,h}e_{i,k}$ 且 $1 = \sum_{i=1}^{n} e_{i,i}$，则诸左理想 $Ae_{i,i}$ 作为 A-模同构（参见 VIII, 第 39 页，习题 5）。此外，若 B 是 A 中与所有 $e_{i,j}$ 交换的元素组成的子环，则 A 同构于矩阵环 $\mathbf{M}_n(\mathbf{B})$，且 B 同构于诸 A-模 $Ae_{i,i}$ 中每一个的交换子之反环（利用 VIII, 第 78 页及 VIII, 第 65 页，推论）。

b) 设 M 是一个 A-模。证明诸 $N_{i} = e_{i,i}M$ 是 B-模，且 M 作为 B-模是诸 $N_{i}$ 的直和；此外，诸 B-模 $N_{i}$ 两两同构（考虑映射 $x \mapsto e_{i,1}x$ 与 $y \mapsto e_{1,i}y$），且诸 $N_{i}$ 的零化子等于 B 与 M 在 A 中的零化子之交。反之，对每个 B-模 N，在 n 个同构于 N 的 B-模的直和 M 上定义一个 A-模结构，使 $e_{1,1}M$ 同构于 N。

c) 对 $N_{1}$ 的每个 B-子模 P，指定 M 的 A-子模 $\sum_{i=1}^{n} e_{i,1}P$。证明这定义了从 $N_{1}$ 的 B-子模组成的集合到 M 的 A-子模组成的集合的双射，且它对包含关系严格递增。

## 解答

**a)** 取每个 $I_i$ 到同一个左 $A$-模的坐标同构，写其逆为 $\iota_i:I_1\to I_i\subset A$，坐标投影为 $p_i:A\to I_1$。使右乘 $e_{ij}$ 等于 $\iota_jp_i$，这唯一确定 $e_{ij}$，因为正则左模上的所有自映射都是右乘。复合公式给出
$$
e_{ij}e_{hk}=\delta_{jh}e_{ik},
\qquad
\sum_i e_{ii}=1,
\qquad
I_i=Ae_{ii}.
$$
反过来有这样的矩阵单位时，右乘 $e_{ij}$、$e_{ji}$ 在两左理想间互逆，故它们同构。

令 $R=e_{11}Ae_{11}$。映射 $B\to R$、$b\mapsto e_{11}be_{11}$ 是环同构，逆为 $r\mapsto\sum_i e_{i1}re_{1i}$；矩阵单位相乘直接验证后者与所有 $e_{ij}$ 交换。又
$$
a\longmapsto (e_{1i}ae_{j1})_{i,j}
$$
给出 $A\simeq\mathbf M_n(R)$，其逆为 $(r_{ij})\mapsto\sum_{i,j}e_{i1}r_{ij}e_{1j}$。最后，$Ae_{11}$ 的左 $A$-自同态由其在 $e_{11}$ 上的值确定，且正是由 $R$ 的元素右乘，故其交换子为 $R^{\mathrm{op}}$。其他 $Ae_{ii}$ 同构，结论相同。

**b)** $e_{ii}$ 是正交且和为 $1$ 的幂等元，并与 $B$ 交换，故 $M=\bigoplus_i N_i$ 为 $B$-模直和。映射 $x\mapsto e_{i1}x$ 与 $y\mapsto e_{1i}y$ 互逆且 $B$-线性。因此各 $N_i$ 的 $B$-零化子相同，等于整个 $M$ 的 $B$-零化子，即 $B\cap\operatorname{Ann}_A(M)$。反过来，在 $N^n$ 上令 $\mathbf M_n(B)$ 按矩阵乘列向量作用，再通过 a) 的同构拉回，即给出所需结构。

**c)** 在 $M=\bigoplus_i e_{i1}N_1$ 下，$P$ 指定的和是 $n$ 份 $P$，稳定于 $B$ 和矩阵单位，故稳定于 $A$。若 $U$ 是 $A$-子模，用各 $e_{ii}$ 分解任一元素，再用 $e_{1i}$ 与 $e_{i1}$，得到 $U=\sum_i e_{i1}(U\cap N_1)$。反向取交又恢复 $P$，故二者互逆。它们都保包含，取交恢复原模亦保证严格包含时仍严格。

---
