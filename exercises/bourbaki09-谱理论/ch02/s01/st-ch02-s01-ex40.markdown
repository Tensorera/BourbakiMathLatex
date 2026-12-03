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

设 $\nu$ 是 $\mathbf{R}$ 上的一个概率测度，使得恒等函数 $x$（$\mathbf{R}$ 的）属于 $\mathrm{L}^2 (\nu)$。记 $m = \nu (x)\in \mathbf{R}$，并设 $\sigma \geqslant 0$ 满足 $\sigma^2 = \nu ((x - m)^2)$。我们假设 $\sigma >0$。

**a)** 设 $f(t) = (t - m) / \sigma$。像测度 $\mu = f(\nu)$ 属于 $\mathcal{P}(\mathbf{R})$，它满足 $\mu(x) = 0$ 且 $\mu(x^2) = 1$。

**b)** 对 $n \geqslant 1$，设 $\mu^{n} = \mu * \cdots * \mu$ 是 $\mu$ 的 n 次卷积幂。序列 $(\mu^{n})_{n \geqslant 1}$ 窄收敛到具有密度的概率测度

$$
\frac {1}{\sqrt {2 \pi}} e ^ {- x ^ {2} / 2}
$$

（关于 R 上的 Lebesgue 测度），称为“标准 Gauss 律”（“概率论的基本极限定理”；应用前一习题）。

**c)** 设 $d \geqslant 2$ 是整数。对每个整数 $n \geqslant 1$，我们用 $s_{n}$ 表示从 [0, 1] 到 $\{0, \ldots, d - 1\}$ 中的这样一个映射：它把 x 映为 x 的 d 进展开（若唯一）的第 n 项，否则映为 x 的 d 进有限展开的第 n 项（TG，IV，第 43 页，第 5 节）。

设 $\lambda$ 是 $[0,1]$ 上的 Lebesgue 测度。记 $m_d = (d - 1)/2$ 与 $\sigma_d = \sqrt{(d^2 - 1)/12}$。对所有实数 $a < b$，有

$$
\begin{array}{r l} \lim _ {n \to + \infty} \lambda \Big (\Big \{x \in [ 0, 1 ] \mid a <   \frac {s _ {1} (x) + \cdots + s _ {n} (x) - n m _ {d}}{\sigma_ {d} \sqrt {n}} <   b \Big \} \Big) \\ & = \frac {1}{\sqrt {2 \pi}} \int_ {a} ^ {b} e ^ {- x ^ {2} / 2} d x. \end{array}
$$

## 解答

**(a)** 仿射映射取像保持总质量。换元计算 $\mu(x)=(\nu(x)-m)/\sigma=0$ 与 $\mu(x^2)=\nu((x-m)^2)/\sigma^2=1$。

**(b)** 须将题面 $\mu^n$ 再按 $y\mapsto y/\sqrt n$ 取像。若照题面直接取未经缩放的卷积幂，令 $\mu$ 为标准 Gauss 律，所得方差为 $n$ 的 Gauss 测度，任意固定有界区间的质量趋零。证明缩放后的结论时，利用 $|e^{iu}-1-iu|\le u^2/2$ 及二阶矩，支配收敛给
$$
\varphi_\mu(t)=1-\tfrac12t^2+o(t^2).
$$
故缩放后卷积幂的特征函数 $\varphi_\mu(t/\sqrt n)^n$ 趋于 $e^{-t^2/2}$，它是标准 Gauss 律的特征函数，由上一题的连续性定理得到窄收敛。

**(c)** 对任一给定的 $n$ 个数字，具有此前缀的数构成一个长度 $d^{-n}$ 的半开区间，端点的选择无关测度。故数字 $s_1,\ldots,s_n$ 独立且均匀于 $\{0,\ldots,d-1\}$。直接求和得其期望 $m_d=(d-1)/2$ 和方差 $\sigma_d^2=(d^2-1)/12$。对每个数字中心化并除以 $\sigma_d$，应用 (b)，得题中总和经标准化的窄收敛。Gauss 律在区间的两个端点均无原子，故该开区间的概率收敛至所给积分。

---
