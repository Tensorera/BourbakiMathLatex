## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间。

**a)** 设 u 为 E 上的正规部分算子，$(j, |u|)$ 为它的极分解。我们有 $|u^{*}| = |u|$ ，且 $u^{*}$ 的极分解是 $(j^{*}, |u|)$ 。我们有 $j|u| = |u|j$ 。

**b)** 设 u 为 E 上的自伴部分算子，$(j, |u|)$ 为它的极分解。我们有 $j = \mathrm{s}(u)$ ，其中函数 s 由下式定义

$$
\mathrm{s} (x) = \left\{ \begin{array}{l l} 1 & \text { if } x > 0 \\ 0 & \text { if } x = 0 \\ - 1 & \text { if } x <   0. \end{array} \right.
$$

**c)** 设 u 为 E 上的自伴部分算子，$(j, |u|)$ 为它的极分解。我们用 D 表示 $|u|^{1/2}$ 的定义域，并通过令下式成立来定义以 D 为定义域的部分埃尔米特形式 q

$$
q (x, y) = \langle | u | ^ {1 / 2} (x) \mid j | u | ^ {1 / 2} (y) \rangle .
$$

表示 $q$ 的部分算子与 $u$ 重合；若 $u$ 是正的，则 $q$ 是与 $u$ 相伴的正部分形式。

**d)** 设 u 与 v 为 E 上的自伴部分算子。用 $q_{u}$ 与 $q_{v}$ 表示按问题 c) 的方式定义的部分埃尔米特形式。假设 $\text{dom}(q_{u}) \cap \text{dom}(q_{v})$ 在 E 中稠密。u 与 v 在埃尔米特形式意义下的和是 E 上表示部分形式的部分算子 $u + v$

$$
q (x, y) = q _ {u} (x, y) + q _ {v} (x, y)
$$

其定义域为 $\mathrm{dom}(q_{u})\cap\mathrm{dom}(q_{v})$ 。证明部分算子 $u+v$ 是 $u+v$ 的扩张；若 u 与 v 是正的，则 $u+v$ 是正的自伴部分算子。

**e)** 给出一个例子，其中 $u + v$ 的定义域不稠密，但 $u + v$ 有定义。

**f)** 设 $n \geqslant 1$ 为整数，$S \subset R^{n}$ 为勒贝格测度为零的闭集。设 v 为 $R^{n}$ 上关于勒贝格测度可测的正函数，且 v 在 $R^{n}-S$ 上局部可积。自伴部分算子 $\Delta + m_{v}$ 有定义。

## 解答

**(a)** 对正规 $u$，用其谱演算写 $u=z(u)$、$u^*=\bar z(u)$，故 $|u|=|u^*|$ 都是函数 $|z|$ 的谱演算。令 $j$ 对应于 $z/|z|$（在零处取零），其初空间为 $(\ker u)^\perp$，并满足 $u=j|u|$。对 $u^*$ 取共轭函数，所得为 $(j^*,|u|)$。由于同源于谱演算，$j$ 与 $|u|$ 强交换，特别是 $j|u|=|u|j$，等式包含定义域一致。

**(b)** 在实谱上 $z/|z|$ 正是题给的符号函数，故 $j=s(u)$。

**(c)** 写 $H=|u|^{1/2}$。对 $y\in\operatorname{dom}H$，按定义，$x\mapsto q(x,y)$ 可由底空间中的向量表示，当且仅当 $jHy\in\operatorname{dom}H^*=\operatorname{dom}H$，此时表示值为 $HjHy$。因为 $j$ 与 $H$ 交换，而且在 $\overline{\operatorname{im}H}$ 上 $j$ 是酉的，条件等价于 $Hy\in\operatorname{dom}H$，即 $y\in\operatorname{dom}|u|$。表示值为 $j|u|y=uy$。若 $u\ge0$，$j$ 在 $\operatorname{im}H$ 上恒等，故 $q$ 即通常的正闭形式。

**(d)** 若 $y\in\operatorname{dom}u\cap\operatorname{dom}v$，则对任意 $x\in\operatorname{dom}q$，
$$
q(x,y)=\langle x,uy\rangle+\langle x,vy\rangle.
$$
所以形式和扩张算子和。若两算子均为正，和形式的范数平方为 $\|x\|^2+q_u(x,x)+q_v(x,x)$。一个在此范数下 Cauchy 的序列分别在两闭形式的范数中收敛，且底空间极限相同，故属于两个定义域的交并在和范数中收敛。于是 $q$ 为正的稠定闭形式，其表示算子正且自伴。

**(e)** 在 $L^2(\mathbb R)$ 中取 $u=\Delta$。枚举有理数 $(r_j)$，取 $1/2\le a<1$，令
$$
V(x)=\sum_{j\ge1}2^{-j}|x-r_j|^{-a}1_{\{|x-r_j|<1\}} .
$$
因为各项的 $L^1$ 范数一致乘 $2^{-j}$，$V\in L^1$ 且几乎处处有限。取 $v=m_V$。任一非零 $H^2$ 函数具有连续代表，且在某开区间上绝对值有正下界。该区间含有某个 $r_j$，故 $Vf$ 在其附近不能平方可积，因为 $2a\ge1$。因此 $\operatorname{dom}u\cap\operatorname{dom}v=\{0\}$。另一方面 $C_c^\infty(\mathbb R)\subset H^1(\mathbb R)\cap L^2(V\,dx)$，故形式和有稠密定义域。

**(f)** $\Delta$ 的形式域为 $H^1(\mathbb R^n)$，而 $m_v$ 的形式域为那些满足 $\int v|f|^2<\infty$ 的 $L^2$ 函数。二者的交包含 $C_c^\infty(\mathbb R^n\setminus S)$，因为 $v$ 在该开集上局部可积。此测试函数空间在 $L^2(\mathbb R^n)$ 稠密，因为闭集 $S$ 测度为零。因此按 (d)，正自伴的形式和存在。

---
