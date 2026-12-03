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

我们用典范投影把区间 [0,1[ 与 $\mathbf{T} = \mathbf{R} / \mathbf{Z}$ 等同。设 $0 \leqslant a < b < 1$。设 $f$ 是从 $\mathbf{R} / \mathbf{Z}$ 到 $\mathbf{R}$ 中的连续函数，满足 $f(x) = 0$（当 $x \notin [a,b]$ 时）、$f((a + b) / 2) = 1$，且 $f$ 在区间 $[a, (a + b) / 2]$ 与 $[(a + b) / 2, b]$ 上是仿射的。

计算 $f$ 的 Fourier 变换，并证明存在常数 $C \geqslant 0$ 使得

$$
| \widehat {f} (n) | \leqslant \inf \left(b - a, \frac {\mathrm{C}}{n ^ {2}}\right)
$$

对所有 $n \in \mathbf{Z} - \{0\}$ 成立。

## 解答

设 $d=(b-a)/2$、$c=(a+b)/2$。$f$ 是 $\mathbf1_{[-d/2,d/2]}*\mathbf1_{[-d/2,d/2]}/d$ 平移 $c$ 后再周期化。故 $\widehat f(0)=d$，而
$$
\widehat f(n)=e^{-2\pi inc}\frac{\sin^2(\pi nd)}{d\pi^2n^2}\quad(n\ne0).
$$
由积分绝对值界 $\lvert\widehat f(n)\rvert\le d$，并由上式有 $\lvert\widehat f(n)\rvert\le 1/(d\pi^2n^2)$，取 $C=1/(d\pi^2)$。

---
