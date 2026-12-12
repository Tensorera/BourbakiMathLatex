## 题面

设 E 是实数序列 $\mathbf{x}=(x_{n})_{n\in\mathbb{N}}$ （满足 $\lim_{n\to\infty}x_{n}=0$ ）所成的空间，赋以范数 $\|x\|=\sup_{n}|x_{n}|$ ，它实际上是一个完备赋范空间。对每个 $\mathbf{x}=(x_{n})\in\mathrm{E}$ ，设 $\mathbf{y}=\mathbf{f}(\mathbf{x})$ 是 E 的元素 $(y_{n})$ ，由 $y_{n}=|x_{n}|^{\frac{1}{2}}+\frac{1}{n+1}$ 定义；函数 f 在 E 上连续。证明：微分方程 $\mathbf{x}^{\prime}=\mathbf{f}(\mathbf{x})$ 没有定义在 R 中 0 的一个邻域上、取值于 E 且在点 t=0 处等于 0 的解 (cf.~IV, p.~202, exerc. 11)。

## 解答

映射 $f:c_0\to c_0$ 连续，因为 $|\sqrt{|r|}-\sqrt{|s|}|\le\sqrt{|r-s|}$。若有零初值解，则每个坐标 $x_n$ 具有连续正导数，对每个共同定义的 $t>0$ 有 $x_n(t)\ge t/(n+1)>0$。在正时间
$$
\frac{d}{dt}\sqrt{x_n(t)}=\frac{x_n'(t)}{2\sqrt{x_n(t)}}\ge\frac12.
$$
积分至 $t$ 并让起点趋于零得 $x_n(t)\ge t^2/4$，与该时刻的序列属于 $c_0$ 矛盾。

---
