## 题面

设 X 是豪斯多夫一致空间，Y 是 X 的闭子集，f 是 Y 上有界的一致连续实值函数。证明 f 有一个扩张 $\overline{f}$ 到 X 上，它在 X 上有界且一致连续。[我们可以假设 $f(Y) \subset [0, 1]$ 。对每个二进数 $r = k/2^{n} \in [0, 1]$ ，设 $A(r)$ 是由所有 $x \in Y$ （满足 $f(x) \leqslant r$ ）组成的集，并设 $B(r) = A(r) \cup (X - Y)$ 。用归纳法 * （按 § 4 第 1 号定理 1 的证明方式） * 定义一个开集 $U(r)$ （对每个二进数 $r \in [0, 1]$ ），使得：只要 r 与 $r'$ 是两个二进数且 $r < r'$ ，就存在 X 的一致结构的一个围域 V，使得

$$
\mathbf {V} (\mathbf {A} (r)) \subset \mathbf {U} (r ^ {\prime}), \quad \mathbf {V} (\mathbf {U} (r)) \subset \mathbf {U} (r ^ {\prime}), \quad \mathbf {V} (\mathbf {U} (r)) \subset \mathbf {B} (r ^ {\prime}).
$$

然后定义 $\overline{f}(x)$ 为诸二进数 $r$ ——满足 $x \in \mathrm{U}(r).]$ 者——的下确界。

## 解答

---
