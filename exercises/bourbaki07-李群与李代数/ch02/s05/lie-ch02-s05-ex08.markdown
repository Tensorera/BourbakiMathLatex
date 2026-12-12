## 题面

**第 8 题** ¶

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

设 K = Z 且 X 有限。对每个整数 $k \geqslant 0$，令 $(e_{k,\alpha})$ 表示 $A_k(X)$ 的一组基。

**(a)** 令 $(w_{n})_{n\in \mathbf{N}}$ 是 F 中元素的一个序列。令 $w_{k,\alpha}(n)$ 为 $e_{k,\alpha}$ 的系数；该系数取自 $g(w_{n})\in \hat{\mathrm{A}} (\mathrm{X})$ 中次数为 $k$ 的项。则：

$$
g (w _ {n}) = \sum_ {k, \alpha} w _ {k, \alpha} (n) e _ {k, \alpha} \quad \text { for   all } n \in \mathbf {Z}.
$$

序列 $(w_{n})$ 称为典型的，如果对每个有序对 $(k,\alpha)$，函数 $w_{k,\alpha}\colon n\mapsto w_{k,\alpha}(n)$ 是次数 $\leqslant k$ 的二项式多项式，参见~习题 4。此条件与基 $(e_{k,\alpha})$ 的选择无关。证明它等价于存在一个序列 $(a_{k})_{k\in \mathbf{N}}$，其元素属于 $\hat{\mathbf{A}}_{\mathbf{q}}(\mathbf{X})$，使得 $\omega (a_k)\geqslant k$ 对所有 $k$ 都成立，并且

$$
g (w _ {n}) = \sum_ {k = 0} ^ {\infty} n ^ {k} a _ {k} \quad \text { for   all } n \in \mathbf {Z}.
$$

**(b)** 证明若 $(w_{n})$ 和 $(w_{n}^{\prime})$ 是两个典型序列，则 $(w_{n}^{-1})$ 和 $(w_{n}w_{n}^{\prime})$ 也都是典型序列。

**(c)** 令 $w$ 是 $\mathbf{C}^k\mathbf{F}$ 中的元素，其中 $k \geqslant 1$，令 $f$ 是次数 $\leqslant k$ 的二项式多项式。证明 $(w^{f(n)})$ 是典型序列。特别地，若 $z \in \mathbf{F}$，则幂序列 $(z^n)$ 是 $z$ 的典型幂序列。

**(d)** 令 $(w_{n})$ 是 F 中元素的一个序列。证明 $(w_{n})$ 是典型的，当且仅当存在 F 中的 $y_{0}, y_{1}, \ldots, y_{n}, \ldots$，满足 $y_{i} \in \mathbf{C}^{i}\mathbf{F}$ 对所有 $i \geqslant 1$ 都成立，并且

$$
w _ {n} \equiv y _ {0} y _ {1} ^ {n} \dots y _ {k} ^ {\binom {n} {k}} \mod \mathrm{C} ^ {k + 1} \mathrm{F}
$$

对所有 $n \in \mathbf{Z}$ 和所有 $k \geqslant 1$ 均成立。（确定 $y_{i}$：由 $(w_{n})$ 依次令 $n = 0, 1, \ldots$。例如 $w_{0} = y_{0}, w_{1} = y_{0}y_{1}, \ldots$。）

**(e)** 令 H 是相对于 X 的 Hall 集，$(w_{n})$ 是 F 中元素的一个序列。令 $(\alpha(m,n))_{m\in\mathbb{H},n\in\mathbf{Z}}$ 为满足下式的整数族：

$$
w _ {n} \equiv \prod_ {m \in \mathrm{H}} \phi (m) ^ {\alpha (m, n)} \mod \mathrm{C} ^ {c} \mathrm{F}
$$

对所有 $n \in \mathbf{Z}$ 和所有 $c \geqslant 1$ 均成立（参见~第 4 号的注）。证明 $(w_n)$ 是典型的，当且仅当对所有 $m \in \mathbf{H}$，函数 $n \mapsto \alpha(m, n)$ 是次数 $\leqslant l(m)$ 的二项式多项式，其中 $l(m)$ 是 $m$ 的长度。†

**(f)** 序列 $(w_{n})$ 称为 1-典型，如果相应的函数 $w_{k,\alpha}$ 是次数 $\leqslant k - 1$ 的二项式多项式。证明若 $(w_{n})$ 是 1-典型的，则存在 $y_{i} \in \mathbf{C}^{i + 1}\mathbf{F}$（$i = 0, 1, \ldots$），使得

$$
w _ {n} \equiv y _ {0} y _ {1} ^ {n} \dots y _ {k} ^ {\binom {n} {k}} \mod \mathrm{C} ^ {k + 1} \mathrm{F}
$$

对所有 $n \in Z$ 和所有 $k \geqslant 1$ 均成立。

## 解答

**(a)** 每个次数分量的换基矩阵是整数可逆矩阵，故所给判准独立于基。若典型，按普通有理单项式基展开各系数多项式，把所有 $n^j$ 的系数集合成 $a_j\in\widehat A_\mathbb Q$。次数小于 $j$ 的齐次分量不会贡献，故 $\omega(a_j)\ge j$，且得到所给表示。反过来，该表示使每个次数 $k$ 的系数是次数至多 $k$ 的有理多项式。它在整数上的值原是整系数，故由第 4 题为二项式多项式。序列和判准都在 $n\in\mathbb Z$ 上理解。

**(b)** 对乘积，每个次数 $k$ 的分量由次数 $i,j$ 且 $i+j=k$ 的有限卷积给出，其各多项式次数至多 $i+j$。对逆元使用 $(1+u)^{-1}=\sum_{j\ge0}(-u)^j$，$u=g(w_n)-1$；固定齐次次数时只有有限项，同一估计适用。产出的整值来自群元素本身。

**(c)** 写 $g(w)=1+u$，$\omega(u)\ge k$。二项式展开 $g(w^{f(n)})=\sum_{j\ge0}\binom{f(n)}j u^j$，其中系数多项式的次数至多 $kj$，而 $u^j$ 的阶至少为 $kj$。逐阶得到典型性。$k=1,f(n)=n$ 给出特例。

**(d)** 令 $y_0=w_0$。已选 $y_0,\ldots,y_{k-1}$ 时，记其二项幂乘积为 $P_{k-1}(n)$，设它在整数 $0,\ldots,k-1$ 与 $w_n$ 精确相等，且对所有 $n$ 有 $P_{k-1}(n)^{-1}w_n\in C^kF$。起始 $k=1$ 直接成立。设 $y_k=P_{k-1}(k)^{-1}w_k\in C^kF$。$P_k(n)=P_{k-1}(n)y_k^{\binom nk}$ 在 $0,\ldots,k$ 精确匹配。由 (b)、(c)，新余项是典型序列，且仍在 $C^kF$。其次数 $k$ 的系数多项式次数至多 $k$，在 $0,\ldots,k$ 共 $k+1$ 点为零，所以恒零。由 Magnus 滤过与下中心列相同（本节定理 2），新余项在 $C^{k+1}F$，完成归纳。反之，若有所给的同余，则用由 (c) 得到的有限典型乘积读出任意固定次数的系数，故原序列典型。

**(e)** 按 Hall 长度逐级收集。先处理长度一的 Hall 指数，它们就是 Magnus 的一次首部坐标。一般地，除去已经构造的长度 $<k$ 的乘积，所得余项是典型序列，因为这些幂各满足 (c)。它在 $C^k/C^{k+1}$ 的坐标，就是其 Magnus 次数 $k$ 首部在长度 $k$ 的 Hall 基下的坐标。因此这些坐标是次数至多 $k$ 的二项式多项式：从 $A_k$ 到 $L^k$ 的 Hall 坐标可用 PBW 的整数线性坐标提取。反向，若这些指数都满足判准，则逐阶截断的 Hall 乘积由 (b)、(c) 为典型，从其读出所有固定阶的坐标即得结论。由于 $X$ 有限，每一长度的 Hall 集有限，所用乘积均有意义。

**(f)** 次数零的系数恒为 $1$，这里的降一次判准只针对正次数。该判准也对乘积和逆保持：任何非平凡卷积项至少有一个正次数因子，故多项式次数至少比总次数少一。若 $y\in C^{k+1}$ 且指数多项式次数至多 $k$，(c) 的估计立即给出降一次判准。现同 (d) 取 $y_0=w_0\in C^1F$，并逐次令 $y_k=P_{k-1}(k)^{-1}w_k$。归纳时旧余项在 $C^{k+1}F$，故 $y_k$ 也在该处。新余项的次数 $k+1$ 系数多项式次数至多 $k$，且在 $0,\ldots,k$ 为零，遂恒零，进入 $C^{k+2}F$。起始 $k=0$ 同理，次数一系数为常数，除去 $w_0$ 后即为零。因此实际得到模 $C^{k+2}F$ 的同余，蕴含题给的较弱形式。

---
