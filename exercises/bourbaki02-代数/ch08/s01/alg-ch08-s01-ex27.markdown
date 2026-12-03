## 题面

设 D 是体，$\sigma$ 是 D 的一个自同构，$d$ 是 D 的加法群的一个满足 VIII, p. 9 中关系式 (1) 的自同态，A 是环 $\mathrm{D}[\mathrm{X}]_{\sigma,d}$ （VIII, p. 11）。给定 A 的一个非零元素 $\mathrm{P} = \sum_{n}a_{n}\mathrm{X}^{n}$ ，最大的整数 $n$ （使 $a_{n}\neq 0$ ）称为 P 的次数，记作 $\deg (\mathrm{P})$ 。我们令 $\deg (0) = -\infty$ 。

a) 设 F, G 是 A 的元素且 $G \neq 0$ ；证明存在 A 的完全确定的元素 Q, R（相应地， $Q', R'$ ），使得 $F = QG + R$ 且 $\deg(R) < \deg(G)$ （相应地， $F = GQ' + R'$ 且 $\deg(R') < \deg(G)$ ）。

b) 由此推出 A 的每个左（相应地，右）理想都是单生成的。若 F, G, H, K 是 A 的满足 AF + AG = AH 与 AF ∩ AG = AK 的元素，则我们有 $\deg(\mathrm{F}) + \deg(\mathrm{G}) = \deg(\mathrm{H}) + \deg(\mathrm{K})$ （注意到 D-向量空间 A/AF 的维数是 $\deg(\mathrm{F})$ ）。

c) A 的理想 AF 是极大的，当且仅当 F 不可约，即 F 不是两个非常数多项式的乘积。

## 解答

**a)** 若 $F,G$ 的非零首项为 $aX^m,bX^n$，则其乘积首项为 $a\sigma^m(b)X^{m+n}$，非零。若 $m\ge n$，左除法从 $F$ 中减去 $c X^{m-n}G$，其中 $c=a\sigma^{m-n}(b)^{-1}$，消去首项；右除法减去 $G c' X^{m-n}$，其中 $c'=\sigma^{-n}(b^{-1}a)$，亦消去首项。反复操作直至剩余次数小于 $n$，给出所求。若两种商余表达分别相减，非零商差乘 $G$ 的次数至少 $n$，而余数差次数小于 $n$，矛盾，故两种除法各自唯一。

**b)** 左（右）理想中取次数最小的非零元 $G$，用相应除法说明其余数总为零，故 $G$ 单生成。对 $F,G\ne0$，$AF\cap AG\ne0$（由习题 20，因为 $A$ 左诺特且无零因子），且 $AF+AG\ne0$。除法说明左 $D$-空间 $A/AF$ 的维数为 $\deg F$，对其他各项同理。标准正合列
$$
0\longrightarrow A/(AF\cap AG)\longrightarrow A/AF\oplus A/AG
\longrightarrow A/(AF+AG)\longrightarrow0
$$
中，前映射为对角，后映射为取差，取维数即得等式。如果 $F$ 或 $G$ 为零，交为零，和为另一理想，次数等式按 $-\infty$ 的约定直接成立。

**c)** 对非零非单位 $F$，$AF\subseteq AG$ 等价于 $F=QG$。它是严格包含且 $AG$ 是真理想，恰当且仅当 $Q,G$ 都不是单位，即都为非常数多项式（次数对非零乘积相加）。因此 $AF$ 极大当且仅当 $F$ 不可约。常数非零时 $AF=A$，零时 $AF=0$ 也不极大，例如 $AX$ 为非零真左理想，此处“不可约”按惯例限于非零非单位。

---
