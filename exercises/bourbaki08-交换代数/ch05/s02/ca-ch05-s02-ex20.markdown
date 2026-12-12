## 题面

**第 20 题**

设 A 是第三章 § 3 习题 15 (b) 中所定义的整环，C 是局部环 $\mathbf{A}_{\mathfrak{m}}$，$\mathfrak{n} = \mathfrak{mA}_{\mathfrak{m}}$ 是 C 的极大理想，L 是 A 与 C 的分式域。若 $x, y$ 是 X 与 Y 在 C 中的典范像，证明 $t = y / x$ 不属于 C，但 $t^2 \in \mathbf{C}$，从而 C 不是整闭的；此外 $\mathbf{C}' = \mathbf{C}[t]$ 是 C 的整闭包，且同构于 $\mathbf{S}^{-1}\mathbf{K}[\mathbf{T}]$（T 为未定元），其中 S 是 K[T] 中由既不被 T - 1 整除、也不被 T + 1 整除的多项式组成的乘性子集。证明 $\mathbf{C}'$ 是有限生成 C-模，且 $\mathbf{C}'$ 的位于 $\mathfrak{n}$ 之上的（极大）理想是主理想 $\mathfrak{q}_1 = (t - 1)\mathbf{C}'$ 与 $\mathfrak{q}_2 = (t + 1)\mathbf{C}'$；但局部环 $\mathbf{C}_{\mathfrak{q}_1}'$ 与 $\mathbf{C}_{\mathfrak{q}_2}'$ 不是在 C 上整的 C-代数。

## 解答

由第 III 章习题所给方程，除以 $x^2$ 可写成
$$
x(1+t^2)=t^2-1,\qquad
t^2=\frac{1+x}{1-x}\in C
$$
（$1-x$ 在 $C$ 中可逆）。同时 $x=(t^2-1)/(1+t^2)$、$y=tx$，故 $L=K(t)$，$t$ 是未定元。将这些表达式分别在 $t=1,-1$ 取值，$x,y$ 均为零。$C$ 的任一分母来自 $A\setminus\mathfrak m$，在两点均取同一非零值，故 $C$ 的每个元素在两点取同一值，$t$ 却不同。因此 $t\notin C$，但前式说明 $t$ 整于 $C$。

令 $S=\{f\in K[t]:f(1)f(-1)\ne0\}$。由前面的表示 $C[t]\subset S^{-1}K[t]$。反过来对 $f\in S$，乘积 $f(t)f(-t)$ 是 $t^2$ 的多项式，属于 $C$ 且模 $\mathfrak n$ 为非零的 $f(1)f(-1)$，故可逆。因此 $f(t)$ 在 $C[t]$ 内可逆，给出反向包含。所得 $C'$ 是 PID 的局部化，故整闭，并为 $C$ 在 $L$ 中的整闭包。$C'$ 为有限 $C$-模，因为由 $1,t$ 张成。它的两个极大理想恰是 $(t-1)$、$(t+1)$，二者都在 $\mathfrak n$ 上，因为它们置 $x=y=0$。在第一处局部化，$1/(t+1)$ 属于该局部环而不在 $C'$，故不整于 $C$。第二处同样用 $1/(t-1)$。所以二者均非整 $C$-代数。

---
