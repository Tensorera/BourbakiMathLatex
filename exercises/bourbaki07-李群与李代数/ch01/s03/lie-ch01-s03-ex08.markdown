## 题面

**第 8 题**

令$\mathfrak{g}$为实李代数。多线性形式

$$
(x _ {1}, \dots , x _ {n}) \mapsto \operatorname{Tr} (\operatorname{ad} x _ {1} \circ \operatorname{ad} x _ {2} \circ \dots \circ \operatorname{ad} x _ {n})
$$

在$\mathfrak{g}^n$上是不变的。

## 解答

对 $y\in\mathfrak g$，逐个把 $x_j$ 换成 $[y,x_j]$ 后所得迹的和，正是
$$
\operatorname{Tr}\bigl[\operatorname{ad}y,\operatorname{ad}x_1\cdots\operatorname{ad}x_n\bigr]
$$
，因为伴随是李表示，且取交换子满足 Leibniz 法则。交换子的迹为零，即所需不变性；这里如同 Killing 形式，迹按有限维假设理解。

---
