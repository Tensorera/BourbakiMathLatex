## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 $n \geqslant 2$ 是整数。我们用 G 表示群 $S_{n}$，赋以总质量为 1 的 Haar 测度 $\mu_{n}$。设 $\varpi: S_{n} \to \mathbf{R}$ 是这样一个映射：它把 $\sigma$ 映为 $a + b$，其中 $a$ 是 $\sigma$ 分解为不相交循环之积的分解中循环的个数（A，I，第 60 页，命题 7），而 $b$ 是 $\sigma$ 的不动点的个数。我们用 $\nu_{n}$ 表示像测度 $\nu_{n} = \varpi(\mu_{n})$（在 $\mathbf{R}$ 上）。它是一个概率测度。

**a)** 特征函数 $\varphi_{n}$（$\nu_{n}$ 的）满足

$$
\varphi_ {n} (t) = \prod_ {j = 1} ^ {n} \left(1 - \frac {1}{j} + \frac {e ^ {i t}}{j}\right)
$$

（对所有 $t \in R$）。

**b)** 设 $\varpi_{n}$ 是参数为 $\log(n)$ 的 Poisson 律，$\psi_{n}$ 是它的特征函数。当 $n \to +\infty$ 时，有

$$
\varphi_ {n} (t) = \frac {1}{\Gamma (i t)} \psi_ {n} (t) (1 + o (1))
$$

（对 $t \in R$）一致地成立。（利用 Γ 函数的 Gauss 公式，参看 FVR，VII，第 11 页，公式 (3)。）

**c)** 设 $f_{n}(x) = (x - \log(n))/\sqrt{\log(n)}$（对 $x \in R$）。测度序列 $f_{n}(\mu_{n})$ 当 $n \to +\infty$ 时窄收敛到标准 Gauss 律。

## 解答

**(a)** 题中的 $a$ 数非平凡循环，$a+b$ 就是包括单点循环在内的总数。由 $S_{n-1}$ 的任一排列，可以使 $n$ 单独成循环，也可以将 $n$ 插在已有的 $n-1$ 个元素的任一个之后；这给出 $S_n$ 的全部元素且唯一。在前一种情况下循环数增加 $1$，其余均不增加。因此生成多项式 $P_n(z)$ 满足 $P_n(z)=(z+n-1)P_{n-1}(z)/n$、$P_1(z)=z$，取 $z=e^{it}$ 即得乘积。

**(b)** 正确因子为 $1/\Gamma(e^{it})$；取 $t=0$ 可见印出的 $1/\Gamma(it)$ 不成立。设 $a=e^{it}-1$，则
$$
\psi_n(t)=n^a,\qquad \varphi_n(t)=\prod_{j=1}^n(1+a/j).
$$
Gauss 乘积给 $n^{-a}\prod_{j=1}^n(1+a/j)\to1/\Gamma(1+a)$。这里可将最初两个因子留在外面，对 $j\ge3$ 用 $\log(1+a/j)-a/j=O(j^{-2})$ 一致估计（$|a|\le2$），并用 $\sum_{j=1}^n 1/j-\log n\to\gamma$。于是收敛在 $t$ 上一致，且去掉共同的最初两个因子后所得极限非零，故余项也可写成乘法型 $1+o(1)$；在共同零点原等式两边均为零。

**(c)** 这里 $f_n$ 应作用于循环数的分布 $\nu_n$。写 $L=\log n$，其像测度的特征函数为 $e^{-it\sqrt L}\varphi_n(t/\sqrt L)$。由 (b)，Gamma 因子趋一，指数部分为 $\exp[L(e^{it/\sqrt L}-1-it/\sqrt L)]\to e^{-t^2/2}$，因此由第 39 题窄收敛到标准 Gauss 律。

---
