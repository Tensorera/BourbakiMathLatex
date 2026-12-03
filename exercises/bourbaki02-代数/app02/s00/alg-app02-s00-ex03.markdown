## 题面

¶ 设 $\mathrm{A} = \mathrm{A}_0 \oplus \mathrm{A}_1$ 是一个 $\mathbf{Z}/2\mathbf{Z}$ 型的分次环。假设 $\mathrm{A}_0$ 包含在 $\mathrm{A}$ 的中心中，且 $\mathrm{A}_1$ 的每个元素的平方为零。

a) 设 $A_{1}^{2}$ 是 $A_{0}$ 的由 $A_{1}$ 中两个元素的乘积生成的 Z-子模；证明 $A_{1}^{2}$ 是 $A_{0}$ 的一个诣零理想，且 $A_{1}^{2} \oplus A_{1}$ 是 A 的一个双边诣零理想。

b) 设 $p, q$ 是 $\geqslant 0$ 的整数。用 $A^{p|q}$ 表示自由分次右 A-模 $A_d^p \oplus A_d(1)^q$（II, §11, No. 2, 第 365 页，例 3），用 $\mathbf{GL}(p|q, \mathrm{A})$ 表示 $A^{p|q}$ 的（分次）（0 次）自同构所成的群。这样一个自同构在 $A^{p|q}$ 的典范基下由一个矩阵 $X = \begin{pmatrix} A & B \\ C & D \end{pmatrix}$ 表示，其中 $A \in \mathbf{M}_p(\mathrm{A}_0)$、$B \in \mathbf{M}_{p,q}(\mathrm{A}_1)$、$C \in \mathbf{M}_{q,p}(\mathrm{A}_1)$、$D \in \mathbf{M}_q(\mathrm{A}_0)$。证明矩阵 $A$ 与 $D$ 可逆（利用 $a$ 与 VIII, 第 168 页的习题 16）。

c) 对上述的 X，置 $\operatorname{sdet} X = \det(A - BD^{-1}C) \det D^{-1}$。证明 $\operatorname{sdet} X$ 是 $A_{0}$ 的一个可逆元素。

$d$ ) 证明每个矩阵 $X\in \mathbf{GL}(p|q,\mathrm{A})$ 可以写成一个乘积

$$
X = \left( \begin{array}{c c} I & R \\ 0 & I \end{array} \right) \left( \begin{array}{c c} P & 0 \\ 0 & Q \end{array} \right) \left( \begin{array}{c c} I & 0 \\ S & I \end{array} \right).
$$

（取 $R = BD^{-1}$、$P = A - BD^{-1}C$、$Q = D$、$S = D^{-1}C$。）

e) 证明 sdet 是从 $\mathbf{GL}(p|q,\mathrm{A})$ 到 $A_{0}$ 的可逆元素所成的群的一个同态。（利用 d) 归结为证明等式 $\operatorname{sdet}(XY)=\operatorname{sdet}X\operatorname{sdet}Y$，当 X 形如 $\binom{I}{S}\operatorname{sdet}(I)$（其中 S 是一个初等矩阵）时。注意，对每个矩阵 $R\in\mathbf{M}_{p,q}(\mathrm{A}_{1})$，矩阵 RS（相应地 SR）的任意两个元素的乘积为零，并由此推出等式 $\det(I-RS)=(\det(I-SR))^{-1}$。

f) 设 $X = \begin{pmatrix} A & B \\ C & D \end{pmatrix}$ 是 $\mathbf{GL}(p|q,\mathrm{A})$ 的一个元素；置 $^{st}X = \begin{pmatrix} t_{A} & t_{C} \\ -t_{B} & t_{D} \end{pmatrix}$ 与 $^{\pi}X = \begin{pmatrix} D & C \\ B & A \end{pmatrix}$。设 $Y \in \mathbf{GL}(p|q, A)$；我们有 $^{st}(XY) = ^{st}Y^{st}X$ 与 $^{\pi}(XY) = ^{\pi}X^{\pi}Y$。证明等式 $\operatorname{sdet}X = \operatorname{sdet}^{st}X = (\operatorname{sdet}^{\pi}X)^{-1}$（利用 d) 计算 $\operatorname{sdet}^{\pi}X$）。

## 解答

a) 若 $x,y$ 为奇次，从 $(x+y)^2=0$ 得 $xy=-yx$，且偶次与所有元素交换。故 $A_1^2$ 是 $A_0$ 的理想，$J=A_1^2\oplus A_1$ 是 $A$ 的双边理想。每个 $J$ 元素用有限多个奇次元素以及中心偶次系数表示，所含项均有正的奇因子数。多乘这些项超过可用奇生成元的总数，必重复一个奇元，反交换重排后因平方零而消失。故 $J$ 及 $A_1^2$ 皆是诣零理想。

b) 模 $J$ 后 $X$ 成为 $\operatorname{diag}(A,D)$ 且仍可逆，所以 $A,D$ 模 $A_1^2$ 的行列式可逆。$A_0$ 交换且该理想诣零，单位可提升，故它们在 $A_0$ 上可逆。

c)、d) 按题给 $R,P,Q,S$ 直接乘三个块因子，得到 $X$。两个幺幂块显然可逆，故 $P,Q$ 亦可逆，$\det P/\det Q$ 为 $A_0$ 的单位。

e) 对左乘上幺幂块，Schur 补不变且 $D$ 不变。对左乘可逆对角块，补与 $D$ 各左乘相应块，给所需比值因子。只需再证左乘单个奇项构成的下幺幂块 $L(S)$，任意下幺幂块都是这些的乘积。记 $R=BD^{-1}$，则新 $D'=(I+SR)D$，新补 $P'=(I+RS)^{-1}P$（展开，或用 $(I+RS)R=R(I+SR)$）。因 $S$ 仅一个奇非零项，$RS,SR$ 的矩阵元素中任意两项相乘为零，且 $\operatorname{Tr}(RS)=-\operatorname{Tr}(SR)$。所以 $\det(I+RS)=1+\operatorname{Tr}(RS)=\det(I+SR)^{-1}$，两变化在比值中抵消。由 d) 的生成分解就得到乘法性。

f) 转置反序公式通过分块直接相乘可验：交换两个奇因子恰带一个负号；交换奇偶块则没有。换位 $\pi$ 只是同时重新排列行、列，故保乘法。在 d) 的两种幺幂块上，sdet 都为 $1$，超转置和换位仍送到幺幂块（或其相反位置）。对偶次对角块，超转置不改两行列式，换位交换分子与分母。由 e) 得全部等式。

---
