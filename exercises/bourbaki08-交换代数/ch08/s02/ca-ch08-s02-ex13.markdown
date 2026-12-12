## 题面

**第 13 题** ¶

令 A 为整环，K 为其分式域。对于每个整数 $k \geqslant 0$，以下性质等价：

**(i)** K 中包含 A 的每个子环的维数都 $\leqslant k$。

**(ii)** K 中包含 A 的每个赋值环的维数都 $\leqslant k$。

**(iii)** 对于任意 $k$ 个元素 $t_1, \ldots, t_k$（均取自 $\mathbf{K}$），都有 $\dim(A[t_1, \ldots, t_k]) \leqslant k$。

**(iv)** 有 $\dim(A[X_1, ..., X_m]) \leqslant k + m$，对每个整数 $m \geqslant 0$ 都成立。

## 解答

(i) 推出 (ii) 直接。若成立 (ii)，任取 $A\subseteq B\subseteq K$。$B$ 的分式域仍为 $K$，由习题 11，$B$ 中任一有限素链可在某个包含 $B$ 的 $K$ 的赋值环中实现。该赋值环也包含 $A$，故链长至多 $k$，得到 (i)。(i) 也直接推出 (iii)。

反向设 (iii) 成立。若有包含 $A$ 的赋值环 $V\subseteq K$ 有素链
$$
0\subsetneq\mathfrak q_1\subsetneq\cdots\subsetneq\mathfrak q_{k+1},
$$
选 $t_i\in\mathfrak q_{i+1}\setminus\mathfrak q_i$ 对 $1\le i\le k$。链在 $A[t_1,\ldots,t_k]$ 中的收缩仍严格。第一个非零项也保留，因为对 $0\ne x\in\mathfrak q_1$ 写 $x=a/b$，其中 $a,b\in A$，便有 $0\ne a=bx\in\mathfrak q_1\cap A$。这与 (iii) 矛盾，故 (ii) 成立。

若 (i) 成立，则任意 $m$ 元组生成的环 $A[t_1,\ldots,t_m]$ 维数至多 $k$。由下一题的多项式维数公式，有 $\dim A[X_1,\ldots,X_m]\le k+m$，即 (iv)。若 (iv) 成立，则对 $m=k$ 用习题 10(b)，得到 (iii)。当 $k=0$ 时，(iii) 就是 $\dim A=0$；(iv) 在 $m=1$ 处同样推出这一点，因为把 $A$ 的素链扩张到 $A[X]$ 后，可以再接上末素理想加 $(X)$ 的一步。因而零维情形也包括在内。

---
