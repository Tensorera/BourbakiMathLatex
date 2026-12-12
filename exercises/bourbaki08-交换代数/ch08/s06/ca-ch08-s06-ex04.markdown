## 题面

**第 4 题**

采用习题 2 的记号和假设。称滤过 $\mathcal{F}$ 为准幂滤过，若存在整数 $k > 0$ 使得

$$
\mathcal {F} _ {n} = \sum_ {i = 1} ^ {k} \mathcal {F} _ {i}. \mathcal {F} _ {n - i} \quad \text { for } \quad n \geqslant 1.
$$

证明若环 A 是诺特环，则下列条件等价：

**(i)** 滤过 $\mathcal{F}$ 是准幂滤过。

**(ii)** 环 $\mathcal{A}$ 是诺特环。

**(iii)** 理想 $\mathcal{N} = \sum_{i > 1} v^{-i}\mathcal{F}_i$ 是 $\mathcal{A}$ 的有限型理想。

**(iv)** 存在整数 $k \geqslant 1$，使得 $\mathcal{F}$ 是 A 的关于序关系“$\mathcal{H}_n \subset \mathfrak{G}_n$ 对每个 $n$ 都成立”的、以 $\mathcal{F}_1, ..., \mathcal{F}_k$ 为首项的最小滤过。

**(v)** A-代数 $\mathcal{A}$ 是有限型的。

## 解答

在含 $v$ 的扩展 Rees 环中，(iii) 应读作「**由正次齐次分量生成的理想**为有限型」，或把求和看作正次 Rees 子环中的正次理想。原式仅取正次直和时在整个 $\mathcal A$ 中并非理想（乘 $v$ 可降到零次），且下界应为 $i\ge1$。

(i) 的递推逐次说明 $\mathcal A$ 由 $v$ 和 $\mathcal F_i v^{-i}$（$1\le i\le k$）在 $A$ 上生成。各 $\mathcal F_i$ 有限生成，故得 (v)，再由 Hilbert 基定理得 (ii)，从而 (iii)。若在扩展环理解 (iii)，可从原正次生成族取有限个齐次生成元；设度数最大为 $k$。在第 $n>0$ 次读取生成式，得 $\mathcal F_n\subseteq \sum_{i=1}^k\mathcal F_i\mathcal F_{n-i}$，反包含由乘法过滤性质。故 (iii) 给 (i)。若在非负 Rees 环理解 (iii)，同样读第 $n$ 次（负度部分直接不用），仍得到 (i)；反之递推对 $n>k$ 没有负度项，故 (i) 也保证非负版本的 (iii)。

最后，规定首 $k$ 项时，最小过滤的第 $n>0$ 项是所有 $\mathcal F_{i_1}\cdots\mathcal F_{i_s}$ 的和，求和条件为 $1\le i_j\le k$、$\sum i_j\ge n$。该过滤包含所给各首项，因其包含在原过滤中，前 $k$ 项实际相等。对乘积按第一个 $i_j$ 分组即得 (i) 的递推；反过来递推又逐项唯一决定该过滤。故 (iv) 与 (i) 等价。

---
