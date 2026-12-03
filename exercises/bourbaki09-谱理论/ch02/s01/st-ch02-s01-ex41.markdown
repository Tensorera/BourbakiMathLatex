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

设 $\lambda \in \mathbf{R}_{+}^{*}$。我们用 $\varpi_{\lambda}$ 表示 $\mathbf{R}$ 上的离散测度（支集含于 $\mathbf{N}$），它满足

$$
\varpi_ {\lambda} (k) = e ^ {- \lambda} \frac {\lambda^ {k}}{k !}
$$

（“参数为 λ 的 Poisson 律”）。

**a)** 测度 $\varpi_{\lambda}$ 是一个概率测度。计算 $\varpi_{\lambda}$ 的特征函数；证明 R 的恒等函数 x 属于 $\mathrm{L}^{2}(\mathbf{R},\varpi_{\lambda})$，并计算 $\varpi(x)$、$\varpi(x^{2})$。

**b)** 测度族

$$
\frac {\varpi_ {\lambda} - \lambda}{\sqrt {\lambda}}
$$

当 $\lambda\to+\infty$ 时窄收敛到标准 Gauss 测度（参看前一习题 $b$）。

## 解答

**(a)** 指数级数给 $\sum_{k\ge0}e^{-\lambda}\lambda^k/k!=1$，以及
$$
\varphi_{\varpi_\lambda}(t)=\exp(\lambda(e^{it}-1)).
$$
将正项级数分别乘 $k$ 与 $k(k-1)$ 后移指标，得 $\varpi_\lambda(x)=\lambda$、$\varpi_\lambda(x(x-1))=\lambda^2$，所以 $x\in L^2(\varpi_\lambda)$ 且 $\varpi_\lambda(x^2)=\lambda^2+\lambda$。

**(b)** 题中记号表示 $x\mapsto(x-\lambda)/\sqrt\lambda$ 的像测度。其特征函数为
$$
\exp\left(\lambda\left[e^{it/\sqrt\lambda}-1-it/\sqrt\lambda\right]\right)
\longrightarrow e^{-t^2/2}.
$$
第 39 题的连续性定理适用于每个趋于无穷的参数序列，因而整个参数族窄收敛到标准 Gauss 律。

---
