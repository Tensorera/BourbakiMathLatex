## 题面

**第 1 题**

设 g 是具有基本族 $(x_{1},\ldots,x_{n},\ldots)$ 的自由李代数。记 $g_{n}$ 为由 $x_{1},\ldots,x_{n}$ 生成的 g 的子代数，并记 $b_{n}$ 为 $g_{n}$ 中包含 $x_{n}$ 的最小理想。

**(a)** 证明 $\mathfrak{b}_n$ 是由下列元素生成的 $\mathfrak{g}_n$ 的子模：

$$
\left(\operatorname{ad} \left(x _ {i _ {1}}\right) \circ \dots \circ \operatorname{ad} \left(x _ {i _ {k}}\right)\right) \left(x _ {n}\right),
$$

其中 $k \geqslant 0$，且 $i_h \leqslant n$ 对所有 $h$ 都成立。

**(b)** 证明 $\mathfrak{g}_n = \mathfrak{g}_{n-1} \oplus \mathfrak{b}_n$；从而推出 $\mathfrak{g}$ 是各个 $\mathfrak{b}_n$（ $n \geqslant 1$）的直和。

**(c)** 利用 (a) 和 (b)，证明 K-模 g 由元素 $[x_{i_{1}}, [x_{i_{2}}, \ldots, [x_{i_{k-1}}, x_{i_{k}}] \ldots]]$ 生成，其中 $k \geqslant 0$，且 $i_{h} \leqslant i_{k}$ 对 h < k 成立。

## 解答

**(a)** 所列元素的 $K$-线性张成 $M$ 包含 $x_n$，且在每个 $\operatorname{ad}(x_i)$（$i\le n$）下稳定。保持 $M$ 的伴随算子闭于交换子，故 $M$ 在整个 $\mathfrak g_n$ 的伴随作用下稳定，即为理想。反过来，任何含 $x_n$ 的理想都含所列元素，故 $M=\mathfrak b_n$。

**(b)** 将 $x_n$ 送到零而固定其余生成元，得到从 $\mathfrak g_n$ 到 $\mathfrak g_{n-1}$ 的收缩映射。其核恰为 $\mathfrak b_n$：杀掉由 $x_n$ 生成的理想后，原自由泛性质成为其余生成元的自由泛性质。因此有题中的模直和。每个元素只用有限个生成元，取递增并得到 $\mathfrak g=\bigoplus_{n\ge1}\mathfrak b_n$。

**(c)** 在 (a) 的伴随算子链中，最内一项是 $x_n$，其余指标都不超过 $n$。再由 (b) 对各 $n$ 求和，正得所列的右嵌套括号生成族。单个生成元对应零次伴随算子。

---
