## 题面

设 A 是一个交换环，J 是 A 的一个理想，B 是环 A/J，P 是一个 B-模。a) 证明正合列 $0 \rightarrow J/J^{2} \rightarrow A/J^{2} \rightarrow B \rightarrow 0$ 定义了 A-代数 B 的一个经 $J/J^{2}$ 的扩张（习题 10）。

b) 设 P 是一个 B-模。证明把 u 映到由 a) 中的扩张经 u 得出的扩张的同态 $\operatorname{Hom}_{\mathrm{B}}(\mathrm{J}/\mathrm{J}^{2},\mathrm{P}) \to \operatorname{Ex}_{\mathrm{A}}^{c}(\mathrm{B},\mathrm{P})$ 是一个同构。

## 解答

**(a)** $A/J^2\to B=A/J$ 是 $A$ 代数满射，核 $J/J^2$ 的平方为零。$B$ 在核上的乘法作用由取 $A$ 中代表的乘法得到，良定义，因为换代表的差与 $J$ 的乘积落在 $J^2$。所以由第 10 题 (a)，这正是经 $J/J^2$ 的扩张，且中间代数交换。

**(b)** 对任意交换 $A$ 代数扩张 $(C,i,p)$，记其结构同态为 $\alpha:A\to C$，满足 $p\alpha:A\to B$ 为典范投影。若 $j\in J$，则 $\alpha(j)\in i(P)$。因 $i(P)^2=0$，$\alpha(J^2)=0$。所以
$$
u:J/J^2\longrightarrow P,\qquad
u(j+J^2)=i^{-1}(\alpha(j))
$$
良定义，且是 $B$ 线性的，因为 $\alpha(a)$ 对核的作用是 $a+J$ 的作用。$\alpha$ 经过一个 $A$ 代数同态 $A/J^2\to C$，它在核上恰实现 $u$。由第 10 题 (e) 的泛性质，$C$ 同构于 (a) 中扩张沿 $u$ 的融合和。反过来，沿任一 $u$ 的融合和的结构同态满足 $[j,0]=[0,u(j+J^2)]$，所以用上述公式恢复的恰为 $u$。这证明一一对应。第 10 题 (f) 的加法性说明它是题给群同态，因而是同构。

---
