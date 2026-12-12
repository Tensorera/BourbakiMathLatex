## 题面

**第 13 题**

设 $\mathbf{A}$ 是一个环，$\mathbf{X} = \operatorname{Spec}(\mathbf{A})$ 是它的谱。

**(a)** 若 X 的一个子集 F 是闭的，它就具有下列两个性质：(α) 对所有 p ∈ F，有 V(p) ⊂ F；(β) 对所有 p ∉ F，存在 V(p) 的一个闭子集，它包含 F ∩ V(p) 但不包含 p。

**(b)** 假设 X 是 Noether 的。证明 X 的每个具有 (a) 中性质 $(\alpha)$ 与 $(\beta)$ 的子集 F 在 X 中是闭的（考虑 $\overline{F}$ 的不可约分支，并利用习题 9 (a)）。

**(c)** 沿用习题 12 的记号，取 Y 为 R 的区间 [0, 1]。证明 Y 在 X = Spec(A) 中不是闭的（参看 § 2 习题 15），但满足 (a) 的条件 ( $\alpha$ ) 与 ( $\beta$ )。

## 解答

**(a)** 若 $F$ 闭且含 $\mathfrak p$，则含 $\overline{\{\mathfrak p\}}=V(\mathfrak p)$。若不含 $\mathfrak p$，$F\cap V(\mathfrak p)$ 自身就是所需相对闭集。

**(b)** 令 $Z=\overline F$。因 $X$ Noether，$Z$ 有有限个不可约分支 $Z_i=V(\mathfrak p_i)$（第 9 题）。对每个 $i$，$Z_i\setminus\bigcup_{j\ne i}Z_j$ 是 $Z_i$ 的非空稠密开集，同时是 $Z$ 的开子集。因为 $F$ 在 $Z$ 稠密，其与该开子集的交在其中稠密，故 $F\cap Z_i$ 在 $Z_i$ 稠密。由 $(\beta)$，这迫使 $\mathfrak p_i\in F$；再由 $(\alpha)$，$Z_i\subseteq F$。故 $F=Z$ 闭。

**(c)** 对 $Y=[0,1]$，$A=\mathcal C(Y;\mathbb R)$，由第 12 题，求值极大理想组成的 $Y$ 稠密。它不是全谱：在 $\mathfrak m_0$ 处局部化，函数 $t\mapsto t$ 的像非幂零，因为不在 $\mathfrak m_0$ 的函数在 $0$ 邻域非零，不能消去 $t^n$。所以存在 $A_{\mathfrak m_0}$ 的素理想避开该函数，收缩后真包含于 $\mathfrak m_0$，是非极大素理想。于是 $Y$ 不闭。作为闭点的集合，它满足 $(\alpha)$。任一素理想 $\mathfrak p$ 包含于唯一极大理想：若它同时含于两个不同求值核，取分别在相应两点非零且具有不交支撑的两个函数。它们的积为零，而前一函数不在前一求值核、后一不在后一求值核，故二者都不在 $\mathfrak p$，矛盾。因此对 $\mathfrak p\notin Y$，$Y\cap V(\mathfrak p)$ 是一个闭点且不同于 $\mathfrak p$，得到 $(\beta)$。

---
