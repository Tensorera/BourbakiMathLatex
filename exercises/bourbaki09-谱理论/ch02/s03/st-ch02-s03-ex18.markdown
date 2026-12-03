## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 G 为一个离散的有序交换拓扑群。我们把 G 的群运算写成加法，并用 0 表示它的单位元。我们用 $G^{+}$ 表示 G 中满足 $x \geqslant 0$ 的元素 x 所成的集合。

**a)** 空间 $L_{+}^{1}$（由函数 $f \in \mathrm{L}^{1}(\mathrm{G})$（在 $G^{+}$ 之外为零）组成）是 $\mathrm{L}^{1}(\mathrm{G})$ 的闭子代数。

**b)** 我们假设 G 不是 Archimedean 的（TG，V，第 16 页，§3 的练习 1）。代数 L $_{+}^{1}$ 在 L $^{1}$ (G) 中不是极大的。

以下假设 G 是 Archimedean 的。设 A 为 $\mathrm{L}^{1}(\mathrm{G})$ 的包含 $L_{+}^{1}$ 的闭子代数。对每个 $x \in G$，设 $\varphi_{x} \in \mathrm{L}^{1}(\mathrm{G})$ 为 $\{x\}$ 的特征函数。它在 $\mathrm{L}^{1}(\mathrm{G})$ 中可逆，其逆为 $\varphi_{-x}$。

**c)** 存在 $y \in G_{+}$ 使得 $\varphi_{y} \in A$ 且 $\varphi_{-y} = \varphi_{y}^{-1} \notin A$，并且存在 A 的特征标 $\chi \neq 0$ 使得 $\chi(y) = 0$。

$d)$ 对 G 中每个 $x > 0$，我们有 $\chi(x) = 0$。（存在整数 $k \geqslant 1$ 使得 $-y + kx > 0$。）

**e)** 存在范数为 1 的测度 $\mu \in \mathcal{M}^1 (\mathrm{G})$，使得 $\chi$ 是 $\mu$ 在代数 A（视为 $\mathcal{C}(\mathrm{G})$ 的子空间）上的限制。（对 $f\in \mathrm{A}$，有 $|\chi (f)|\leqslant \varrho (f)$，而且 $\varrho (f) = \| f\|_{\infty}$。）

**f)** 设 $\widehat{\mu}\colon\mathrm{G}\to\mathbf{C}$ 为 $\mu$ 的逆 Fourier 变换。我们有 $\widehat{\mu}(x)=0$（若 $x>0$）。

**g)** 测度 $\mu$ 是 G 上的计数测度。

**h)** 子代数 $L_{+}^{1}$ 在 $L^{1}(G)$ 中是极大的。

## 解答

以下按有序交换群的全序约定，取计数 Haar 测度，写 $\delta_x=\varphi_x$。

**a)** 由 $G^++G^+\subset G^+$，支集落在 $G^+$ 的两个函数卷积后仍有同样条件。这个支集条件在 $\ell^1$ 极限下保持，故 $L^1_+$ 是闭子代数。

**b)** 非 Archimedean 意味着存在 $u,v>0$ 使 $nu<v$ 对所有正整数 $n$ 成立。令 $H=\{x: |x|\le nu \text{ 对某个 } n\ge1\}$，其中 $|x|=\max(x,-x)$。这是包含 $u$ 而不包含 $v$ 的凸子群。$G^+\cup H$ 是真加法子半群。事实上若 $x\in G^+\setminus H$，由凸性对每个 $h\in H$ 都有 $x+h>0$，且 $-v$ 不属于此并。因此 $\ell^1(G^+\cup H)$ 是严格介于 $L^1_+$ 与 $\ell^1(G)$ 之间的闭子代数。

**c)** 对后续论证须令 $A$ 为真闭子代数。若 $A=\ell^1(G)$，题面 c) 显然不成立。设 $A$ 真，则总有某个 $y>0$ 使 $\delta_{-y}\notin A$，否则所有点质量都在 $A$ 中，由闭性得到全代数。$\delta_y\in A$，且在 $A$ 中不可逆，因为其唯一可能的逆是 $\delta_{-y}$。此含幺元的交换 Banach 代数因此有特征标 $\chi$ 满足 $\chi(\delta_y)=0$。

**d)** 记 $\chi(x)=\chi(\delta_x)$ 当 $\delta_x\in A$。对任意 $x>0$，由 Archimedean 性选 $k\ge1$ 使 $kx-y>0$。等式 $\delta_x^{*k}=\delta_y*\delta_{kx-y}$ 给出 $\chi(x)^k=0$，故 $\chi(x)=0$。

**e)** 截取 Fourier 像后应在紧群 $\widehat G$ 上作 Riesz 表示。题面在 e)、g) 中混淆了 $G$ 与 $\widehat G$。对于 $\varphi\in A$，
$$
|\chi(\varphi)|\le r_A(\varphi)
=r_{\ell^1(G)}(\varphi)=\|\widehat\varphi\|_\infty.
$$
这些谱半径相等，因为卷积幂及其范数相同。故泛函在 Fourier 像上有范数至多 $1$，并在 $\widehat{\delta_0}=1$ 处取 $1$。Hahn–Banach 和 Riesz 表示定理给出 $\widehat G$ 上范数 $1$ 的测度 $\mu$，满足 $\chi(\varphi)=\int_{\widehat G}\widehat\varphi\,d\mu$。又 $\mu(\widehat G)=1$，故 $\mu$ 是概率测度。

**f)** 对 $x>0$，$\int_{\widehat G}\widehat{\delta_x}\,d\mu=\chi(x)=0$。正测度的 Fourier 系数在反射下共轭，故无论逆变换取哪个符号，它在 $x\ne0$ 时都为零，在 $x=0$ 时为 $1$。

**g)** $\widehat G$ 上的归一化 Haar 测度恰有 f) 的 Fourier 系数。由 Fourier 唯一性，$\mu$ 就是该 Haar 概率测度。等价地，它的逆变换是 $G$ 中的点质量函数 $\delta_0$。当 $G$ 为非平凡无限离散群时，$G$ 上的计数测度既不在此对偶空间上，也不具有有限范数，故不能按题面字面代入。

**h)** 由 g)，对 $\varphi\in A$ 有 $\chi(\varphi)=\varphi(0)$。对 $x>0$，$\delta_x*\varphi\in A$，故
$$
\varphi(-x)=(\delta_x*\varphi)(0)=\chi(\delta_x)\chi(\varphi)=0.
$$
于是 $A=L^1_+$。当 $G$ 非平凡时 $L^1_+$ 是真子代数，故极大。平凡群的情形 $L^1_+=\ell^1(G)$，须排除才能谈真极大子代数。

---
