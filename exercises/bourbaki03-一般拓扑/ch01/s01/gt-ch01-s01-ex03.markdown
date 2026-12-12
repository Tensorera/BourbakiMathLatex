## 题面

若 $\mathbf{A}$ 是拓扑空间 $\mathbf{X}$ 的任一子集，用 $\alpha(\mathbf{A})$ 表示 $\overline{\mathbf{A}}$，用 $\beta(\mathbf{A})$ 表示 $\overline{\mathbf{A}}$。则 $\mathbf{A} \subset \mathbf{B}$ 蕴含 $\alpha(\mathbf{A}) \subset \alpha(\mathbf{B})$ 与 $\beta(\mathbf{A}) \subset \beta(\mathbf{B})$。$a)$ 证明：若 $\mathbf{A}$ 是开的，则 $\mathbf{A} \subset \alpha(\mathbf{A})$；若 $\mathbf{A}$ 是闭的，则 $\beta(\mathbf{A}) \subset \mathbf{A}$。

b) 由 a) 推出：若 A 是 X 的任一子集，则 $\alpha(\alpha(A)) = \alpha(A)$ 且 $\beta(\beta(A)) = \beta(A)$。

c) 给出集合 A 的一个例子 $*$（在实直线上）$_{*}$，使得七个集合 A、$\mathring{A}$、$\overline{A}$、$\alpha(A)$、$\beta(A)$、$\beta(\overline{A})$、$\alpha(\mathring{A})$ 两两不同，且除以下关系外不满足任何包含关系：$\mathring{A} \subset A \subset \overline{A}$，$\mathring{A} \subset \alpha(\mathring{A}) \subset \beta(A) \subset \overline{A}$，$\mathring{A} \subset \alpha(A) \subset \beta(\overline{A}) \subset \overline{A}$，$\alpha(\mathring{A}) \subset \alpha(A)$，$\beta(A) \subset \beta(\overline{A})$。

d) 证明：若 U, V 是两个开集，使得 $U \cap V = \varnothing$，则也有 $\alpha(U) \cap \alpha(V) = \varnothing$ [用 b)]。

## 解答

原页的双重装饰为 $\alpha(A)=\operatorname{int}\overline A$、$\beta(A)=\overline{\operatorname{int} A}$。二者皆保包含。

**(a)** 开集 $A$ 是闭包内的开集，故 $A\subset\alpha(A)$，对偶地闭集 $A$ 含 $\beta(A)$。

**(b)** 令 $U=\alpha(A)$，则由 (a) 有 $U\subset\alpha(U)$，同时 $U\subset\overline A$ 给 $\overline U\subset\overline A$，反向包含成立。取补集得到 $\beta^2=\beta$。

**(c)** 令 $J=(0,1)\cup(1,2)$，$A=J\cup(\mathbb Q\cap(3,4))\cup\{5\}$。计算得
$$
\begin{array}{c|l}
\operatorname{int}A&J\\
\alpha(\operatorname{int} A)&(0,2)\\
\beta(A)&[0,2]\\
\alpha(A)&(0,2)\cup(3,4)\\
\beta(\overline A)&[0,2]\cup[3,4]\\
\overline A&[0,2]\cup[3,4]\cup\{5\}
\end{array}
$$
除 $A$ 外，此表的唯一不可比对为 $\beta(A)$ 与 $\alpha(A)$，分别可用 $0$ 和 $7/2$ 作见证。$A$ 含 $5$ 而其内部与闭包以外的四行均不含 $5$；这四行又都含 $1$ 而 $A$ 不含 $1$。故恰有题述及其传递推出的包含关系。

**(d)** 若 $\alpha(U)\cap\alpha(V)$ 非空，它是非空开集并包含于 $\overline U$，故与 $U$ 相交。其与 $U$ 的交又是包含于 $\overline V$ 的非空开集，故与 $V$ 相交，矛盾。

---
