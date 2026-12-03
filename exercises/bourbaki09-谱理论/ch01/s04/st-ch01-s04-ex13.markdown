## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 $n\in \mathbf{N}$

**a)** $C^{n}$ 的子集 V 是多项式凸的，充要条件是：对每个 $x \in C^{n} - V$，存在整函数 $f: C^{n} \to C$ 使得

$$
| f (x) | > \sup _ {y \in V} | f (y) |.
$$

**b)** 设 $K \subset R^{n}$ 为紧集。则 K 在 $C^{n}$ 中是多项式凸的。

**c)** 设 V 为 $C^{n}$ 的一个多项式凸紧子集，$f \in \mathcal{O}(V)$。则 f 的图象在 $C^{n+1}$ 中是多项式凸的。（利用 Oka–Weil 定理。）

## 解答

**a)** 多项式凸性本身就提供分离多项式，故正向对任意 $V$ 成立。反向需要 $V$ 有界。此时整个函数的 Taylor 多项式在包含 $\overline V\cup\{x\}$ 的紧多圆盘上一致逼近，故严格分离整函数也由某个多项式实现。因此反向对有界 $V$ 成立。印本对任意集合的反向不成立，例如取 $V=\mathbb Z\subset\mathbb C$；$\sin(\pi z)$ 分离每个外点，但所有非常数多项式在 $\mathbb Z$ 上无界，故该集合的多项式凸包是整个 $\mathbb C$。

**b)** 若 $x\notin\mathbb R^n$，选其虚部非零的第 $j$ 个坐标，使 $\exp(i c z_j)$ 在 $x$ 的模严格大于 $1$，其中 $c$ 选适当实数符号；它在 $\mathbb R^n$ 上模为 $1$。若 $x\in\mathbb R^n\setminus K$，用 $\exp(-\sum_j(z_j-x_j)^2)$，其在 $x$ 的值为 $1$，而在 $K$ 上模至多 $\exp(-\operatorname{dist}(x,K)^2)<1$。由 a) 的有界版本知 $K$ 多项式凸。

**c)** 若 $(z,w)$ 基坐标 $z\notin V$，只用 $z$ 的分离多项式。若 $z\in V$ 但 $w\ne f(z)$，令 $d=|w-f(z)|>0$。由 Oka–Weil 定理，取多项式 $p$ 使 $\sup_V|p-f|<d/3$。则多项式 $(\zeta,\eta)\mapsto\eta-p(\zeta)$ 在图上模小于 $d/3$，在待分离点处模大于 $2d/3$。两种情形覆盖图外所有点，故图多项式凸。

---
