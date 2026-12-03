## 题面

我们用 B 表示环 A(ε)（X，第 27 页）；设 C 为 (B, B)-双模的复形，使得 $C_{n} = B$ 对所有 $n \in \mathbf{Z}$ , $d(x) = \varepsilon x$ 对所有 $x \in C$ 。证明复形 C 的同调为零，但 H $_{n}$ (C ⊗ $_{B}$ C) 对所有 $n \in \mathbf{Z}$ 都同构于 A。由此推出，在引理 1 和命题 4（第 66-67 页）中不能去掉“E 上有界”这一假设。

## 解答

设 $B=A[\varepsilon]/(\varepsilon^2)$。乘以 $\varepsilon$ 的核和像都是 $\varepsilon A$，故 $C$无同调。将全复形 $D=C\otimes_B C$ 的每项写成 $\bigoplus_{p\in\mathbb Z}Be_p$，其中 $p$ 是第一因子的次数。微分由
$$
d(be_p)=\varepsilon b\bigl(e_{p-1}+(-1)^p e_p\bigr)
$$
给出。对 $A$ 分量，诱导到 $\varepsilon A$ 分量的映射为
$$
T:(a_p)_p\longmapsto (a_{j+1}+(-1)^j a_j)_j .
$$
这是有限支撑序列上的单射：若有非零项，取其最小下标 $p$，则输出在 $p-1$ 处非零。因此 $H_n(D)$ 是 $T$ 的余核。关系 $e_{p-1}+(-1)^p e_p=0$ 表明余核由 $e_0$ 生成。递推取 $w_0=1$ 和 $w_{p-1}+(-1)^p w_p=0$，则 $e_p\mapsto w_p$ 给出余核到 $A$ 的逆映射。故每个全次数的同调都同构于 $A$。当 $A\ne0$ 时，$C\to0$ 是拟同构，但张量 $C$ 后就失去这个性质，即使两因子逐项自由。

---
