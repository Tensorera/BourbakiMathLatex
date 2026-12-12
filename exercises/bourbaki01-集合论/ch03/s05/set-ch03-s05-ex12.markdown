## 题面

(a) 让 $p$ 和 $q$ 是两个整数 $\geqslant 1$ ，让 $n = 2p + q$ ，让 $E$ 为具有 $n$ 个元素的集合，并令 $N = \binom{n}{p} = \binom{n}{p + q}$ . 设 $(X_i)_{1 \leqslant i \leqslant N}$ （相应地， $(Y_i)_{1 \leqslant i \leqslant N}$ ）是 $E$ 的按某种顺序排列的、具有 $p$ （相应地， $p + q$ ）个元素的所有子集的序列。证明存在一个双射 $\varphi$ （[1, N] 到自身的双射），使得 $X_{\varphi(i)} \subset Y_i$ 对于所有 $i$ 。（方法类似于第4节练习6的方法：注意对每个 $r \leqslant N$ ，集合 $Y_j$ （至少包含 $X_1, \ldots, X_r$ 之一）的个数是 $\geqslant r$ .)

(b) 让 $h, k$ 是两个整数 $\geqslant 1$ ，让 $n$ 是一个整数，使得 $2h + k < n$ ，让 $\mathbf{E}$ 为具有 $n$ 个元素的集合，并令 $(\mathbf{X}_i)_{1 \leqslant i \leqslant r}$ 是 $\mathbf{E}$ 的不同子集的一个序列，每个子集都有 $h$ 个元素。证明存在不同子集的一个序列 $(\mathbf{Y}_j)_{1 \leqslant j \leqslant r+1}$ （$\mathbf{E}$ 的子集），每个子集都有 $h + k$ 个元素，使得每个 $\mathbf{Y}_j$ 至少包含一个 $\mathbf{X}_i$ ，且每个 $\mathbf{X}_i$ 包含于至少一个 $\mathbf{Y}_j$ （通过对 $n$ 进行归纳，利用（a）。）

## 解答

**(a)** 在 $p$ 元和 $(p+q)$ 元子集之间用包含关系画二分图。每个左点的度为 $\binom{p+q}{q}$，每个右点的度为 $\binom{p+q}{p}$，两者相等。给定 $r$ 个左点，计算从它们发出的边，可知其邻点至少 $r$ 个。由 §4 第 6 题 (b) 有覆盖左边的匹配；两边都是 $N$ 个点，匹配覆盖右边，读成指标上的双射即为 $\varphi$。

**(b)** 每个 $h$ 元左点的度为 $D=\binom{n-h}{k}$，每个 $(h+k)$ 元右点的度为 $d=\binom{h+k}{h}$。因为 $n-h>h+k$ 且 $k\ge1$，有 $D>d$。故任意非空的 $s$ 个左点的右邻集至少 $sD/d>s$，按整数计至少 $s+1$。对给定 $r$ 个 $X_i$，先由 Hall 条件给它们各配一个互异的超集，再从总邻集中取一个未用的超集。得到要求的 $r+1$ 个 $Y_j$。这里 $r\ge1$；否则要求一个右点含至少一个已有左点无法满足。

---
