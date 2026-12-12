## 题面

**第 21 题**

设 A 是环，F 是 A[X] 的首一多项式，B 是环 A[X]/F.A[X] ，m 是 A 的极大理想，k = A/m 是剩余域，$\bar{F}$ 是 F 在 k[X] 中的典范像。

**(a)** 设 $\overline{\mathbf{F}} = \prod_{i=1}^{n} f_i^{e_i}$ ，其中 $f_i$ 是 $k[\mathbf{X}]$ 中互不相同的不可约多项式。设 $\mathbf{F}_i \in \mathbf{A}[\mathbf{X}]$ 是首一多项式，使得它在 $k[\mathbf{X}]$ 中的典范像是 $f_i$ 。设 $\mathfrak{M}_i$ 表示理想 $\mathsf{mB} + \mathbf{F}_i$ . B（B 的）。证明诸 $\mathfrak{M}_i$ 互不相同，且是 B 中含 $\mathsf{mB}$ 的仅有的极大理想（注意 $\mathbf{B}/\mathsf{mB}$ 是 $\mathbf{A}/\mathsf{m} = k$ 上由 $\overline{\mathbf{F}}$ 的根生成的有限秩代数）。

**(b)** 对所有 i，记 $Q_{i} = mB + F_{i}^{e_{i}}$ . B。证明诸 $Q_{i}$ 在 B 中是 $M_{i}$ -准素的，且 $mB = Q_{1} \cap Q_{2} \cap \cdots \cap Q_{n} = Q_{1}Q_{2} \cdots Q_{n}$ 。

**(c)** 要使 B 是局部环，必须且只需 A 是局部环，且 $\overline{F}$ 是 k[X] 中某个不可约多项式的幂。

## 解答

**(a)** 商 $B/\mathfrak mB\simeq k[X]/(\bar F)$；其极大理想恰是各不可约因子 $(f_i)$ 的像，由理想对应，拉回就是各 $\mathfrak M_i$，彼此不同。

**(b)** $B/Q_i\simeq k[X]/(f_i^{e_i})$，只有一个素理想，故 $Q_i$ 为 $\mathfrak M_i$-准素。各 $Q_i$ 模 $\mathfrak mB$ 两两互素，所以本来也两两互素，有限交等于积。模 $\mathfrak mB$ 后，它们的交由所有 $f_i^{e_i}$ 的乘积给出，在 $k[X]/(\bar F)$ 中为零，故交恰为 $\mathfrak mB$。

**(c)** 对正次数首一 $F$，$A$ 嵌入有限自由 $A$ 代数 $B$，且扩张整。极大理想的收缩为极大理想，且每个 $A$ 的极大理想有极大理想在其上。故 $B$ 局部迫使 $A$ 局部；在 $A$ 局部时，各 $B$ 极大理想恰为 (a) 的名单，故只有一个当且仅当 $\bar F$ 是一个不可约多项式的幂。

---
