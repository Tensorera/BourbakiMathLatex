## 题面

**a)** 设 A 是 E（直线的乘积）中一个非紧的闭凸集，且 $C_{A} = \{0\}$ （习题 18）。证明：如果 $B = \overline{A - A}$ ，且 M 是 $A \cup (-A)$ 的闭凸包，那么 B 与 M 都含直线（利用 II, 第 85 页, 习题 16, b)）。

**b)** 设 $\mathrm{A}_1, \mathrm{A}_2$ 是 E 中两个闭凸集，使得 $\mathrm{A}_1 + \mathrm{A}_2$ 闭，且 $\mathrm{A}_1$ 、$\mathrm{A}_2, \mathrm{A}_1 + \mathrm{A}_2$ 中没有一个含仿射直线。证明 $\mathrm{C}_{\mathrm{A}_1 + \mathrm{A}_2} = \mathrm{C}_{\mathrm{A}_1} + \mathrm{C}_{\mathrm{A}_2}$ （利用 II, 第 85 页, 习题 16, b)）。c) 设 A 是 E 中不含任何仿射直线的一个闭凸集，而 $\mathbf{M}_1, \dots, \mathbf{M}_n$ 是含于 A 中的闭凸集。如果 B 是 $\bigcup_{i} \mathbf{M}_i$ 的凸包，证明 $\overline{\mathbf{B}} = \mathbf{B} + \sum_{i} \mathbf{C}_{\mathbf{M}_i}$

以及 $C_B = \sum_i C_{M_i}$ （同样的方法）。

## 解答

**a)** 取 $a\in A$。$B$ 包含 $A-a$ 及其相反集。若 $B$ 不含直线，则第 16 题 b) 给出加法的零纤维紧，因而其闭子集 $\{(x,-x):x\in A-a\}$ 紧，推出 $A$ 紧，矛盾。对 $M$ 同理，它包含 $A$ 与 $-A$，使用闭图集 $\{(x,-x):x\in A\}$。

**b)** 写 $S=A_1+A_2$，选 $a_i\in A_i$，平移使 $a_i=0$，于是 $A_i\subset S$ 且都含零。包含 $C_{A_1}+C_{A_2}\subset C_S$ 由各自正射线判据立即得到。反之，若 $v\in C_S$，对每个整数 $m\ge1$ 可取 $x_{i,m}\in A_i$ 使 $x_{1,m}+x_{2,m}=mv$。缩放得 $x_{i,m}/m\in A_i$，二者和为 $v$。因 $S$ 闭凸无直线，第 16 题 b) 给出该纤维紧。取收敛子网，极限为 $z_1,z_2$ 且 $z_1+z_2=v$。对每个固定 $t\ge0$，$t x_{i,m}/m\in A_i$ 最终成立，由闭性 $tz_i\in A_i$。所以 $z_i\in C_{A_i}$，得反向包含。

**c)** 假定各 $M_i$ 非空（可删去空因子），并平移使 $0\in A$。记 $K=\sum_i C_{M_i}$。取 $B$ 中一个趋于 $\bar B$ 内给定点的网，可将其各项写成 $\sum_i t_{i,\alpha}x_{i,\alpha}$，$t_{i,\alpha}\ge0,\sum_i t_{i,\alpha}=1,x_{i,\alpha}\in M_i$；各加权项均在 $A$。由第 16 题 b) 的有限项版本，从和收敛可取子网使各项收敛，再取子网使各系数趋于 $t_i$。若 $t_i>0$，该项的极限属于 $t_i M_i$。若 $t_i=0$，令该项极限为 $v_i$，固定 $a_i\in M_i$。对任意 $s\ge0$，$s t_{i,\alpha}(x_{i,\alpha}-a_i)\in M_i-a_i$ 最终成立，故 $s v_i\in M_i-a_i$，即 $v_i\in C_{M_i}$。因此 $\bar B\subset B+K$。

反之给 $\sum_i t_i x_i+\sum_i v_i\in B+K$，把系数换成 $t_i^\varepsilon=(1-\varepsilon)t_i+\varepsilon/n>0$，并将 $x_i$ 换成 $x_i+v_i/t_i^\varepsilon\in M_i$。相应凸组合趋向给定点，故 $B+K\subset\bar B$。

渐近锥等式中的 $C_B$ 应理解为**闭包**的渐近锥；原书此处未印上划线，而先前的渐近锥定义只针对闭凸集。由 $\bar B=B+K$ 知 $K$ 的各方向都使 $\bar B$ 沿正倍平移仍含于自身，故 $K\subset C_{\bar B}$。反过来，进一步平移使 $0\in\bar B\subset A$。若 $v\in C_{\bar B}$，对每个正整数 $m$ 用闭包等式写
$$
mv=\sum_i t_{i,m}x_{i,m}+\sum_i w_{i,m},\qquad w_{i,m}\in C_{M_i}.
$$
除以 $m$，各项皆在 $A$：前一组由凸性，后一组因 $C_{M_i}\subset C_A\subset A$。有限项真加法在和为 $v$ 的纤维上给出各项的收敛子网。第一组的系数 $t_{i,m}/m\to0$，故同前得到其极限在 $C_{M_i}$；第二组也由锥闭性如此。于是 $v\in K$。

若特意把 $C_B$ 定义为未闭集 $B$ 的全局平移方向，则其等式可失败：取 $A=\mathbf R_+^2$、$M_1=\{(0,0)\}$、$M_2=\{(x,1):x\ge0\}$。$B$ 含原点却不含从原点出发的非零水平正射线，而 $C_{M_2}$ 正是其水平方向锥。

---
