## 题面

**第 4 题**

设 A 为 Noether 局部环。令 $\delta(A) = [\mathfrak{m}_{A}/\mathfrak{m}_{A}^{2}:\kappa_{A}] - \dim(A)$（参见 § 4, 第 5 节）。

**a)** 证明 $\kappa_{\Lambda}$-向量空间 $H_{i}(\mathbf{z}, A)$（其中 $\mathbf{z}$ 为 $\mathfrak{m}_{\mathrm{A}}$ 的一个极小生成系）的维数与 $\mathbf{z}$ 的选取无关；记之为 $h_{i}(\mathrm{A})$。

**b)** 证明等式 $h_i(\mathrm{A}) = h_i(\widehat{\mathrm{A}})$ 对每个 $i$ 成立。

**c)** 证明有 $h_1(A) \geqslant \delta(A)$，且等号成立当且仅当 $A$ 是完全交环（第 2 节的注 2；化为 $A$ 完备的情形，并把 $A$ 表为商 $R/I$（其中 $R$ 为正则局部环且 $I \subset m_R^2$）后应用习题 4）。

**d)** 设 $(x_{1},\ldots,x_{p})$ 为 $m_{A}$ 中元素的生成理想 J 的一个完全割序列。证明等式 $h_{1}(A/J)-\delta(A/J)=h_{1}(A)-\delta(A)$（化为 p=1 的情形，并按 $x_{1}$ 属于或不属于 $m_{A}^{2}$ 分两种情形讨论）。

## 解答

**a)** 两个极小生成系由可逆矩阵联系：将后一组写成前一组的线性组合，系数矩阵模极大理想可逆，故在局部环上可逆。它在外幂上给 Koszul 复形同构，且同调被极大理想杀掉，所以维数不变。

**b)** $\widehat A$ 忠实平坦，极小生成组扩张后仍极小，Koszul 同调因平坦性只作换基。这些同调本就是剩余域向量空间，完备化保持其维数。

**c)** 可完备化并取极小 Cohen 表示 $A=R/I$，$R$ 正则且 $I\subset\mathfrak m_R^2$。此时 $\operatorname{edim}A=\dim R$，习题 3 给 $h_1(A)=\mu(I)$，而 $\delta(A)=\dim R-\dim A=\operatorname{ht}I$。生成元数至少为高度；在正则局部环高度等于深度，等号恰使极小生成组完全割。按完全交的定义即结论。

**d)** 逐次商掉正则元，只需一个 $x$。完备化，取上述极小表示，并以 $y$ 提升 $x$。正则性给 $I\cap(y)=yI$。若 $x\in\mathfrak m_A^2$，可选 $y\in\mathfrak m_R^2$，新表示的核为 $(I,y)$，其最小生成数为 $\mu(I)+1$：用上述交等式知 $I/\mathfrak m_R I$ 注入 $(I,y)/\mathfrak m_R(I,y)$，且 $y$ 在其外。因此 $h_1$ 增一。嵌入维数不变而维数减一，$\delta$ 也增一。若 $x\notin\mathfrak m_A^2$，则 $y$ 可作 $R$ 的一个坐标，$R/(y)$ 正则，新核仍含于极大理想平方且由交等式知最小生成数仍为 $\mu(I)$。两维数同时减一，所以 $h_1,\delta$ 均不变。差因此保持。

---
