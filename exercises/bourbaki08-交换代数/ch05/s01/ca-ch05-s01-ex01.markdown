## 题面

**第 1 题**

设 $d$ 为一个在 $\mathbf{Z}$ 中不被平方数整除的有理整数。证明：域 $\mathbf{K} = \mathbf{Q}(\sqrt{d})$ 中在 $\mathbf{Z}$ 上整的元素形如 $a + b\sqrt{d}$（其中 $a \in \mathbf{Z}$、$b \in \mathbf{Z}$），若 $d - 1 \not\equiv 0 \pmod{4}$；而形如 $(a + b\sqrt{d})/2$（其中 $a \in \mathbf{Z}$、$b \in \mathbf{Z}$，且 $a$ 与 $b$ 同为偶数或 $a$ 与 $b$ 同为奇数），若 $d - 1 \equiv 0 \pmod{4}$（参见《代数》第七章 § 1 习题 8）。由此推出 $\mathbf{A} = \mathbf{Z}[\sqrt{5}]$ 不是整闭的，并给出 $\mathbf{Q}[\sqrt{5}]$ 中一个在 $\mathbf{A}$ 上整的元素的例子，但它在 $\mathbf{A}$ 的分式域上的极小多项式的系数不属于 $\mathbf{A}$。

## 解答

若 $d\ne1$，写 $x=a_0+b_0\sqrt d$，其中 $a_0,b_0\in\mathbb Q$。$x$ 在 $\mathbb Z$ 上整当且仅当其迹和范数都为整数：必要性由共轭的整性及 $\mathbb Z$ 在 $\mathbb Q$ 中整闭得到，充分性用首一方程 $T^2-\operatorname{Tr}(x)T+N(x)$。置 $a=2a_0,b=2b_0$，则 $a\in\mathbb Z$ 且 $db^2\in\mathbb Z$。若 $b$ 的既约分母为 $s$，则 $s^2\mid d$，故 $b\in\mathbb Z$。范数条件变为 $a^2\equiv db^2\pmod4$。若 $b$ 偶，$a$ 也偶；若 $b$ 奇，平方自由的 $d$ 模 $4$ 只能是 $1,2,3$，同余迫使 $d\equiv1$ 且 $a$ 奇。反向直接验证。$d=1$ 时两项的式子都给出 $\mathbb Z\subset\mathbb Q$，与题列相符。

取 $x=(1+\sqrt5)/2$，则 $x^2-x-1=0$ 而 $x\notin A=\mathbb Z[\sqrt5]$，所以 $A$ 不整闭。$x\in\operatorname{Frac}A$，故它在该分式域上的极小多项式是 $T-x$，其常数系数不在 $A$。

---
