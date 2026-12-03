## 题面

**第 7 题** ¶

a) 令 l 为整数 ≥ 1，且 n ∈ N。证明存在唯一的递减整数序列：$a_{l,l}(n) \geqslant a_{l,l-1}(n) \geqslant \cdots \geqslant a_{l,1}(n) \geqslant 0$，使得

$$
n = \sum_ {i = 1} ^ {l} \binom {a _ {l, i} (n) + i - 1} {i}.
$$

证明 $n \leqslant m$，当且仅当按照字典序，$(a_{l,l}(n), a_{l,l-1}(n), ..., a_{l,1}(n))$ 小于或等于 $(a_{l,l}(m), ..., a_{l,1}(m))$。

置

$$
\partial_ {l} (n) = \sum_ {i = 1} ^ {l} \binom {a _ {l, i} (n) + i} {i + 1},
$$

并且当 $l \geqslant 2$ 时，记 $\partial_l^*(n)$ 为最小整数 $p$，使得 $\partial_{l-1}(p) \geqslant n$。

求 $a_{l+1,i}(\partial_l(n)), a_{l-1,i}(\partial_l^*(n))$ 关于 $a_{l,i}(n)$ 的表达式。

**b)** 若映射 H:N → N 满足

$$
\left\{ \begin{array}{l l} \mathrm{H} (0) = 1, \\ \mathrm{H} (l + 1) \leqslant \partial_ {l} (\mathrm{H} (l)) & \text {for all} \quad l \geqslant 1. \end{array} \right.
$$

证明这等价于

$$
\left\{ \begin{array}{l} \mathrm{H} (0) = 1, \\ \partial_ {l} ^ {*} \mathrm{H} (l) \leqslant \mathrm{H} (l - 1) \quad \text {for all} \quad l \geqslant 2. \end{array} \right.
$$

令 H : N → N 为 Macaulay 函数。证明只可能有两种情形：α) 存在 r ∈ N，使得对所有 j ≥ r 都有 H(j) = 0。

β) 存在 $r \in \mathbf{N}$ 和一个有限的整数序列

$$
b _ {0} \geqslant b _ {1} \geqslant \dots \geqslant b _ {r} \geqslant 0
$$

使得对于所有 $j \geqslant r$，都有

$$
(*) \quad \mathrm{H} (j) = \sum_ {n = 0} ^ {r} \binom {b _ {n} - n + j} {b _ {n}}.
$$

证明 $r$ 和序列 $b_0 \geqslant b_1 \geqslant \cdots \geqslant b_r \geqslant 0$ 由函数 $H$ 唯一确定。置 $d(H) = 0$ 于情形 $\alpha$，置 $d(H) = b_0 + 1$ 于情形 $\beta$，于是 $d(H) - 1$ 是关于变量 $j$ 的多项式 (*) 的次数。令 $a(H) \frac{j^{d(H)-1}}{(d(H) - 1)!}$ 为多项式 (*) 的最高次项。证明 $a(H)$ 是整数 $> 0$。

证明：一个关于变量 $j$、系数属于 $\mathbf{Q}$ 的多项式，若在整数上取整数值且对足够大的 $j$ 严格为正，则不一定具有形式 (*)。

**c)** 令 H: N → N 为 Macaulay 函数。置

$$
\mathrm{S} _ {\mathrm{H}} (\mathrm{T}) = \sum_ {n = 0} ^ {\infty} \mathrm{H} (n) \mathrm{T} ^ {n},
$$

从而 $S_{H}(T) \in Z[[T]]$。证明 $S_{H}(T) \in Z[T]$，或者存在一个有限的整数序列

$$
c _ {0} \geqslant c _ {1} \geqslant \dots \geqslant c _ {r} > 0
$$

该序列由 H 唯一确定，并存在多项式 $P \in Z[T]$，使得

$$
(* *) \mathrm{S} _ {\mathrm{H}} (\mathrm{T}) = \sum_ {n = 0} ^ {r} \frac {\mathrm{T} ^ {n}}{(1 - \mathrm{T}) ^ {c _ {n}}} + \mathrm{P}.
$$

证明 $c_0 = d(\mathbf{H})$，且 $a(\mathbf{H})$ 是整数 $c_i$ 的个数，其中 $c_i = d(\mathbf{H})$。

有理分式 $\sum_{n=0}^{r}\frac{T^n}{(1-T)^{c_n}}$ 称为 $H$ 的渐近展开。令 $A_1, ..., A_d$ 为整数，满足 $A_d \neq 0$，使得有理分式

$$
\sum_ {n = 1} ^ {d} \frac {\mathrm{A} _ {n}}{(1 - \mathrm{T}) ^ {n}} - \mathrm{S} _ {\mathrm{H}} (\mathrm{T})
$$

是多项式。证明序列 $(\mathrm{A}_{n})_{1\leq n\leq d}$ 由 $H$ 的渐近展开唯一确定，并且唯一决定 H 的渐近展开。特别地，有 $d=d(\mathrm{H})$，$\mathrm{A}_{d}=a(\mathrm{H})$。更详细地考察 $d(\mathrm{H})=2$ 的情形。

**d)** 令 $\mathbf{H}:\mathbf{N}\to\mathbf{N}$ 为 Macaulay 函数。证明以下条件等价：

**(i)** $\partial_l^*\mathrm{H}(l) = \mathrm{H}(l - 1)$ 对每个 $l\geqslant 2$

**(ii)** H 是具有与 H 相同渐近展开的最小 Macaulay 函数。

这样的 Macaulay 函数称为极值的。令 $c_{0} \geqslant c_{1} \geqslant \cdots \geqslant c_{r} > 0$ 为整数序列。证明存在唯一一个渐近展开为 $\sum_{n=0}^{r} \frac{\mathrm{T}^{n}}{(1 - \mathrm{T})^{c_{n}}}$ 的极值 Macaulay 函数。证明若 H 是极值 Macaulay 函数，则 $\mathrm{H}(1) = d(\mathrm{H})$ 或 $\mathrm{H}(1) = d(\mathrm{H}) + 1$。由此推出对于每个 Macaulay 函数 H，都有 $\mathrm{H}(1) \geqslant d(\mathrm{H})$。

**e)** 令 H: N → N 为 Macaulay 函数。证明以下性质等价：

**(i)** 有 $\mathrm{S_H(T)} = \frac{1}{(1 - T)^{d(H)}}$

**(ii)** $\mathbf{H}(1) = d(\mathbf{H})$

**(iii)** $\partial_{l}\mathbf{H}(l) = \mathbf{H}(l + 1)$ 对每个 $l\geqslant 1$

特别地，任何满足 $\mathrm{H}(1)=d(\mathrm{H})$ 的函数都是极值的。

## 解答

---
