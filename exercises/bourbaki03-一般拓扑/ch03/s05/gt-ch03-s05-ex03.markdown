## 题面

设 $(x_{i})_{i\in I}$ 是豪斯多夫交换群 G 中点的一个族。对 I 的每个有限子集 H，令 $s_{H}$ 表示 $\sum_{i\in H}x_{i}$ ，而

设 A 是映射 $H \rightarrow s_{H}$ 关于有向集 $\mathfrak{F}(I)$ 的诸聚点所成之集。对 I 的每个有限子集 J，令 $\Phi(J)$ 表示诸点 $s_{H}$ 所成之集的闭包，其中 H 取遍 I 中使 $H \cap J = \varnothing$ 的有限子集。试证：若 $A \neq \varnothing$ ，则集 A - A（即由所有 $x - x'$ 组成的集，其中 $x \in A$ 且 $x' \in A$ ）与集 $B = \bigcap_{J \in \mathfrak{F}(I)} \Phi(J)$ 相同；并且无论如何都有 $B + B \subset B$ 。由此推出：若 A 非空，则 B 是 G 的一个闭子群，且 A 是 G 中 B 的一个陪集。

## 解答

记 \(s_F=\sum_{i\in F}x_i\)。聚点的定义给出
\[
 A=\bigcap_{J\in\mathfrak F(I)}\overline{\{s_H:H\supset J\}}
 =\bigcap_{J\in\mathfrak F(I)}(s_J+\Phi(J)).
\]

若 \(b,c\in B\)，给定有限 \(J\) 和零邻域 \(U\)，先取 \(V\) 使 \(V+V\subset U\)。取有限 \(H\) 与 \(J\) 不交，使 \(s_H\in b+V\)，再取有限 \(K\) 与 \(J\cup H\) 不交，使 \(s_K\in c+V\)。则 \(H\cup K\) 与 \(J\) 不交，且 \(s_{H\cup K}\in b+c+U\)。因此 \(b+c\in B\)。

若 \(a,a'\in A\)，取对称 \(V\) 使 \(V+V\subset U\)。给定有限 \(J\)，可先取 \(H\supset J\) 使 \(s_H\in a'+V\)，再取 \(K\supset H\) 使 \(s_K\in a+V\)。此时 \(K\setminus H\) 与 \(J\) 不交，且 \(s_{K\setminus H}\in a-a'+U\)。故 \(A-A\subset B\)。若 \(a\in A,b\in B\)，可先取 \(H\supset J\) 使 \(s_H\in a+V\)，再取与 \(H\) 不交的有限 \(K\) 使 \(s_K\in b+V\)。这证明 \(a+b\in A\)。

现在若 \(a\in A\)，便有 \(a+B\subset A\subset a+B\)。特别地，\(b=(a+b)-a\in A-A\)，故 \(B=A-A\) 对取负封闭，也含零。结合加法封闭性以及 \(B\) 是闭集之交，得到所求闭子群和陪集。

---
