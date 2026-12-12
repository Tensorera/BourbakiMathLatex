## 题面

**第 7 题**

**(a)** 用习题 6 的记号，证明：若 M 是投射模，则 $\lambda(M) = -1$ 或 $\lambda(M) = +\infty$ 。若 A 是左 Noether 环，则对每个 A-模 M， $\lambda(M) = -1$ 或 $\lambda(M) = +\infty$ 。

**(b)** 若 $\mathfrak{a}$ 是环 $\mathbf{A}$ 的一个非有限生成的左理想，则 $\mathbf{A}_s / \mathfrak{a}$ 是单生成 A-模，且不具有有限表示，换言之 $\lambda(\mathbf{A}_s / \mathfrak{a}) = 0$ （第 8 目，引理 9）。

**(c)** 给出环 A 的单生成左理想 $\mathfrak{a}$ 的一个例子，使 $\mathbf{A}_s / \mathfrak{a}$ （它有有限表示）的对偶不是有限生成的右 A-模。

**(d)** 设 K 是交换域，E 是向量空间 $\mathbf{K}^{(\mathbf{N})}, (e_n)$ （第二个记号是它的典范基），T 是 E 的张量代数，因此它有一个由有限乘积 $e_{i_1}e_{i_2}\ldots e_{i_k}$ ( $k \geqslant 0, i_j \in N$ ，对所有 j) 组成的基。对给定的整数 n，设 b 是 T 中由乘积

$$
e _ {1} e _ {0}, e _ {2} e _ {1}, \dots , e _ {n} e _ {n - 1}
$$

与 $e_{n+k}e_n$ （对所有 $k\geqslant 1$ ）生成的双边理想；设 A 是商环 T/b，且对每个整数 $m$ ，设 $a_m$ 是 $e_m$ 在 A 中的典范像。证明：若 $\mathbf{M} = \mathbf{A}_s / \mathbf{A}a_0$ ，则 $\lambda (\mathbf{M}) = n$ （注意：对 $m\leqslant n - 1$ ， $a_m$ 的左零化子是 $\mathrm{A}a_{m+1}$ ，并利用习题 6(b)）。

## 解答

**(a)** 有限生成投射模 $P$ 的有限自由覆盖分裂，其核为有限生成投射模；迭代即得任意长度。左 Noether 环上，有限生成模的有限自由覆盖之核总有限生成，同样迭代。非有限生成时按定义为 $-1$。

**(b)** 典范满射 $A\to A/\mathfrak a$ 的核不有限生成。由第 6 题 (b)，模不可能有有限 $1$-表示；而它单生成，故 $\lambda=0$。

**(c)** 取交换方零扩张 $A=K\oplus V$，其中 $V$ 为无限维 $K$-空间且 $V^2=0$。若 $0\ne a\in V$，则 $(a)$ 单生成，$A/(a)$ 有限表示，其对偶通过在 $1$ 的类取值等同于 $\operatorname{Ann}(a)=V$。这里 $A$ 在 $V$ 上经 $K$ 作用，因此该对偶不有限生成。

**(d)** 英文本也将答案印为 $n$，但按第 6 题的长度约定应为 $n+1$。商代数有由不含任何禁用相邻对子之字词组成的基。右乘 $a_m$ 时，词的像或因末字母与 $a_m$ 构成禁用对子而为零，或为两两不同的基词。因此对 $0\le m<n$，左零化子是 $Aa_{m+1}$；而 $a_n$ 的左零化子为 $\sum_{k\ge1}Aa_{n+k}$。后者不有限生成，因为有限个基词组合的左倍数不可能出现一个末字母为新 $a_{n+k}$ 的基词。于是
$$
A\xrightarrow{\cdot a_n}A\xrightarrow{\cdot a_{n-1}}\cdots
\xrightarrow{\cdot a_0}A\longrightarrow M\longrightarrow0
$$
（$n=0$ 时只留 $\cdot a_0$）是长度 $n+1$ 的有限表示，最左箭头的核不有限生成。第 6 题 (b) 排除更长的有限表示，故 $\lambda(M)=n+1$。

---
