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

**a)** 对每个 $x_0 \in \mathbf{T}$，存在 $f \in \mathcal{C}(\mathbf{T})$，使得 $f$ 的 Fourier 级数在点 $x_0$ 处不对称地收敛于 $f(x_0)$。（设 $s_n(f)$ 为 $f$ 的 Fourier 级数的对称部分和；考察线性映射 $f \mapsto s_n(f)(x_0)$ 并应用 Banach–Steinhaus 定理。）

**b)** 存在 $f \in \mathrm{L}^{1}(\mathbf{T})$，使得 f 的 Fourier 级数在 $\mathrm{L}^{1}(\mathbf{T})$ 中不对称地收敛到 f。

**c)** Fourier 变换从 $\mathrm{L}^{1}(\mathbf{T})$ 到由在无穷远处趋于 0 的序列 $(c_{n})_{n\in\mathbf{Z}}$ 所成的 Banach 空间中不是满射。（应用 EVT，I，第 19 页推论 1。）

$d)$ 假设 $f \in \mathcal{C}^1(\mathbf{T})$。序列 $s_n(f)$ 收敛到 $f$（在 $\mathcal{C}(\mathbf{T})$ 中）。

## 解答

令 $D_N(x)=\sum_{|n|\le N} e^{2\pi inx}=\sin((2N+1)\pi x)/\sin(\pi x)$，则 $s_N(f)=D_N*f$。$\|D_N\|_1\to\infty$：在 $[1/(2N+1),1/4]$ 上用 $|\sin\pi x|\le\pi x$，再逐个半波积分分子，得到常数倍的调和和。

**a)** $f\mapsto s_N(f)(x_0)$ 在 $C(\mathbf T)$ 对偶中的范数正是 $\|D_N\|_1$，由 Banach–Steinhaus 存在 $f$ 的部分和点值无界，因而在该点不收敛到 $f(x_0)$。

**b)** $s_N$ 在 $L^1$ 上的算子范数也等于 $\|D_N\|_1$，下界用质量为 $1$ 的近似单位卷积 $D_N$ 后的 $L^1$ 极限。再用 Banach–Steinhaus 有 $f$ 的部分和 $L^1$ 范数无界。

**c)** Fourier 变换由 Riemann–Lebesgue 落入 $c_0(\mathbf Z)$，且单射。若满射，逆映射定理给连续的逆。$D_N$ 的变换为 $[-N,N]$ 的指标，范数恒为 $1$，这将使 $\|D_N\|_1$ 一致有界。

**d)** $n\ne0$ 时 $\widehat f(n)=\widehat{f'}(n)/(2\pi in)$。Plancherel、Cauchy–Schwarz 和 $\sum_{n\ne0}n^{-2}<\infty$ 给绝对可和，故 Fourier 级数一致收敛，再由系数唯一性识别为 $f$。

---
