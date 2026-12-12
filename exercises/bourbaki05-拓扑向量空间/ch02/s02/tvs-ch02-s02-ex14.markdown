## 题面

设 A 是 E（一个 Hausdorff 拓扑向量空间）中一个非空的闭凸子集。

**a)** 证明：对每个 $a \in \mathbf{A}$，集 $\bigcap_{\lambda > 0} \lambda(\mathbf{A} - a)$ 是 $\mathbf{E}$ 中以 0 为顶点的闭凸锥，且与 $a$ 无关。称它为 $A$ 的渐近锥，记作 $C_A$。对每个 $a \in A$，集 $a + C_A$ 是 $\{a\}$ 与包含在 $A$ 中且以 $a$ 为端点的那些开半直线之并。

**b)** 若 $x, y$ 是 $\mathbf{A}$ 中两点，使 $(x + \mathrm{C}_{\mathbf{A}}) \cap (y + \mathrm{C}_{\mathbf{A}})$ 是一个顶点 $z \in \mathbf{A}$ 的锥，则此锥必为 $z + \mathrm{C}_{\mathbf{A}}$。

**c)** 若 B 是 E 的另一个闭凸子集，使 $A \cap B \neq \varnothing$，则 $C_{A \cap B} = C_{A} \cap C_{B}$。d) 设 $V_{A}$ 是含于 $C_{A}$ 内的最大向量子空间（它在 E 中必然是闭的）。证明：若 $\phi$ 是 E 到 $E/V_{A}$ 上的典范同态，则 $A = \phi^{-1}(A_{0})$，其中 $A_{0}$ 是 $E/V_{A}$ 中一个不含任何直线的闭凸集。

**d)** 在由 N 到 R 中的有界映射所成的 Banach 空间 $\mathcal{B}(\mathbf{N})$（I, 第 4 页）中，给出一个无界闭凸集 A 的例子，使 $C_{A} = \{0\}$，且使得对 E 中每个 $b \neq 0$，存在一个整数 k 使 $(\mathbf{A} + kb) \cap \mathbf{A} = \varnothing$。

## 解答

**a)** 交集 $C$ 的元素恰是满足 $a+[0,\infty)v\subset A$ 的 $v$。若此条件在 $a$ 成立，给定 $b\in A,t\ge0$，令 $s\downarrow0$，则
$$
(1-s)b+s(a+(t/s)v)\longrightarrow b+tv .
$$
所以 $b+tv\in A$。因此 $C$ 与 $a$ 无关。定义式保证它闭且凸，半直线判据保证它是锥，并给出题述的并集表达式。

**b)** 设 $K=(x+C)\cap(y+C)$ 是以 $z$ 为顶点的锥。由 $z\in K$ 与 $C+C=C$ 得 $z+C\subset K$。若 $w\in K$，则 $z+t(w-z)\in x+C$ 对所有 $t>0$ 成立，将平移项除以 $t$ 并令 $t\to\infty$，由 $C$ 闭得 $w-z\in C$。故 $K=z+C$。

**c)** 在 $A\cap B$ 中取同一个基点应用 a)，同一半直线完全含在交集等价于完全含在两集。

**d)** $V_A=C_A\cap(-C_A)$，是最大的闭向量子空间，且 $A+V_A=A$。令 $A_0=\phi(A)$，则 $\phi^{-1}(A_0)=A$，故由商拓扑 $A_0$ 闭；凸性由线性像继承。若 $A_0$ 含直线，取其基点和方向的原像，利用饱和性得到 $A$ 中一条整直线。其方向及反方向均属 $C_A$，因而投影方向为零，矛盾。

**e)** 英文原书将末问标作 e)。在 $\ell^\infty$ 中取 $A=\{x:|x_n|\le n+1\ \forall n\}$。它由闭带相交而成，闭且凸；$(n+1)e_n\in A$，故无界。若 $v\in C_A$，因 $tv\in A$ 对所有 $t\ge0$ 成立，每个坐标必为零。若 $b_j\ne0$，取整数 $k$ 使 $|kb_j|>2(j+1)$，则两集在第 $j$ 坐标上的区间不交。

---
