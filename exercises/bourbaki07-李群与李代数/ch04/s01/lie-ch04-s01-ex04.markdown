## 题面

**第 4 题**

设 $n$ 为一个整数 $\geqslant 2$。对于任意整数 $i$ 满足 $1 \leqslant i \leqslant n - 1$，以 $s_i$ 表示 $i$ 与 $i + 1$ 在集合 $\{1, 2, \ldots, n\}$ 中的换位，以 $H_i$ 表示 $w \in \mathfrak{S}_n$ 且满足 $w^{-1}(i) < w^{-1}(i + 1)$ 的 w 的集合；置 $S = \{s_1, \ldots, s_{n-1}\}$。证明 $(\mathfrak{S}_n, S)$ 是 Coxeter 系统，并且 $H_i$ 是 $w \in \mathfrak{S}_n$ 中满足 $l(w) < l(s_i w)$ 的那些 w 的集合（使用第 7 项命题 6）。

## 解答

相邻换位生成 $\mathfrak S_n$。置 $P_{s_i}=H_i$；恒等元在其中，左乘 $s_i$ 恰好交换 $i,i+1$ 的相对位置，故 $H_i$ 与 $s_iH_i$ 不交。若 $w\in H_i$ 而 $ws_j\notin H_i$，右乘 $s_j$ 只交换排列字中的相邻位置 $j,j+1$，所以被交换的两个值必为 $i,i+1$。这给出 $s_iw=ws_j$。第 7 项命题 6 适用，得到 Coxeter 性质和所求长度判别。

---
