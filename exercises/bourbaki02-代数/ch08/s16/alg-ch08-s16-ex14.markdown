## 题面

¶ 设 A 是一个诺特交换局部环，m 是它的极大理想，$\kappa$ 是体 A/m，而 S 是 A 上的一个 Azumaya 代数。

a) 设 $e$ 是 S 中的一个幂等元，它在 S/mS 中的像是一个不可分解幂等元。由中山引理（参看 VIII, 第 168 页，习题 16）推出，典范同态 $S \to \mathrm{End}_{\mathrm{A}}(Se)$ 是双射。

b) 假设 m 是幂零的 $^{*}$（或者更一般地，A 对 m-adic 拓扑是完备的） $^{*}$ 。证明同态 $r_{\kappa/A}: \mathrm{Br}(A) \to \mathrm{Br}(\kappa)$ 是单射。

\* $c$ ) 从现在起假设 A 是完备的。设 L 是 $\kappa$ 的一个有限次可分扩张，且是 $\kappa$-代数 S/mS 的一个分裂域。设 $x$ 是 L 的一个本原元素，$f$ 是它的极小多项式，F 是 A[X] 中的一个首一多项式（它在 $\kappa$ [X] 中的像是 $f$），并设 B = A[X]/(F)。证明 B 是一个局部 A-代数（作为 A-模是自由且有限生成的），其极大理想为 mB，剩余域同构于 L；B-代数 S $_{(B)}$ 同构于一个矩阵代数。

$d$ ) 此外，假设 L 是 $\kappa$ 的一个伽罗瓦扩张（伽罗瓦群为 G）。证明 G 在 L 上的作用可提升为在 A-代数 B 上的一个作用（设 $G'$ 是这个代数的自同构群；由 Hensel 引理（《交换代数》，III, §4, No. 3, 第 215 页，定理 1）推出，自然同态 $G' \to G$ 是双射）。由中山引理推出，习题 13 中定义的同态 $\psi : B \otimes_A B \to B^G$ 是双射。

e) 证明同态 $\mathrm{H}^{q}(\pi):\mathrm{H}^{q}(\mathrm{G},\mathrm{B}^{*})\to\mathrm{H}^{q}(\mathrm{G},\mathrm{L}^{*})$ 是双射（对每个 $q\geqslant1$）。（对 $i\geqslant1$，设 $U^{i}$ 是 $B^{*}$ 中满足 $b\equiv1$ (mod $m^{i}B$ ) 的元素 b 所成的子群。注意 Z[G]-模 $U^{i}/U^{i+1}$ 同构于 $m^{i}B/m^{i+1}B$，从而同构于 L 的一个幂，并由习题 5, d) 推出 $\mathrm{H}^{q}(\mathrm{G},\mathrm{U}^{i}/\mathrm{U}^{i+1})$ 为零（对 $q\geqslant1$）。设 $c\in\mathrm{Z}^{q}(\mathrm{G},\mathrm{U}^{1})$。用归纳法构造一个序列 $(b_{n})$，其中 $b_{n}\in\mathrm{Z}^{q-1}(\mathrm{G},\mathrm{U}^{n})$，使得 $c-d^{q-1}(\sum_{i=1}^{n}b_{i})$ 属于 $\mathrm{Z}^{q}(\mathrm{G},\mathrm{U}^{n+1})$。由此得出 $\mathrm{H}^{q}(\mathrm{G},\mathrm{U}^{1})$ 为零（对 $q\geqslant1$）。

f) 由此得出，典范同态 $\mathrm{Br}(B/A)\to \mathrm{Br}(L/\kappa)$ 与 $\mathrm{Br}(A)\to \mathrm{Br}(\kappa)$ 都是双射。\*

## 解答

a) 这在剩余中心单代数分裂时成立，一般的“不可分解幂等元”不足。反例取 $A=\mathbf R$、$S=\mathbb H$、$e=1$；第一项维数为 $4$，$\operatorname{End}_A(Se)$ 维数为 $16$。在分裂情形，$\bar e$ 为秩一矩阵投影，剩余域上左乘给 $\mathbf M_n(\kappa)\simeq\operatorname{End}_\kappa((S/\mathfrak mS)\bar e)$。$S,Se$ 为有限投射、因局部性而自由，且 $Se$ 是右乘 $e$ 的像，所以该同态模 $\mathfrak m$ 后正是上述同构。由 Nakayama 及两自由模秩相同，它是同构。

b) 若剩余 Brauer 类为零，剩余矩阵代数有秩一幂等元。可在幂零理想上或在完备环上提升：从任意提升 $x$ 迭代 $x\mapsto x-(2x-1)^{-1}(x^2-x)$，因为 $(2x-1)^2=1+4(x^2-x)$，逆元存在且与 $x$ 交换，误差由 $\mathfrak m^jS$ 改进到 $\mathfrak m^{2j}S$。幂零时有限步终止，完备时取极限。应用修正的 a) 得 $S$ 为一自由 $A$-模的自同态代数，故类为零。

c) $F$ 首一，故 $B$ 自由，秩为 $\deg F$；它有限整于 $A$，所有极大理想都在 $\mathfrak m$ 上，而 $B/\mathfrak mB\simeq L$ 为域。故 $B$ 局部且完备。剩余 $S_B$ 为矩阵代数，由 b) 及局部环上有限投射模自由，$S_B$ 为矩阵代数。

d) $A$-代数映射 $B\to B$ 由 $X$ 的像决定。因 $f$ 可分，$L$ 中任一对应 Galois 变换后的根都由 Hensel 引理唯一提升到 $B$ 中 $F$ 的根。这给每个 $\sigma$ 唯一的提升；复合与逆由唯一性相容。$\psi$ 是同秩的有限自由 $B$-模间的映射，模极大理想后是有限 Galois 域扩张的标准同构，故本身同构。

e) $1+\mathfrak m^iB$ 模下一层在 $1+x\mapsto x$ 下等同于 $\mathfrak m^iB/\mathfrak m^{i+1}B\simeq(\mathfrak m^i/\mathfrak m^{i+1})\otimes_\kappa L$ 的加法模。它是若干 $L$ 的副本，由正规基和习题 3 在正次数无上同调。给 $U^1$ 中 $q$ 次闭链，先在第 $1$ 个分层中写成边界，提升一个 $(q-1)$ 次上链将余差推到 $U^2$；逐层重复。题面序列中的 $b_i$ 应属 $C^{q-1}$，因为它们的微分用来消去误差。$B$ 完备使这些修正逐点相乘收敛，极限的微分等于原闭链。所以 $H^q(G,U^1)=0$ 对所有 $q\ge1$，对 $1\to U^1\to B^\times\to L^\times\to1$ 用长正合列即得结论。

f) 习题 13(c) 用于 $B/A$ 与 $L/\kappa$，其标量因子集和约化相容；e) 的二次同构给相对 Brauer 群之间的双射。任一 $\kappa$-类有有限 Galois 分裂域 $L$，取其 c)、d) 的提升 $B$，相对双射给出该类的 $A$-提升。配合 b) 的单射即得绝对双射。

---
