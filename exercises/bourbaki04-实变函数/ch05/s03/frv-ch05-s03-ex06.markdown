## 题面

设 $\mathbf{f}$ 是某个区间 $[x_0, +\infty[$ （属于 $\mathbf{R}$ ）上的连续向量函数，且对所有 $\lambda \geqslant 0$ ，函数 $\mathbf{f}(x + \lambda) - \mathbf{f}(x)$ 当 $x$ 趋于 $+\infty$ 时趋于 0。

a) 证明： $\mathbf{f}(x+\lambda)-\mathbf{f}(x)$ 当 $\lambda$ 属于任一紧区间 $K=[a,b]$ （ $[0,+\infty[$ 中的）时随 1/x 一致地趋于 0。（用反证法：若存在一个序列 $(x_{n})$ 趋于 $+\infty$ ，以及 K 中的点列 $(\lambda_{n})$ 使

$$
\| \mathbf {f} (x _ {n} + \lambda_ {n}) - \mathbf {f} (x _ {n}) \| > \alpha > 0
$$

对每个 n 成立，则存在 $J_{n}$ （ $\lambda_{n}$ 在 K 中的一个邻域），使对每个 $\lambda \in J_{n}$ 有 $\|\mathbf{f}(x_{n} + \lambda) - \mathbf{f}(x_{n})\| > \alpha$ 。用归纳法构造一个递减的闭区间序列 $I_{k} \subset K$ 与一个子序列 $(x_{n_{k}})$ （ $(x_{n})$ 的），使 $\|\mathbf{f}(x_{n_{k}} + \lambda) - \mathbf{f}(x_{n_{k}})\| \geqslant \alpha/3$ 对每个 $\lambda \in I_{k}$ 成立；为此注意，若 $\delta_{k}$ 是 $I_{k}$ 的长度而 q 是使 $q\delta_{k} > b - a$ 的整数，则只要 x 充分大就有 $\|\mathbf{f}(x + \delta_{k}) - \mathbf{f}(x)\| \leqslant \alpha/3q$ 。）

b) 由 $a$ ) 推出 $\int_{x}^{x + 1}\mathbf{f}(t)dt - \mathbf{f}(x)$ 当 $x$ 趋于 $+\infty$ 时趋于 0，并断定 $\mathbf{f}(x) = o(x)$ 。

## 解答

---
