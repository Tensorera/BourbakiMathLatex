## 题面

设 A 是一个环，E 是一个右 A-模，F 是一个左 A-模。设 f 是定义在所有有限序列的集合 S 上的一个函数

$$
((x _ {1}, y _ {1}), (x _ {2}, y _ {2}), \dots , (x _ {n}, y _ {n})) \quad (n \text {   arbitrary })
$$

由 $\mathbf{E} \times \mathbf{F}$ 的元素组成、取值于一个集合 $\mathbf{G}$ ，并且满足：

$$
f ((x _ {1}, y _ {1}), \dots , (x _ {n}, y _ {n})) = f ((x _ {\sigma (1)}, y _ {\sigma (1)}), \dots , (x _ {\sigma (n)}, y _ {\sigma (n)}))\tag{1}
$$

对于每个置换 $\sigma \in \mathfrak{S}_n$ ；

$$
\begin{array}{r l} f \left(\left(x _ {1} + x _ {1} ^ {\prime}, y _ {1}\right), \left(x _ {2}, y _ {2}\right), \dots , \left(x _ {n}, y _ {n}\right)\right) & = f \left(\left(x _ {1}, y _ {1}\right), \left(x _ {1} ^ {\prime}, y _ {1}\right), \left(x _ {2}, y _ {2}\right), \dots , \left(x _ {n}, y _ {n}\right)\right); \end{array} \tag {2}
$$

$$
f ((x _ {1}, y _ {1} + y _ {1} ^ {\prime}), (x _ {2}, y _ {2}), \dots , (x _ {n}, y _ {n})) = f ((x _ {1}, y _ {1}), (x _ {1}, y _ {1} ^ {\prime}), (x _ {2}, y _ {2}), \dots , (x _ {n}, y _ {n}));\tag{3}
$$

$$
f ((x _ {1} \lambda , y _ {1}), \dots , (x _ {n}, y _ {n})) = f ((x _ {1}, \lambda y _ {1}), \dots , (x _ {n}, y _ {n}))\tag{4}
$$

对所有 $\lambda \in \mathbf{A}$ 成立。

证明存在且仅存在一个映射 $g$ （从 $\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F}$ 到 $\mathbf{G}$ 中的），使得 $f((x_1, y_1), \ldots, (x_n, y_n)) = g\left(\sum_{i=1}^{n} x_i \otimes y_i\right)$ 。（注意，如果

$$
\sum_ {i} x _ {i} \otimes y _ {i} = \sum_ {j} x _ {j} ^ {\prime} \otimes y _ {j} ^ {\prime},
$$

差 $\sum_{i}(x_i, y_i) - \sum_j(x'_j, y'_j)$ 在 $\mathbf{Z}$ -模 $\mathbf{Z}^{(\mathbf{E} \times \mathbf{F})}$ 中是第 1 号中 (2) 型元素的整系数线性组合。）

## 解答

若“所有有限序列”包含空序列，题面条件缺少对其取值的限制。取 $G=\{0,1\}$，令 $f$ 在空序列上取 $0$，在非空序列上取 $1$。四条关系均保持非空性，而空序列和单项序列 $((0,0))$ 的张量和都为零，故不存在 $g$。

若只考虑非空序列，或者补上 $f(\varnothing)=f((0,0))$，则结论成立。对非空序列取由四条关系及其在任意上下文中的应用生成的等价关系。等价类在连接下形成交换半群。借 (4) 中的 $\lambda=0$，任意 $(0,y)$ 和 $(x,0)$ 都与 $(0,0)$ 等价。借 (2)，将任一项 $(x,y)$ 拆为 $(x,y),(0,y)$，可见 $(0,0)$ 的类是单位元。并且 $(x,y)$ 与 $(-x,y)$ 之和经合并为 $(0,y)$，故此半群为阿贝尔群。它的生成元为各 $(x,y)$，所加关系恰是双加性与平衡关系，故与 $E\otimes_A F$ 典范同构。也可直接应用张量积的泛性质将 $x\otimes y$ 送到 $(x,y)$ 的类，得到求和映射的逆。$f$ 在每条关系下都不变，故下降为此商群到集合 $G$ 的映射。张量和遍历全张量积，故 $g$ 唯一。补上空序列条件时，它所得值与零元代表的值也一致。

---
