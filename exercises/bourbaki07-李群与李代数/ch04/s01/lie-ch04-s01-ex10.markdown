## 题面

**第 10 题**

令 $\mathfrak{U}_n$ 为由置换 $w \in \mathfrak{S}_n$ 中符号等于 $+1$ 的那些置换组成的交错群。证明 $\mathfrak{U}_n$ 是 $\mathfrak{S}_n$ 的换位子群（使用习题 4 和 9）。对于任意整数 $i$ 满足 $1 \leqslant i \leqslant n - 2$，置 $u_i = s_i s_{i+1}$（沿用习题 4 的记号）。证明族 $(u_i)$，以及关系 $u_1^3 = 1$、$u_i^2 = 1$（当 $i \geqslant 2$ 时）、$(u_i u_{i+1})^3 = 1$（当 $1 \leqslant i \leqslant n - 3$ 时）和 $u_i u_j = u_j u_i$（当 $1 \leqslant i \leqslant n - 4$ 且 $i + 2 \leqslant j \leqslant n - 2$ 时）构成群 $\mathfrak{U}_n$ 的一个表示（使用习题 9）。

## 解答

相邻换位共轭，且长的奇偶是排列的符号，由习题 9 得 $[\mathfrak S_n,\mathfrak S_n]=\mathfrak A_n$。

题给 $u_i=s_i s_{i+1}$ 全部是三循环，所以 $i\ge2$ 时的 $u_i^2=1$ 已经不成立。一个与题面大部分关系一致的更正是取 $u_i=s_{i+1}s_1$。对 $n\ge3$，以 $s_0=s_1$ 在习题 9 代入，得到全部关系
$$
u_1^3=1,\quad u_i^2=1\ (i\ge2),\qquad
(u_i u_j^{-1})^{m(s_{i+1},s_{j+1})}=1\ (i<j).
$$
相邻 $j=i+1$ 时 $j\ge2$，关系化成 $(u_i u_{i+1})^3=1$；相隔至少二时是 $(u_i u_j)^2=1$。后者对 $i\ge2$ 等价于交换，在 $i=1$ 则等价于 $u_j u_1 u_j=u_1^{-1}$，不能写成交换。$n=2$ 的偶子群平凡。

---
