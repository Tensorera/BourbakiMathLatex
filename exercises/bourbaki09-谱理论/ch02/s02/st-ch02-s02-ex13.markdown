## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 C 为 G 的紧子集，$\varepsilon > 0$。

**a)** 设 $\alpha$ 为 G 的 Haar 测度。存在 G 的紧子集 D，使得 $\alpha(\mathrm{CD}) \leqslant (1 + \varepsilon)\alpha(\mathrm{D})$。（$\mathbf{G} = \mathbf{R}^n$ 的情形是直接的，我们化归到 G 容有一个紧开子群 H 的情形，并且可以假设 C 关于 H 是饱和的；于是化归到 G 为离散的情形；接着可以假设 G 是有限生成的，最后 $\mathbf{G} = \mathbf{Z}^p$。）

**b)** 存在 $k \in \mathrm{L}^{1}(\widehat{\mathrm{G}})$ 使得 $\mathcal{F}(k) \in \mathcal{K}(\mathrm{G})$ 且 $\mathcal{F}(k)(x) = 1$（对 $x \in C$），并有 $\|k\|_{1} \leqslant 1 + \varepsilon$。（取形如 $\lambda fg$ 的 k，其中 $\lambda$ 是常数，$f, g \in \mathrm{L}^{2}(\widehat{\mathrm{G}})$ 的 Fourier 变换是适当集合的特征函数，利用 a)。）

## 解答

**a)** 取开子群 $U=\mathbf R^n\times H$，$H$ 紧。也可直接用结构定理的等价形式 $G=\mathbf R^n\times G'$，其中 $G'$ 有紧开子群。后一形式由前一题 a) 的延拓性得到。将 $U$ 上对 $\mathbf R^n$ 的投影延拓到 $G$，以其核为 $G'$，其中 $H$ 仍开。把 $C$ 包含在两个紧投影的乘积中。对 $\mathbf R^n$，任何紧集包含在某个有界盒中，取足够大的盒 $D_{\mathbf R}$，则加此有界盒后体积比可任意接近 $1$。

对于 $G'$，把其紧集在离散商 $G'/H$ 中的像记为有限集 $S$，并取 $D'$ 为某有限集 $F$ 的完整原像。Haar 测度比就变为 $|S+F|/|F|$。在 $S$ 生成的有限生成交换群 $\mathbf Z^r\times B$ 中，$B$ 有限，取 $F=[-N,N]^r\cap\mathbf Z^r$ 与 $B$ 的乘积。把 $S$ 的自由坐标界记为 $M$，则此比至多 $(2N+2M+1)^r/(2N+1)^r$，趋于 $1$。在两个因子中都取测度为正的紧集，并把两比各限制在 $\sqrt{1+\varepsilon}$ 以内，其乘积便给出所求 $D$。若 $C$ 为空，任一正测度紧邻域都可用。

**b)** 约定对偶测度使 Plancherel 定理成立。记 $A=CD$、$B=D^{-1}$，并取 $f,g\in L^2(\widehat G)$，使 $\mathcal F(f)=1_A,\ \mathcal F(g)=1_B$。取 $k=fg/\alpha(D)$。由 Cauchy–Schwarz 和 Plancherel，
$$
\|k\|_1\le\frac{\sqrt{\alpha(A)\alpha(B)}}{\alpha(D)}
\le \sqrt{1+\varepsilon}\le1+\varepsilon.
$$
Plancherel 的乘积公式给出 $\mathcal F(k)=(1_A*1_B)/\alpha(D)$，也可由 Fubini 在 $L^1\cap L^2$ 上证明后以 $L^2$ 逼近。右端连续，支集含在紧集 $AB$ 中。对 $x\in C$，任意 $d\in D$ 都有 $xd\in A$，故 $1_A*1_B(x)=\alpha(D)$，从而 $\mathcal F(k)(x)=1$。

---
