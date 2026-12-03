## 题面

保留习题 3 的假设。设 $\mathrm{M} = \mathrm{M}_0 \oplus \mathrm{M}_1$ 是一个有限生成的自由分次右 A-模；存在唯一的整数 $p, q$，使得 $\mathrm{M}$ 同构于 $\mathrm{A}^{p|q}$。我们称 $\mathrm{M}$ 的一个基是适配的，如果它的前 $p$ 个向量是 0 次齐次的，后 $q$ 个是 1 次齐次的。

a) 设 u 是分次模 M 的一个自同构，$M_{\mathcal{B}}(u)$ 是它关于 B 的一个适配基的矩阵。证明元素 sdet $M_{\mathcal{B}}(u)$ 不依赖于 B 的选取。我们把它记作 sdet u。

b) 用 $u(1)$ 表示把自同态 u 视为分次模 M(1) 的自同构。若 B 是 M 的一个适配基，则交换 B 的前 p 个向量与后 q 个向量所得到的基 $^{\pi}B$ 是 M(1) 的一个适配基，且我们有 $M_{\pi\mathcal{B}}(u(1)) = ^{\pi}M_{\mathcal{B}}(u)$（习题 3, f)）。由此推出我们有 $\operatorname{sdet}(u(1)) = (\operatorname{sdet} u)^{-1}$。

c) 在每个分次左 A-模 N 上，我们通过置 $ax = (-1)^{ij}xa$（$a \in A_i$，$x \in N_j$）定义一个典范的分次右 A-模结构。特别地，我们把 M 的分次对偶 $M^{*gr}$ 视为一个分次右 A-模，它同样同构于 $A^{p|q}$。设 u 是 M 的一个自同构。我们用 ${}^{st}u$ 表示 $M^{*gr}$ 的由公式 $\langle{}^{st}u(x^{*}), x\rangle = (-1)^{rs}\langle x^{*}, u(x)\rangle$（$x^{*} \in (\mathrm{M}^{*\mathrm{gr}})_r$，$x \in M_s$）刻画的自同构。若 B 是 M 的一个适配基，则对偶基 $B^*$ 是 $M^{*gr}$ 的一个适配基，且我们有 $M_{\mathcal{B}^*}({}^{st}u) = {}^{st}M_{\mathcal{B}}(u)$（习题 3, f）。我们有 $\operatorname{sdet}({}^{st}u) = \operatorname{sdet}(u)$。

## 解答

唯一性先模去习题 3 的理想 $J$，所得偶环为非零交换环 $A_0/A_1^2$。偶、奇分量分别成为秩 $p,q$ 的自由模，取剩余域可读出其秩（零环须排除）。

a) 适配基变换在 $\operatorname{GL}(p|q,A)$ 中，矩阵被共轭。习题 3 的 sdet 是到交换群的同态，故共轭不改值。

b) 运算 $(1)$ 交换偶、奇子空间，重新排列两块的矩阵正是 $X^\pi$，故 sdet 取逆。

c) 对次数零的 $u$，要与习题 3(f) 的矩阵一致，配对公式应为 $\langle u^*x^*,x\rangle=\langle x^*,u(x)\rangle$，没有 $(-1)^{rs}$。例如纯偶系数域特征非二、$p=0,q=1$、$u=1$ 时，题面的配对会把恒等送为 $-1$，其 sdet 为 $-1$，已与题述矩阵式矛盾。用修正公式，在对偶基中左系数为原矩阵的转置项 $x_{ij}$；把左乘 $x_{ij}$ 移到右边时，因它的次数为 $d_i+d_j$，乘符号 $(-1)^{(d_i+d_j)d_j}$，其中 $d_j$ 是目标对偶基向量的次数。故右系数矩阵确是 $\left(\begin{smallmatrix}A^t&C^t\\-B^t&D^t\end{smallmatrix}\right)$。对偶基当然适配，最后应用习题 3(f) 得 sdet 相等。

---
