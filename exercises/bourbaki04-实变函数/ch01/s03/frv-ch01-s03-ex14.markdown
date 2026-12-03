## 题面

¶ 设 $\mathbf{f}$ 是在包含 0 的区间 I 上 $n - 1$ 次可导的函数，并设 $\mathbf{f}_n$ 是对 $x \neq 0$ 由关系

$$
\mathbf {f} (x) = \mathbf {f} (0) + \mathbf {f} ^ {\prime} (0) \frac {x}{1 !} + \mathbf {f} ^ {\prime \prime} (0) \frac {x ^ {2}}{2 !} + \dots + \mathbf {f} ^ {(n - 1)} (0) \frac {x ^ {n - 1}}{(n - 1) !} + \mathbf {f} _ {n} (x) x ^ {n}.
$$

a) 证明若 $\mathbf{f}$ 在点 0 处有 $(n + p)^{th}$ 阶导数，则 $\mathbf{f}_n$ 在点 0 处有 $p^{th}$ 阶导数，并且在 0 的一个邻域中异于 0 的所有点处有 $(n + p - 1)^{th}$ 阶导数；此外，$\mathbf{f}_n^{(k)}(0) = \frac{k!}{(n + k)!}\mathbf{f}^{(n + k)}(0)$ 对 $0 \leqslant k \leqslant p$ 成立，并且 $\mathbf{f}_n^{(p + k)}(x)x^k$ 随 $x$ 趋于 0（对 $1 \leqslant k \leqslant n - 1$）（把 $\mathbf{f}_n$ 的导数借助 $\mathbf{f}$ 的各阶导数的泰勒展开表出，并使用 I, p.~18 的命题 6）。

b) 反之，设 $f_{n}$ 是在 I 中 0 的一个邻域上具有 $(n + p - 1)^{th}$ 阶导数的向量函数，并且 $\mathbf{f}_{n}^{(p+k)}(x)x^{k}$ 对 $0 \leqslant k \leqslant n - 1$ 有极限。证明函数 $\mathbf{f}_{n}(x)x^{n}$ 在 I 上有 $(n + p - 1)^{th}$ 阶导数；若进一步 $f_{n}$ 在点 0 处具有 $p^{th}$ 阶导数，则 $\mathbf{f}_{n}(x)x^{n}$ 在点 0 处具有 $(n + p)^{th}$ 阶导数。

c) 假设 I 关于 0 对称且 f 是偶函数（在 I 上 $\mathbf{f}(-x) = \mathbf{f}(x)$）。借助 a) 证明：若 f 在 I 上 2n 次可导，则存在定义在 I 上且 n 次可导的函数 g，使得在 I 上 $\mathbf{f}(x) = \mathbf{g}(x^{2})$。

## 解答

---
