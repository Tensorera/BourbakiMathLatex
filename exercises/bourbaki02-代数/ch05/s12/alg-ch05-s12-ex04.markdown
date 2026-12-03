## 题面

\* 将多项式 $\mathbf{X}^4 + 1 \in \mathbf{F}_p[\mathbf{X}]$ 分解为不可约因式。 \*

## 解答

$p=2$ 时，多项式为 $(X+1)^4$。以下设 $p$ 为奇素数。各根是本原八次单位根，故不可约因子的次数等于 $p$ 在 $(\mathbf Z/8\mathbf Z)^\times$ 中的阶。若 $p\equiv1\pmod8$，全部分成不同的一次因子 $\prod_{j=0}^3(X-\zeta^{2j+1})$，其中 $\zeta\in\mathbf F_p$ 的阶为 $8$。其余三种情形各有两个不可约二次因子，可写为
$$
\begin{array}{c|c|c}
p\bmod 8& a^2 & X^4+1\\\hline
3&-2&(X^2+aX-1)(X^2-aX-1)\\
5&-1&(X^2-a)(X^2+a)\\
7&2&(X^2+aX+1)(X^2-aX+1).
\end{array}
$$
这里各行所需平方根由二次互反律的补充公式存在，乘开即验。

---
