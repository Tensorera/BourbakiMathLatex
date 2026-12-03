## 题面

设 X 为一个集合；对每个整数 $q \geqslant 0$ ，设 $\mathrm{Mo}(\mathbf{X})_{q}$ 为 $\mathrm{Mo}(\mathbf{X})$ 中长度为 q 的元素组成的集合，且设 $\mathrm{Mo}^{(q)}(\mathbf{X})$ 为诸 $\mathrm{Mo}(\mathbf{X})_{nq}, n \in \mathbb{N}$ 的并。单射 $\mathrm{Mo}(\mathbf{X})_{q} \to \mathrm{Mo}^{(q)}(\mathbf{X})$ 可延拓为一个同态

$$
\operatorname{Mo} (\operatorname{Mo} (\mathrm{X}) _ {q}) \rightarrow \operatorname{Mo} ^ {(q)} (\mathrm{X});
$$

证明当 $q \geqslant 1$ 时该同态是双射。

## 解答

任一长度 $nq$ 的字从左端开始按每 $q$ 个字母分块，得到唯一的有序分解 $w=w_1\cdots w_n$，每个 $w_i\in\operatorname{Mo}(X)_q$。当 $q\ge1$，$n$ 也由总长度唯一确定；空字对应零块。所给同态正是把块串接，故唯一分块构成逆映射。

---
