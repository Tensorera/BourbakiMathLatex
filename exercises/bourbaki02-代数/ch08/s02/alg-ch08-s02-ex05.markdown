## 题面

设 $\mathrm{A}$ 是一个环。

a) A 的元素 e 是幂等的当且仅当映射 $x \mapsto xe$ 是左 A-模 $A_{s}$ 的一个投影算子（相应地，映射 $x \mapsto ex$ 是右 A-模 $A_{d}$ 的一个投影算子）。

b) 设 $e_{1}, e_{2}$ 是环 A 中的幂等元。证明群 $\mathrm{Hom}_{\mathrm{A}}(\mathrm{Ae}_{1}, \mathrm{Ae}_{2})$ 同构于 $e_{1}A \cap Ae_{2} = e_{1}Ae_{2}$，且环 $\mathrm{End}_{\mathrm{A}}(\mathrm{Ae}_{1})$ 同构于环 $e_{1}Ae_{1}$ 。

c) 设 $e_1, e_2$ 是 A 中的幂等元。证明下列性质等价：

(i) $Ae_{1} = Ae_{2}.$

(ii) $e_{1}e_{2}=e_{1}$ 与 $e_{2}e_{1}=e_{2}$ 。

(iii) $(1 - e_{1})\mathrm{A} = (1 - e_{2})\mathrm{A}.$

当这些性质成立时，存在可逆元 $a \in \mathrm{A}$，使 $e_2 = ae_1a^{-1}$ 。

d) 设 $e_{1}, e_{2}$ 是 A 中的两个幂等元。证明下列性质等价：

(i) 左 A-模 $Ae_{1}$ 与 $Ae_{2}$ 同构。

(ii) 右 A-模 $e_1\mathrm{A}$ 与 $e_2\mathrm{A}$ 同构。

(iii) 存在元素 $x, y$ 属于 $A$，使得 $xy = e_1$ 且 $yx = e_2$ 。

当这些性质成立时，我们称 $e_{1}$ 与 $e_{2}$ 是等价幂等元。

e) 若 A 中的幂等元等价且属于 A 的中心，则它们相等。

$f$ ) 设 $(e_i)_{i\in \mathrm{I}}$ 与 $(f_{i})_{i\in \mathrm{I}}$ 是 A 中幂等元的有限族，使得 $e_i e_j = 0$ 与 $f_{i} f_{j} = 0$（对 $i\in \mathrm{I}, j\in \mathrm{I}, i\neq j$），且 $e_i$ 等价于 $f_{i}$（对每个 $i\in \mathrm{I}$）。则 $e = \sum_{i\in \mathrm{I}}e_i$ 与 $f = \sum_{i\in \mathrm{I}}f_{i}$ 是 A 中的等价幂等元。

## 解答

**a)** 右乘 $e$ 在左正则模上线性，且平方为右乘 $e^2$；在 $1$ 处求值证明幂等性的逆向推论。右正则模的左乘同理。

**b)** 任意 $f:Ae_1\to Ae_2$ 由 $x=f(e_1)$ 决定，且 $x=e_1x\in Ae_2$。反过来，$x\in e_1Ae_2$ 给出 $ae_1\mapsto ax$，因 $x=e_1x$ 这与代表元无关。这样 $\operatorname{Hom}_A(Ae_1,Ae_2)\simeq e_1A\cap Ae_2=e_1Ae_2$。特别地，按通常的函数复合顺序，$x$ 对应右乘，所以 $\operatorname{End}_A(Ae_1)\simeq(e_1Ae_1)^{\mathrm{op}}$。题面不带反环的等式需用相反的复合约定，或改成右模。

**c)** $Ae_1\subseteq Ae_2$ 当且仅当 $e_1e_2=e_1$，两边交换得到 (i) 与 (ii) 等价。令 $f_i=1-e_i$。$f_1A=f_2A$ 等价于 $f_1f_2=f_2$、$f_2f_1=f_1$，展开正得 (ii)。此时 $n=e_2-e_1$ 满足 $n^2=0$，故 $a=1+n$ 可逆，且 $ae_1=e_2a=e_2$，所以 $e_2=ae_1a^{-1}$。

**d)** 由 b) 得两左理想同构当且仅当存在 $x\in e_1Ae_2$、$y\in e_2Ae_1$，使 $xy=e_1,yx=e_2$，因为两方向的右乘互逆。同理对右理想取左乘有同样判据。若 (iii) 中的 $x,y$ 原先不在相应角部，由 $e_1x=xe_2$、$e_2y=ye_1$ 可将其换成 $e_1xe_2,e_2ye_1$，两乘积仍分别是 $e_1,e_2$。于是三条等价。

**e)** 若二者中心，取 d) 中的角部因子，则 $x,y\in e_1e_2 A$，故 $e_1=xy=e_1 e_2 e_1$，$e_2=yx=e_1e_2 e_2$，因而 $e_1=e_1e_2=e_2$。

**f)** 对每个 $i$ 取 $x_i\in e_i A f_i$、$y_i\in f_i A e_i$，满足 $x_iy_i=e_i,y_ix_i=f_i$。不同指标间的交叉乘积由正交性为零，所以 $(\sum_i x_i)(\sum_i y_i)=e$，逆序得 $f$，两和均幂等且彼此等价。

---
