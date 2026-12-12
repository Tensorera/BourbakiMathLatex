## 题面

**第 9 题** ¶

设 A 为环，并设 (L, d) 为一个由有限生成自由 A-模组成的有界复形，它在次数 < 0 处为零。我们打算证明下列条件等价：

**(i)** 有 $\mathrm{H}_i(\mathrm{L}) = 0$ （对 $i > 0$ ）；

**(ii)** 有 $\operatorname{prof}_{\mathrm{A}}(\mathfrak{d}(d_i); \mathrm{A}) \geqslant i$ 且 $\operatorname{rg}(d_i) + \operatorname{rg}(d_{i+1}) = \operatorname{rg}_{\mathrm{A}}(\mathrm{L}_i)$ （对每个 $i \geqslant 1$ ）。

**a)** 证明只需对环 A 是 Noether 的情形证明这一命题（考虑由矩阵 $d_{i}$ （对 $i \geqslant 1$ ）的系数所生成的 A 的子环）。以下假设这个条件成立。

**b)** 若 A 是一个维数为 0 的局部环，证明 (ii) 蕴含 (i)（利用习题 8, b)）。

**c)** 假设环 A 是局部的，条件 (ii) 成立，且 $\operatorname{Supp}(\mathrm{H}_i(\mathrm{L})) = \{\mathfrak{m}_{\mathrm{A}}\}$ （对 $i \geqslant 1$ ）。证明 $\mathrm{H}_i(\mathrm{L}) = 0$ （对 $i \geqslant 0$ ）（设 $p$ 为使 $\mathfrak{d}(d_p) \neq \mathrm{A}$ 的最大整数；由习题 8, b) 推出 $\mathrm{H}_i(\mathrm{L}) = 0$ （对 $i > p$ ），然后由习题 8, a) 以及命题 3 的推论 2 （ $n^{\circ} 2$ ）推出复形 $0 \to L_p / B_p(L) \to L_{p-1} \to \ldots \to L_0$ 在次数 $>0$ 处是零调的）。

**d)** 证明蕴含关系 (ii)⇒(i)（化为 A 是局部的情形，并对 dim(A) 用归纳法论证）。

**e)** 我们假设复形 L 在次数 > 0 处是零调的。设 p 为与 A 相伴的一个素理想。证明对每个 $i \geqslant 1$ ，(Coker $d_{i}$ )p 是一个自由 Ap-模，其秩为 $\sum_{p \geqslant i-1} (-1)^{p} \operatorname{rg}_{\mathrm{A}}(\mathrm{L}_{p})$ ；此外，我们有 $\operatorname{rg}((d_{i})_{\mathfrak{p}}) = \sum_{p \geqslant i} (-1)^{p-i} \operatorname{rg}_{\mathrm{A}}(\mathrm{L}_{p})$ 以及 $\mathfrak{d}((d_{i})_{\mathfrak{p}}) = A_{\mathfrak{p}}$ （习题 8）。

$f)$ 于是我们有 $\operatorname{rg}(d_i) = \sum_{p \geqslant i} (-1)^{p - i} \operatorname{rg}_A(L_p)$ ，从而有 $\operatorname{rg}(d_i) + \operatorname{rg}(d_{i+1}) = \operatorname{rg}_\mathrm{A}(L_i)$ （对每个 $i \geqslant 1$ ）。

$g)$ 设 $i$ 为一个整数 $\geqslant 1$ ，并设 $\mathfrak{p}$ 为 $\mathrm{A}$ 的一个素理想。证明条件 $\mathrm{dp}_{\mathrm{A}_{\mathfrak{p}}}(H_0(L)_{\mathfrak{p}}) \geqslant i$ 等价于 $\mathfrak{d}(d_i)A_{\mathfrak{p}} \neq A_{\mathfrak{p}}$ ，亦即 $\mathfrak{d}(d_i) \subset \mathfrak{p}$ （利用习题 8, a)）。利用 § 1, 第 5 节的命题 8 以及定理 1，推出有 $\operatorname{prof}_{\mathrm{A}}(\mathfrak{d}(d_i); A) \geqslant i$ ，这就证明了蕴含关系 (i) $\Rightarrow$ (ii)。

## 解答

记 $b_i=\operatorname{rk}L_i,\ r_i=\operatorname{rk}d_i,\ I_i=\mathfrak d(d_i)$，并约定零阶子式为一。

**a)** 在一般环上，有限生成理想的 $\operatorname{prof}$ 正是 Koszul 深度（§1 第 3 段）。因此也可用非 Noether 版 Buchsbaum–Eisenbud 判据。下面说明其中的 Noether 归约要用在有限个具体的矩阵关系上，直接限制到系数子环未必保持复形正合。

任一方阵或长矩阵的如下基本性质可归约到有限生成系数子环：若 $R^s\to R^t$ 的全部 $s$ 阶子式杀掉 $0\ne a\in R$，则矩阵在 $R^s$ 上有非零核。事实上，在系数子环 $R_0$ 模掉 $\operatorname{Ann}_{R_0}a$ 后，子式全为零。取这个 Noether 环的一个极小素并局部化到 Artin 局部环。消去可逆矩阵项后，剩余矩阵至少还有一列且各项在极大理想，用非零 socle 造出核。于是原 Noether 商中也有非零核，乘 $a$ 将它送入 $R^s$。

充分性可按长度直接推广。借 §1 习题 13 可忠实平坦地添变量，使末端理想 $I_n$ 含长度 $n$ 的正则序列，也使各正深度子式理想含非零因子。若 $I_n$ 为单位，局部化后删掉末端一块恒等直和，归纳。一般截去 $L_0$ 后先由归纳得到 $H_i=0$ 对 $i\ge2$。若 $0\ne u\in H_1$，将该正则序列的任何一项倒置都会使 $I_n$ 成为单位，因此序列各项的某正幂都杀掉 $u$。正幂仍正则，记它们的理想为 $J$。于是 $u$ 给出 $\operatorname{coker}d_2$ 的 $J$-零化元，但后者有长度 $n-1$ 的自由分解，各自由项相对 $J$ 深度至少 $n$。深度引理逐项下降给余核相对深度至少一，矛盾。

必要性先从最高项向下消去：一个单射自由矩阵由上述基本性质可知满列子式理想深度至少一。在每一步，添变量使前一步的秩阶子式理想含非零因子，再倒置该元；这不消失任何原先非零的子式或共同零化元。之后局部把前一步矩阵写为一块恒等和零块，由正合性下一步在补自由模上单射。再次应用上述性质，得秩相加及下一子式理想深度至少一。再取各子式理想中非零因子的乘积 $y$（也可先添变量）。模 $y$ 后复形在次数至少二处仍正合，截去零阶后按长度归纳。该截断的秩由各自由项的交替和确定，故其秩阶子式正是原 $I_i$ 的像（$i\ge2$）。在商上这些理想深度至少 $i-1$，加回正则元 $y$ 就给至少 $i$。这一非 Noether 论证亦可参见 [Hochster 的证明](https://sites.lsa.umich.edu/hochster/wp-content/uploads/sites/1337/2024/12/AcylcityCrit.pdf)。

**b)** 在零维 Noether 局部环中，任意真理想有非零 socle 为共同零化元，故正深度迫使 $I_i=A$。各处以习题 8(b) 结合复形关系及秩和公式得正次正合。

**c)** 正确结论是 $H_i=0$ 对 $i>0$，零次同调一般是所分解的非零模。若所有 $I_i$ 都是单位，直接用习题 8。否则令 $p$ 为末个非单位理想的次数。逐次删去 $i>p$ 的分裂恒等块，得到题示长度 $p$ 的自由复形；这里 $\operatorname{coker}d_{p+1}=L_p/B_p$ 局部自由。由 $I_p$ 的深度条件，$\operatorname{prof}A\ge p$。最上面的同调是自由模的有限长度子模，必为零。取余核后，深度引理使其深度仍至少 $p-1$。沿复形继续，在每个正次数用剩余模深度至少一排除有限长度的同调。这也就是 §1 的消调引理。

**d)** 素点处的 $r_i$ 不变：$I_i$ 有限生成且深度正，因此没有非零共同零化元，不会被局部化成零。深度条件在局部化后保留。化为局部，并对局部维数归纳，在任意非极大点正次同调已为零，所以其支撑都包含于极大理想这一点（允许为空）。用 c) 结束。

**e)** 在相伴素点 $\mathfrak p$ 上，底模有有限投射维数且环深度零，故依 Auslander–Buchsbaum 底模自由（或为零）。分解因而逐项分裂。由顶端起算各像的秩，得
$$
\operatorname{rk}(d_i)_\mathfrak p=\sum_{j\ge i}(-1)^{j-i}b_j,\qquad
\operatorname{rk}(\operatorname{coker}d_i)_\mathfrak p
=\sum_{j\ge i-1}(-1)^{j-i+1}b_j.
$$
第二个公式的符号以 $j=i-1$ 为正。分裂正规形使秩阶子式理想为单位。

**f)** 各相伴素点按 e) 有同一个局部秩。任何非零子式都作为 $A$ 的元素在某一相伴素点保持非零（取其循环子模的相伴素点）。因此全局秩不能更大，局部也给下界。交替和立即给相邻两秩相加。

**g)** 局部自由分解中，$\operatorname{coker}d_i$ 是自由恰当底模有投射维数 $\le i-1$：一向由截断分解，另一向由局部极小分解与可消去恒等块，或由高阶 syzygy 投射性。依习题 8 和 f)，这恰等价于 $I_i$ 局部为单位。在 $V(I_i)$ 中底模非零且其局部投射维数至少 $i$，Auslander–Buchsbaum 使局部环深度至少 $i$。用沿闭集深度公式得 $\operatorname{prof}(I_i;A)\ge i$。

---
