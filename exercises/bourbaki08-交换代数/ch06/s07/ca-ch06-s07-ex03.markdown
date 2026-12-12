## 题面

**第 3 题**

令 （$\mathbf{A}_i$）为域 $1 \leqslant i \leqslant n$ 的两两独立赋值环，并令 $\mathbf{K}$。对每个 $\mathbf{A} = \bigcap_{i} \mathbf{A}_i$，令 $i$ 为 $a_i$ 的理想 ，并记 $\neq 0$；$\mathbf{A}_i$$a = \bigcap_{i} a_i$；

证明对所有  都有 $i$。反之，若 $\mathfrak{a}_i = \mathbf{A}_i\mathfrak{a}$ 是 $\mathfrak{b}$ 的理想 ，且 $\neq 0$，则 $\mathbf{A}$$\mathfrak{b}_i = \mathbf{A}_i\mathfrak{b}$（使用第 2 节的定理 1）。$\mathfrak{b} = \bigcap_i \mathfrak{b}_i$（使用第 2 节的定理 1）。

## 解答

平凡赋值对应 $A_i=K$、$a_i=K$，可去掉。设 $v_i$ 为其余赋值。给定 $0\ne x\in a_i$，对每个 $j\ne i$ 取 $0\ne t_j\in a_j$。由弱逼近定理可选 $y\in K$，使
\[
v_i(y-x)>v_i(x),\qquad v_j(y)\ge v_j(t_j)\quad(j\ne i).
\]
于是 $y\in\bigcap_j a_j=a$，且 $y/x$ 为 $A_i$ 的单位，故 $x\in A_i a$。反向由 $a\subset a_i$。同一构造给出 $a$ 非零。

反过来，令 $\mathfrak p_i=\mathfrak m(A_i)\cap A$。独立性蕴含 $A_i$ 两两不可比较，故这些正是 $A$ 的全部极大理想，且 $A_i=A_{\mathfrak p_i}$（§7 第 1 节命题 1、2）。若 $x\in\bigcap_i A_i\mathfrak b$，则 $x\in A$。若 $x\notin\mathfrak b$，真理想 $(\mathfrak b:x)$ 落在某个 $\mathfrak p_i$。但 $x\in A_{\mathfrak p_i}\mathfrak b$ 意味着存在 $s\in A\setminus\mathfrak p_i$ 使 $sx\in\mathfrak b$，矛盾。因此 $\mathfrak b=\bigcap_i A_i\mathfrak b$。

---
