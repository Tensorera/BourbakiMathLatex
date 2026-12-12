## 题面

**第 15 题**

采用前面习题的记号，证明：若对于某个整数 $k \geqslant 0$，有 $\dim(A[X_1, ..., X_m]) \geqslant k + m + 1$ 对某个适当的整数 $m$ 成立，则有不等式 $\dim(A[X_1, ..., X_k]) \geqslant 2k + 1$。

## 解答

由习题 14，$\dim A[X_1,\ldots,X_m]\ge k+m+1$ 蕴含存在分式域中某组 $t_i$，使 $\dim A[t_1,\ldots,t_m]\ge k+1$。因为维数取整数或无穷，若所有这些环的维数至多 $k$ 则上确界也至多 $k$。对这个整环用习题 11，得到分式域的一个赋值环 $V$，它包含 $A$ 且有长度 $k+1$ 的素链
$$
0\subsetneq\mathfrak q_1\subsetneq\cdots\subsetneq\mathfrak q_{k+1}.
$$
对 $1\le i\le k$ 选 $u_i\in\mathfrak q_{i+1}\setminus\mathfrak q_i$。链收缩到 $A[u_1,\ldots,u_k]$ 仍严格；首项 $\mathfrak q_1$ 的收缩非零，因为其一个非零分式乘以在 $A$ 中的分母即得到非零的 $A$ 元素。故新环维数至少 $k+1$。再由习题 10，把求值核下长度 $k$ 的链接上去，得到 $\dim A[X_1,\ldots,X_k]\ge2k+1$。$k=0$ 时上述选元为空，但首项非零的论证仍给出 $\dim A\ge1$。

---
