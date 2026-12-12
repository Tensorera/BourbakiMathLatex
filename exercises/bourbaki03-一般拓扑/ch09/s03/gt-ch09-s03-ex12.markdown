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

$\varphi$ 非恒零（否则给出的邻域系不可能 Hausdorff），故 $\varphi(1)=1$，以及 $\varphi(x^{-1})=\varphi(x)^{-1}$ 对 $x\ne0$ 成立。特别地，非零点的值为正，且 $\varphi(-1)=1$。

**a)** 若不存在 $a$，可取 $x_n$ 使 $\varphi(1+x_n)>n(1+\varphi(x_n))$。于是 $(1+x_n)^{-1}$ 与 $x_n(1+x_n)^{-1}$ 的 $\varphi$ 值均趋于零，故两列皆在拓扑中趋零。然而两者之和恒为一，矛盾。取 $a\ge1$。若 $x\ne0$，因 $x+y=x(1+x^{-1}y)$，得 $\varphi(x+y)\le a(\varphi(x)+\varphi(y))\le2a\max(\varphi(x),\varphi(y))$；$x=0$ 时也成立。取 $\alpha>0$ 使 $(2a)^\alpha\le2$，即得 $\psi=\varphi^\alpha$ 的所述不等式。

**b)** 对 $n=2^p$，将和分成两半，归纳使用 a) 得 $\psi(\sum_i x_i)\le n\max_i\psi(x_i)$。对整数 $m\ge1$，将 $m$ 个 $1$ 用零补到最小的二次幂个数 $n$，有 $n<2m$ 或至少 $n\le2m$，故 $\psi(m\cdot1)\le2m$。

**c)** $1$ 与 $x$ 交换，故二项式展开对除环也成立。$n=2^p$ 时共有 $n$ 项，由 b) 及乘法性，
\[
\psi((1+x)^{n-1})
\le n\max_{0\le k<n}\psi\!\left(\binom{n-1}{k}1\right)\psi(x)^k
\le 2n (1+\psi(x))^{n-1}.
\]
左边是 $\psi(1+x)^{n-1}$。令 $p\to\infty$ 并取 $(n-1)$ 次根，得 $\psi(1+x)\le1+\psi(x)$。再将 $x+y$ 写成 $x(1+x^{-1}y)$，得三角不等式。于是 $\psi$ 是乘法绝对值，且它与 $\varphi$ 的小阈值集相互细化，定义原拓扑。

---
