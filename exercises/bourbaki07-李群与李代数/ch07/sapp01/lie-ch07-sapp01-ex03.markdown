## 题面

**第 3 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

用 V 表示 $k$ 上的有限维向量空间。

假设 $k$ 代数闭。设 $A$ 与 $B$ 是 $V$ 的两个闭子集，$\mathfrak{a}$ （相应地 $\mathfrak{b}$ ）是由 $f \in A_V$ 中在 $A$ （相应地 $B$ ）上为零者组成的集合。证明下列性质等价：

**(i)** A ∩ B = ∅。

**(ii)** $\mathfrak{a} + \mathfrak{b} = \mathrm{A_V}$。

**(iii)** 存在多项式函数 $f$ （$V$ 上的），它在 $A$ 上等于 1，在 $B$ 上等于 0。

（利用 Hilbert 零点定理（《交换代数》第五章 §3 第 3 节）证明 (i) $\Longrightarrow$ (ii)。）

## 解答

(i)⇒(ii)：由于 $A,B$ 闭，它们分别是其消去理想的零点集。若 $\mathfrak a+\mathfrak b$ 是真理想，则在代数闭域上由 Hilbert 零点定理有公共零点，必属于 $A\cap B$，矛盾。

(ii)⇒(iii)：写 $1=u+v$，其中 $u\in\mathfrak a,\ v\in\mathfrak b$。于是 $v|_A=1,\ v|_B=0$。

(iii)⇒(i)：公共点会使同一个函数值同时为 $1$ 和 $0$，故不存在。

---
