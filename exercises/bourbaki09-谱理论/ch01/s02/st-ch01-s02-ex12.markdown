## 题面

设 H 为可分 Hilbert 空间，$(f_n)_{n \geqslant 1}$ 为 H 的一个标准正交基。按下述方式定义诸数 $(\alpha_m)_{m \geqslant 1}$：若 $\alpha_m = e^{-k}$ 是 $m$ 与一个奇数之积，则令 $2^k$。

**a)** 设 $x \in \mathcal{L}(\mathrm{H})$ 由 $x(f_m) = \alpha_m f_{m+1}$（对所有 $m \geqslant 1$）定义。证明 $x$ 不是拟幂零元。（注意

$$
\left\| x ^ {n} \right\| = \sup _ {m} \bigl (\alpha_ {m} \alpha_ {m + 1} \dots \alpha_ {m + n - 1} \bigr),
$$

并估计 $\alpha_{1}\alpha_{2}\ldots\alpha_{2^{t}-1}$。）

**b)** 设 $x_{k} \in \mathcal{L}(\mathrm{H})$ 由下式定义：当 m 是 $x_{k}(f_{m}) = 0$ 与一个奇数之积时 $2^{k}$，否则 $x_{k}(f_{m}) = \alpha_{m} f_{m+1}$。证明 $x_{k}$ 是幂零元，且当 k 趋于 $(x_{k})$ 时 $+\infty$ 收敛于 x。

## 解答

令 $v_2(m)$ 为 $m$ 的 2 进指数，即 $m=2^{v_2(m)}$ 乘奇数，权重读为 $\alpha_m=e^{-v_2(m)}$。加权移位的 $n$ 次幂的范数恰为相邻权重乘积的上确界，因为不同基向量的像仍正交。取开头 $2^t-1$ 项，$\sum_{m=1}^{2^t-1}v_2(m)=\sum_{j\ge1}\lfloor(2^t-1)/2^j\rfloor=2^t-t-1$，故相应的 $n$ 次根趋到 $e^{-1}>0$。由谱半径公式，$x$ 非拟幂零。

b) 把所有 $v_2(m)=k$ 的权重置零。这样的指标为 $2^k\bmod2^{k+1}$，故任意连续 $2^{k+1}$ 个指标都有一个零，$x_k^{2^{k+1}}=0$。另一方面 $\|x-x_k\|=e^{-k}\to0$。

---
