## 题面

**第 19 题**

**(a)** 设 $\mathbf{L}$ 是 $\mathbf{K}$ 上的结合代数。给定 $k$ 个元素 $x_{1},\ldots ,x_{k}$ 属于 $\mathbf{L}$，记：

$$
f _ {k} (x _ {1}, \dots , x _ {k}) = \sum_ {\sigma \in \mathfrak {S}_{k}} x _ {\sigma (1)} \dots x _ {\sigma (k)}.
$$

在代数 $L \otimes_{K} K[T_{1}, \ldots, T_{k}]$ 中，其中 $T_{i}$ 是不定元，$f_{k}(x_{1}, \ldots, x_{k})$ 是 $T_{1} \ldots T_{k}$ 中 $(x_{1}T_{1} + \cdots + x_{k}T_{k})^{k}$ 的系数；它也是下式中 $T_{1} \ldots T_{k}$ 的系数：

$$
\sum_ {j = 0} ^ {k - 1} \left(x _ {1} \mathrm{T} _ {1} + \dots + x _ {k - 1} \mathrm{T} _ {k - 1}\right) ^ {j} x _ {k} \mathrm{T} _ {k} \left(x _ {1} \mathrm{T} _ {1} + \dots + x _ {k - 1} \mathrm{T} _ {k - 1}\right) ^ {k - j - 1}.
$$

给定 $x, y$（它们是 $\mathbf{L}$ 中的两个元素），定义 $g_{i,k-i}(x,y)$ 为 $\mathrm{T}_1^i\mathrm{T}_2^{k - i}$ 中 $(x\mathrm{T}_1 + y\mathrm{T}_2)^k$ 的系数。证明

$$
i! (k - i)! g _ {i, k - i} (x, y) = f _ {k} \left(t _ {1}, \dots , t _ {k}\right)
$$

其中当 $t_h = x$ 时 $h \leqslant i$，当 $t_h = y$ 时 $h \geqslant i + 1$。

**(b)** 若将 L 视为 K 上的李代数，则在 $\mathcal{L}_{\mathrm{K}}(\mathrm{L})$ 中：

$$
(\operatorname{ad} x) ^ {n} = \sum_ {i = 0} ^ {n} (- 1) ^ {n - i} \binom {n} {i} \mathrm{L} _ {x} ^ {i} R _ {x} ^ {n - i},
$$

其中 $\mathbf{L}_x$（分别为 $R_{x}$）是乘法 $y\mapsto xy$（分别为 $y\mapsto yx$）。

推出，若 K 的特征为 p（p 为素数），则：

**(1)**

$$
(\operatorname{ad} x) ^ {p}. y = (\operatorname{ad} x ^ {p}). y\tag{2}
$$

$$
(\operatorname{ad} x) ^ {p - 1}. y = \sum_ {i = 0} ^ {p - 1} x ^ {i} y x ^ {p - 1 - i}.
$$

由 (2) 推出：

$$
f _ {p - 1} (\operatorname{ad} x _ {1}, \dots , \operatorname{ad} x _ {p - 1}). y = f _ {p} (x _ {1}, \dots , x _ {p - 1}, y)
$$

以及：

$$
g _ {i, p - 1 - i} (\mathrm{ad} x, \mathrm{ad} y). y = (p - i) g _ {i, p - i} (x, y).
$$

从而对 L 中任意两个元素 x、y：

$$
(x + y) ^ {p} = x ^ {p} + y ^ {p} + \Lambda_ {p} (x, y)\tag{3}
$$

其中：

$$
\Lambda_ {p} (x, y) = \sum_ {i = 1} ^ {p - 1} (p - i) ^ {- 1} g _ {i, p - 1 - i} (\mathrm{ad} x, \mathrm{ad} y). y
$$

属于由 x 和 y 生成的 L 的李子代数（“Jacobson 公式”）。

## 解答

---
