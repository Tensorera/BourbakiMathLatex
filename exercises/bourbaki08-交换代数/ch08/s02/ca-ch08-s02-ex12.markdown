## 题面

**第 12 题**

**a)** 令 A 和 K 如上，令 B 为包含 A 且整于 A 的整环，令 L 为 B 的分式域。令 $k \geqslant 0$ 为整数。若对 L 中元素的每个 $m$-元组 $(t_1, \ldots, t_m)$ 都有 $\dim(A[t_1, \ldots, t_m]) \leqslant k$，则对 L 中元素的每个 $m$-元组 $(u_1, \ldots, u_m)$ 都有 $\dim(B[u_1, \ldots, u_m]) \geqslant k$。b) 令 p 为 A 的素理想。证明：若对 K 中元素的所有 $m$-元组 $(t_1, \ldots, t_m)$ 都有 $\dim(A[t_1, \ldots, t_m]) \leqslant k$，则对 A/p 的分式域中的所有 $m$-元组 $(s_1, \ldots, s_m)$，都有不等式 $\dim((A/p)[s_1, \ldots, s_m]) \leqslant k - \text{ht}(p)$。

## 解答

**(a)** 题面结论方向反了。对任意 $u_i\in L$，环 $B[u_1,\ldots,u_m]$ 整于 $A[u_1,\ldots,u_m]$，因为只加入了 $B$ 中那些已经整于 $A$ 的元素。由升链和不可比较性，两环维数相同，故结论是 $\dim B[u_1,\ldots,u_m]\le k$。原来的 $\ge k$ 有反例：取 $A=B=L$ 为域，$k=1$，所有环的维数都是零。

**(b)** 写 $s_i=\bar a_i/\bar b_i$，其中 $a_i,b_i\in A$、$b_i\notin\mathfrak p$，取 $t_i=a_i/b_i\in A_{\mathfrak p}$。$D=A[t_1,\ldots,t_m]\subseteq A_{\mathfrak p}$ 沿剩余映射的像为 $(A/\mathfrak p)[s_1,\ldots,s_m]$，核为 $\mathfrak q=\mathfrak pA_{\mathfrak p}\cap D$。倒置 $A\setminus\mathfrak p$ 后 $D$ 变为 $A_{\mathfrak p}$，且 $\mathfrak q$ 以下的素链保持，因此 $\operatorname{ht}_D(\mathfrak q)=\operatorname{ht}_A(\mathfrak p)$。将 $\mathfrak q$ 以下的链与商环中的链相接，得到
$$
\operatorname{ht}(\mathfrak p)+\dim((A/\mathfrak p)[s_1,\ldots,s_m])
\le\dim D\le k.
$$
这也说明题设成立时 $\operatorname{ht}(\mathfrak p)$ 是有限数。

---
