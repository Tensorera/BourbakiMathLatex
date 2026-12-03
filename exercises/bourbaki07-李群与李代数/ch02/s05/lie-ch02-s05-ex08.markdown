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

---
