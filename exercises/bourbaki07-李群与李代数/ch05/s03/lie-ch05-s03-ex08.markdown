## 题面

**第 8 题**

设 $(a_{ij})$ 是一个有 $n$ 行 $n$ 列的实对称矩阵。

**a)** 置 $s_k = \sum_{i=1}^{n} a_{ik}$。则对所有 $\xi_1, \ldots, \xi_n \in \mathbf{R}$，

$$
\sum_ {i, k} a _ {i k} \xi_ {i} \xi_ {k} = \sum_ {k} s _ {k} \xi_ {k} ^ {2} - \frac {1}{2} \sum_ {i, k} a _ {i k} (\xi_ {i} - \xi_ {k}) ^ {2}.
$$

**b)** 设 $\zeta_1, \ldots, \zeta_n \in \mathbf{R}^*$。置 $\sum_{i} \zeta_i a_{ik} = t_k$。则

$$
\sum_ {i, k} a _ {i k} \xi_ {i} \xi_ {k} = \sum_ {k} \frac {t _ {k} \xi_ {k} ^ {2}}{\zeta_ {k}} - \frac {1}{2} \sum_ {i, k} \zeta_ {i} \zeta_ {k} a _ {i k} \left(\frac {\xi_ {i}}{\zeta_ {i}} - \frac {\xi_ {k}}{\zeta_ {k}}\right) ^ {2}.
$$

（在 $a$ ) 中，把 $\xi_{i}$ 换成 $\frac{\xi_i}{\zeta_i}$，把 $a_{ik}$ 换成 $\zeta_i\zeta_k a_{ik}$。）

**c)** 若存在数 $\zeta_1, \ldots, \zeta_n > 0$ 使得 $\sum_{i} \zeta_i a_{ik} = 0$（$k = 1, 2, \ldots, n$），且 $a_{ij} \leqslant 0$（对 $i \neq j$），则二次型 $\sum_{i,k} a_{ik} \xi_i \xi_k$ 是退化且正的。（利用 b)。）

**d)** 设 $\sum_{i,j} q_{ij} \xi_i \xi_j$ 是 $\mathbf{R}^n$ 上一个二次型，满足 $q_{ij} \leqslant 0$（对 $i \neq j$）。假设不存在分割 $\mathrm{I} \cup \mathrm{J}$（$\{1,2,\ldots,n\}$ 的分割）使得 $q_{ij} = 0$（对 $i \in \mathrm{I}, j \in \mathrm{J}$）。则该二次型非退化且正当且仅当存在 $\zeta_1 > 0, \ldots, \zeta_n > 0$ 使得 $\sum_{j} \zeta_i q_{ik} = 0 (k = 1, \ldots, n)$。

## 解答

a) 展开 \((\xi_i-\xi_k)^2\)。由矩阵对称，两类平方项的总和均为 \(\sum_k s_k\xi_k^2\)，恰与所给项相消，留下交叉项 \(\sum_{ik}a_{ik}\xi_i\xi_k\)。

b) 在 a) 中把变量换为 \(\xi_i/\zeta_i\)，矩阵元换为 \(\zeta_i\zeta_k a_{ik}\)。新列和为 \(\zeta_k t_k\)，即得公式。

c) 此时第一项为零，其余每项非负（对角项为零、非对角系数非正），故型正半定。非零向量 \(\zeta\) 的型值为零，故退化。

d) 英文印本同样把“退化”印成了“非退化”。按对称代表 \(Q=(q_{ij})\) 理解，正向量 \(Q\zeta=0\) 本身就说明 \(Q\) 奇异，例如 \(\begin{pmatrix}1&-1\\-1&1\end{pmatrix}\)。反之，若 \(Q\) 正半定且退化，按习题 7 a) 的取绝对值和连通性论证，有 \(\zeta>0\) 在核中。因此题面的右条件等价于“退化且正半定”。

相应的正定判据是存在 \(\zeta>0\) 使 \(Q\zeta>0\)。其充分性直接由 b) 得到。若 \(Q\) 正定，\(\tfrac12x^\top Qx-\sum_i x_i\) 有唯一极小点，满足 \(Qx=\boldsymbol1\)。逐坐标取绝对值只能使此函数减少，故唯一性给出 \(x\ge0\)。若 \(x_i=0\)，则因非对角元非正有 \((Qx)_i\le0\)，矛盾，所以 \(x>0\)。

---
