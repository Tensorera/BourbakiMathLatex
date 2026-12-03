## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 $\Delta$ 为 C 中的圆盘 $|z| \leqslant 1$。设 A 为由在 $\Delta$ 上连续、在 $\Delta$ 的内部全纯、且存在可和的复数序列 $(c_{n})$ 满足

$$
f (z) = \sum_ {n \geqslant 0} c _ {n} z ^ {n}
$$

（对一切 $z \in \Delta$）的函数 f 所成的空间。这时记 $\|f\| = \sum_{n}|c_{n}|$。

**a)** 赋以乘法 $(f,g)\mapsto fg$，空间 A 是一个幺 Banach 代数，且 z 是 A 的一个拓扑生成元。

**b)** 空间 $\mathsf{X}(\mathsf{A})$ 典范地等同于 $\Delta$；若 $f \in A$ 且 g 在 $f(\Delta)$ 的一个开邻域中全纯，则 $g \circ f \in A$。

## 解答

**a)** 幂级数系数唯一，故 $A$ 与 $\ell^1(\mathbb N)$ 等距。乘积系数为卷积，且
$$
\sum_n\left|\sum_{k=0}^n c_kd_{n-k}\right|
\le \left(\sum_k|c_k|\right)\left(\sum_j|d_j|\right).
$$
因此 $A$ 是完备的交换幺赋范代数。部分和按系数绝对和范数收敛，所以由 $z$ 生成的多项式稠密。

**b)** 若 $\chi$ 是特征，$|\chi(z)|\le\|z\|=1$。由于多项式稠密，$\chi(f)=f(\chi(z))$。反过来，圆盘上的每个评价由绝对和范数控制，且是非零乘法泛函，故得到与 $\Delta$ 的双射。弱星拓扑下评价映射连续（每个 $f$ 连续），反向映射 $\chi\mapsto\chi(z)$ 也连续。交换 Gelfand 谱公式因此给出 $\operatorname{Sp}_A(f)=f(\Delta)$。若 $g$ 在其邻域全纯，定义 $g(f)\in A$；对每个评价使用演算的自然性，得 $(g(f))(z)=g(f(z))$。所以 $g\circ f\in A$。

---
