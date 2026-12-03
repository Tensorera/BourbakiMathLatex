## 题面

¶ 设 K 是一个非离散的豪斯多夫拓扑除环，$\varphi: \mathbf{K} \to \mathbf{R}_{+}$ 是一个映射，满足 $\varphi(0) = 0$ ，$\varphi(xy) = \varphi(x)\varphi(y)$ ，且使得：若 $V_{n}$ 表示所有 $x \in K$ 中满足 $\varphi(x) \leqslant 1/n$ 者组成的集合，则诸集 $V_{n}$ 构成 K 中 $0$ 的一个基本邻域系。

a) 证明存在一个实数 $a > 0$ ，使得对所有 $x \in \mathbf{K}$ ，

$$
\varphi (1 + x) \leqslant a (1 + \varphi (x))
$$

[否则，将存在 K 的点组成的序列 $(x_{n})$ ，使得 $(1 + x_n)^{-1}$ 与 $x_{n}(1 + x_{n})^{-1}$ 都趋于零]。由此证明：若 $\psi (x) = (\varphi (x))^{\alpha}$ ，则有

$$
\psi (x + y) \leqslant 2 \sup (\psi (x), \psi (y))
$$

对充分小的 $\alpha$ 成立。

b) 证明若 $n = 2^p$ ，则有 $\psi\left(\sum_{i=1}^{n} x_i\right) \leqslant n \sup (\psi(x_i))$ ，并推出对每个整数 $m > 0$ 有 $\psi(m) \leqslant 2m$ 。

c) 由 b) 推出：对每个 $n = 2^p$ 及每个 $x \in \mathbf{K}$ ，有 $\psi((1 + x)^{n-1}) \leqslant 2n(1 + \psi(x))^{n-1}$ ，从而 $\psi$ 是 $\mathbf{K}$ 上的一个定义 $\mathbf{K}$ 的拓扑的绝对值。

## 解答

---
