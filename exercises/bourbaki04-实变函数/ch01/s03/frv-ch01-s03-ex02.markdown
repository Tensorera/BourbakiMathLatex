## 题面

采用 I, p.~28 的命题 2 的记号，假设关系 $[\mathbf{a}.\mathbf{y}] = 0$（对一切 $\mathbf{y} \in \mathrm{F}$）蕴涵 E 中的 $\mathbf{a} = 0$。在这些条件下，若 $\mathbf{g}_i$（$0 \leqslant i \leqslant n$）是 $n + 1$ 个取值于 E 的向量函数，定义在 R 的区间 I 上，并且对每个取值于 F、在 I 上 n 次可导的向量函数 f 都恒有

$$
[ \mathbf {g} _ {0}. \mathbf {f} ] + [ \mathbf {g} _ {1}. \mathbf {f} ^ {\prime} ] + \dots + [ \mathbf {g} _ {n}. \mathbf {f} ^ {(n)} ] = 0
$$

则诸函数 $g_{i}$ 恒为零。

## 解答

固定 $x_0\in I$、$0\le k\le n$ 和任意 $y\in F$，把 $f(t)=(t-x_0)^k y/k!$ 代入恒等式。在 $x_0$ 处，只有第 $k$ 阶导数非零，等于 $y$。因此 $[g_k(x_0).y]=0$ 对任意 $y$ 成立，非退化性给出 $g_k(x_0)=0$。点和阶数任意，故每个函数恒为零。

---
