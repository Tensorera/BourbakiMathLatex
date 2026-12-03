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

**a)** 函数 $t \mapsto t^n e^{-\pi t^2}$（$n$ 为整数 $\geqslant 0$）在 $L^2(\mathbf{R})$ 中构成一个完全集。（设 $f \in L^2(\mathbf{R})$ 是与诸 $t^n e^{-\pi t^2}$ 正交的一个元素。对 $z \in \mathbf{C}$，置 $F(z) = \int_{-\infty}^{+\infty} f(t)e^{-\pi t^2}e^{2i\pi tz}dt$，并证明 $F$ 是一个整函数，其在 0 处的各阶导数全为零。由此推出函数 $t \mapsto f(t)e^{-\pi t^2}$ 在 $\mathbf{R}$ 上的 Fourier 变换为零。）

**b)** 对 $k \in N$，有 $\partial_{t}^{k}(e^{-2\pi t^{2}}) = \mathrm{P}_{k}(t)e^{-2\pi t^{2}}$，其中 $P_{k}$ 是一个 k 次多项式，首项系数为 $(-4\pi)^{k}$。

**c)** 设 $k \in N$、$P \in C[t]$ 非零，并设 $\alpha$ 为 P 的首项系数。则

$$
\int_ {\mathbf {R}} \mathrm{P} _ {k} (t) e ^ {- 2 \pi t ^ {2}} \mathrm{P} (t)   d t = \left\{ \begin{array}{l l} 0 & \text {if} \deg (\mathrm{P}) <   k \\ (- 1) ^ {k} k! 2 ^ {- 1 / 2} \alpha & \text {if} \deg (\mathrm{P}) = k. \end{array} \right.
$$

**d)** 对 $k \in \mathbf{N}$ 与 $t \in \mathbf{R}$，我们置：

$$
\mathcal {H} _ {k} (t) = (- 1) ^ {k} \frac {2 ^ {1 / 4 - k}}{\sqrt {\pi^ {k} k !}} e ^ {\pi t ^ {2}} \partial_ {t} ^ {k} (e ^ {- 2 \pi t ^ {2}})
$$

（“Hermite 函数”）。族 $(\mathcal{H}_{k})$ 是空间 $\mathrm{L}^{2}(\mathbf{R})$ 的一个标准正交基。（利用 a)、b)、c)。）

**e)** 我们有 $\mathcal{F}(\mathcal{H}_k) = (-i)^k\mathcal{H}_k$

## 解答

**a)** 在任意紧的 $z$ 集合，对被积函数及任意阶 $z$ 导数用 $C|f(t)|(1+|t|)^k e^{-\pi t^2+C|t|}$ 控制，由 Cauchy–Schwarz 可积。因此 $F$ 整，且正交条件使其在原点各阶导数皆为零。于是 $F=0$。限制于实轴，再用 Fourier 变换的单射性，得 $f(t)e^{-\pi t^2}=0$ 几乎处处。

**b)** $P_0=1$ 且 $P_{k+1}=P_k'-4\pi tP_k$，归纳即得。

**c)** 把 $k$ 阶导数移到 $P$ 上，每一步边界项因高斯衰减而为零。因此结果为 $(-1)^k\int e^{-2\pi t^2}P^{(k)}(t)\,dt$。在两种次数下 $P^{(k)}$ 分别为 $0,k!\alpha$，而高斯积分为 $2^{-1/2}$。

**d)** 由 c) 得 $P_k$ 在权 $e^{-2\pi t^2}$ 下与低次多项式正交，且平方范数为 $k!(4\pi)^k2^{-1/2}$，正好由题给常数归一化。由 b) 的非零首项系数，诸 $P_k e^{-\pi t^2}$ 的代数张成包含所有 $t^k e^{-\pi t^2}$，用 a) 得完备性。

**e)** Fourier 变换将 $t^j e^{-\pi t^2}$ 变为 $(i/(2\pi))^j\partial_y^je^{-\pi y^2}$，其多项式因子首项为 $(-i)^j y^j$。因此它保持次数 $\le k$ 的高斯多项式空间，也保持其中次数 $\le k-1$ 的子空间。由酉性，它在二者的正交差上是标量乘法，比较首项得标量 $(-i)^k$。

---
