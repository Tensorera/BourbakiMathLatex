## 题面

**第 3 题**

在习题 2 至 5 中，假设（交换）拓扑环都是线性拓扑化的。若 A 与 B 是两个拓扑环，且 B 是 A-代数，则当定义代数结构的从 A 到 B 的同态为连续时，称 B 是拓扑 A-代数。

设 $k$ 是域，A 是交换 $k$-代数。对每个整数 $i \geqslant 1$，置 $\mathbf{B}_i = \underbrace{\mathbf{A} \otimes_k \mathbf{A} \otimes_k \cdots \otimes_k \mathbf{A}}_{i \text{ 项}}$，并给 $\mathbf{B}_i$ 赋以让

A 作用在第一个分量上所得到的 A-代数结构。置 $C_{1} = B_{2}$，$C_{2} = B_{3}$，$C_{3} = B_{4} \oplus B_{3}$，并用公式定义 A-线性映射 $d_{2}:C_{2} \to C_{1}$ 与 $d_{3}:C_{3} \to C_{2}$

$$
d _ {3} ((1 \otimes x \otimes y \otimes z, 1 \otimes \alpha \otimes \beta)) = x \otimes y \otimes z - 1 \otimes x y \otimes z + 1 \otimes x \otimes y z - z \otimes x \otimes y + 1 \otimes \alpha \otimes \beta - 1 \otimes \beta \otimes \alpha,
$$

$$
d _ {2} (1 \otimes \alpha \otimes \beta) = \alpha \otimes \beta - 1 \otimes \alpha \beta + \beta \otimes \alpha ,
$$

对 A 的元素 $x, y, z, \alpha, \beta$ 的任意选择，这样就得到一个 A-模的复形

$$
\mathrm{C} _ {k} (\mathrm{A}): \mathrm{C} _ {3} \xrightarrow {d _ {3}} \mathrm{C} _ {2} \xrightarrow {d _ {2}} \mathrm{C} _ {1}.
$$

若 N 是 A-模，则称 $k$-双线性映射 $f: \mathbf{A} \times \mathbf{A} \to \mathbf{N}$ 为 2-上闭链，如果有恒等式 $xf(y, z) - f(xy, z) + f(x, yz) - zf(x, y) = 0$（对 A 中的 $x, y, z$）；称它是对称的，如果有 $f(x, y) = f(y, x)$（对每个偶 $(x, y) \in \mathbf{A} \times \mathbf{A}$）。

**a)** 下列条件等价：

**(i)** 复形 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{C}_k(\mathbf{A}), \mathbf{N})$ 对每个 A-模 $\mathbf{N}$ 都是零调的；

**(ii)** 对每个 A-模 N，每个对称 2-上闭链 $f:A\times A\to\mathbf{N}$ 都是 1-上边缘，即形如 $f(a,b)=ag(b)+bg(a)-g(ab)$，其中 $g\in\mathrm{Hom}_{k}(\mathbf{A},\mathbf{N})$；

**(iii)** A 是 k 上的光滑代数。

**b)** 若 A 是域，则前面的条件还等价于复形 $C_{k}(A)$ 零调这一条件。

## 解答

---
