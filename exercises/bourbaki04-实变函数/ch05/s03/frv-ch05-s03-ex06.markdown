## 题面

设 $\mathbf{f}$ 是某个区间 $[x_0, +\infty[$ （属于 $\mathbf{R}$ ）上的连续向量函数，且对所有 $\lambda \geqslant 0$ ，函数 $\mathbf{f}(x + \lambda) - \mathbf{f}(x)$ 当 $x$ 趋于 $+\infty$ 时趋于 0。

a) 证明： $\mathbf{f}(x+\lambda)-\mathbf{f}(x)$ 当 $\lambda$ 属于任一紧区间 $K=[a,b]$ （ $[0,+\infty[$ 中的）时随 1/x 一致地趋于 0。（用反证法：若存在一个序列 $(x_{n})$ 趋于 $+\infty$ ，以及 K 中的点列 $(\lambda_{n})$ 使

$$
\| \mathbf {f} (x _ {n} + \lambda_ {n}) - \mathbf {f} (x _ {n}) \| > \alpha > 0
$$

对每个 n 成立，则存在 $J_{n}$ （ $\lambda_{n}$ 在 K 中的一个邻域），使对每个 $\lambda \in J_{n}$ 有 $\|\mathbf{f}(x_{n} + \lambda) - \mathbf{f}(x_{n})\| > \alpha$ 。用归纳法构造一个递减的闭区间序列 $I_{k} \subset K$ 与一个子序列 $(x_{n_{k}})$ （ $(x_{n})$ 的），使 $\|\mathbf{f}(x_{n_{k}} + \lambda) - \mathbf{f}(x_{n_{k}})\| \geqslant \alpha/3$ 对每个 $\lambda \in I_{k}$ 成立；为此注意，若 $\delta_{k}$ 是 $I_{k}$ 的长度而 q 是使 $q\delta_{k} > b - a$ 的整数，则只要 x 充分大就有 $\|\mathbf{f}(x + \delta_{k}) - \mathbf{f}(x)\| \leqslant \alpha/3q$ 。）

b) 由 $a$ ) 推出 $\int_{x}^{x + 1}\mathbf{f}(t)dt - \mathbf{f}(x)$ 当 $x$ 趋于 $+\infty$ 时趋于 0，并断定 $\mathbf{f}(x) = o(x)$ 。

## 解答

**a)** 固定 $\varepsilon>0$。在 $[0,1]$ 中，闭集
$$
F_N=\{u\in[0,1]:\|\mathbf f(x+u)-\mathbf f(x)\|\le\varepsilon
\text{ 对每个 }x\ge N\}
$$
（$N$ 充分大以保证定义）覆盖整个区间。由 Baire 定理，某 $F_N$ 含有长度正的闭子区间。每个足够小的非负步长 $\lambda$ 可写成其中两点 $v-u$，于是以 $x-u$ 为共同基点，三角不等式给 $\|\mathbf f(x+\lambda)-\mathbf f(x)\|\le2\varepsilon$ 对所有 $x\ge N+1$ 成立。对任意给定紧区间，把它用有限网格从下逼近，每个步长写成一个固定网格点加上上述小步长。有限多个固定步长的增量最终都至多 $\varepsilon$，故得到 $3\varepsilon$ 的一致界。

**b)** 第一结论由对 $0\le\lambda\le1$ 的一致估计积分。令 $F(x)=\int_x^{x+1}\mathbf f(t)\,dt$，有 $F'(x)=\mathbf f(x+1)-\mathbf f(x)\to0$，故由积分均值估计 $F(x)=o(x)$。结合 $F(x)-\mathbf f(x)\to0$ 即得所求。

---
