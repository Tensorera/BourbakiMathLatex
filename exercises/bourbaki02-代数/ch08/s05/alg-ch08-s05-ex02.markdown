## 题面

设 K 是一个交换域（域），A 是 $\mathbf{M}_{3}(\mathrm{K})$ 的由形如下式的矩阵组成的子环

$$
\left( \begin{array}{c c c} a & 0 & 0 \\ b & c & 0 \\ 0 & 0 & a \end{array} \right)
$$

其中 $a, b, c$ 属于 K。设 M 是 A-模 $\mathrm{K}^3$；它是子模 $\mathrm{N} = \mathrm{Ke}_1 + \mathrm{Ke}_2$ 与 $\mathrm{P} = \mathrm{Ke}_3$ 的直和。

a) 证明 M 是平衡的，典范映射 $A_{M}^{\prime\prime} \rightarrow A_{N}^{\prime\prime}$（习题 1）是单的但不是满的，而典范映射 $A_{M}^{\prime\prime} \rightarrow A_{P}^{\prime\prime}$ 是满的但不是单的。

b) 由此给出环 B 上的模 Q 及其直因子子模 R 的一个例子，使典范映射 $B_{Q}^{\prime\prime} \rightarrow B_{R}^{\prime\prime}$ 既非单又非满（取 $B = A \times A$ 及 $Q = M \times M$）。

## 解答

**a)** 所有交换子元素都是 $K$-线性的，因为 $A$ 包含标量矩阵。与 $E_{11}+E_{33}$ 和 $E_{22}$ 交换要求保持 $Ke_1+Ke_3$ 及 $Ke_2$，再令其与 $E_{21}$ 交换，得到
$$
A_M'=\left\{\begin{pmatrix}s&0&0\\0&s&0\\t&0&u\end{pmatrix}:s,t,u\in K\right\}.
$$
再与 $\operatorname{diag}(1,1,0)$、$\operatorname{diag}(0,0,1)$ 及 $E_{31}$ 交换，要求保持 $N,P$，且限制到 $N$ 的第一行是 $(a,0)$，其中 $a$ 是限制到 $P$ 的系数。因此 $A_M''=A$，$M$ 平衡。$N$ 上与对角投影和 $E_{21}$ 交换的算子只有标量，故 $A_N''=\mathbf M_2(K)$；$A_P''=K$。限制到 $N$ 识别出 $A$ 的三个参数，但只有下三角矩阵为像，所以单而非满。限制到 $P$ 只保留 $a$，故满而非单。

**b)** 取 $B=A\times A$、$Q=M\oplus M$，分别由两因子作用，令 $R=N\oplus P$。$B$ 的两个中心幂等元迫使交换子按坐标分解，双交换子也按坐标分解。因此限制 $B_Q''\to B_R''$ 是 a) 中两限制的直积，第一分量非满，第二分量非单。

---
