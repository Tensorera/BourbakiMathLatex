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

设 $q \geqslant 1$ 是整数，并设 $a \geqslant 1$ 是与 $q$ 互素的整数。设 $\widetilde{\chi}$ 是群 $(\mathbf{Z}/q\mathbf{Z})^*$ 的一个特征标。用 $\chi$ 表示从 $\mathbf{Z}$ 到 $\mathbf{C}$ 中的这样一个映射：$\chi(n) = 0$（若 $n$ 与 $q$ 不互素），而在相反的情形 $\chi(n) = \widetilde{\chi}(n \pmod{q})$（“Dirichlet 特征”）。

**a)** 假设 $\widetilde{\chi}$ 非平凡。由下式定义的函数

$$
\mathrm{L} (s, \chi) = \sum_ {n \geqslant 1} \chi (n) n ^ {- s}
$$

在 C 的由满足 $\mathcal{R}(s) > 1$ 的复数组成的开集 U 上是全纯的，且在 $\mathcal{R}(s) > 0$ 上存在唯一的与之在 U 上相一致的全纯函数。我们有

$$
\mathrm{L} (s, \chi) = \prod_ {p} (1 - \chi (p) p ^ {- s}) ^ {- 1}
$$

对 $s \in U$，其中乘积取遍素数，且在 U 的紧子集上绝对且一致收敛（“Dirichlet L 函数”）。

**b)** 假设 $\widetilde{\chi}^{2}$ 非平凡。我们有 $L(1,\chi)\neq0$。（改编上一习题问题 j) 的方法。）

**c)** 假设 $\widetilde{\chi}$ 的阶为 2。对每个整数 $n \geqslant 1$，我们记

$$
r _ {\chi} (n) = \sum_ {d | n} \chi (d)
$$

其中求和取遍 n 的因子 $d \geqslant 1$。存在实数 c > 0，使得对每个 $x \geqslant 2$，有

$$
\sum_ {n \leqslant x} \frac {r _ {\chi} (n)}{\sqrt {n}} \geqslant c \log (x)
$$

（注意映射 $r_{\chi}$ 是 $\geqslant 0$ 的且是可乘的，即若 n 与 m 互素，则 $r_{\chi}(nm) = r_{\chi}(n)r_{\chi}(m)$；并注意若 n 是一个整数的平方，则 $r_{\chi}(n) \geqslant 1$。）

$d)$ 仍假设 $\widetilde{\chi}$ 的阶为 2。我们有

$$
\sum_ {n \leqslant x} \frac {r _ {\chi} (n)}{\sqrt {n}} = \frac {1}{2} \mathrm{L} (1, \chi) x ^ {1 / 2} + \mathrm{O} (1)
$$

当 $x \to +\infty$ 时。由此推出 $\mathrm{L}(1, \chi) \neq 0$。

**e)** 当 $\sigma > 1$ 趋于 1 时，有

$$
\sum_ {p \equiv a \text {mod.} q} p ^ {- \sigma} = \frac {1}{\varphi (q)} \sum_ {p} p ^ {- \sigma} + \mathrm{O} (1),
$$

其中 $\varphi(q)$ 是 $q$ 的 Euler 指示函数（A，V，第 76 页）。

**f)** 存在无穷多个与 a 模 q 同余的素数（“Dirichlet 算术级数定理”）。

## 解答

**a)** 非主特征标在一个周期上和为零，部分和有界。分部求和使级数在 $\Re s>0$ 的紧集上一致收敛。在 $\Re s>1$，完全乘法性和绝对收敛给出 Euler 乘积，其在紧集上一致绝对收敛。

**b)** 对 $\sigma>1$，按上一题用 Euler 对数逐项得到
$$
L(\sigma,\chi_0)^3|L(\sigma,\chi)|^4|L(\sigma,\chi^2)|\ge1.
$$
对 $p\nmid q$，非负分子为 $3+4\Re(\chi(p)^m)+\Re(\chi(p)^{2m})$，对 $p\mid q$ 无项。主特征标的 $L$ 函数是 $\zeta(s)\prod_{p\mid q}(1-p^{-s})$，在 $1$ 为单极点；另两个函数全纯。如果 $L(1,\chi)=0$，左边趋零，矛盾。

**c)** $r_\chi$ 乘法，对素数幂其值为 $1+\chi(p)+\cdots+\chi(p)^j$。由于 $\chi(p)\in\{0,1,-1\}$，这总非负，在 $j$ 偶数时至少 $1$。因此对平方数求和得到 $\sum_{m\le\sqrt x}1/m\gg\log x$。

**d)** 题面系数应为 $2$。设 $T=\lfloor\sqrt x\rfloor$，对 $\sum_{ud\le x}\chi(d)(ud)^{-1/2}$ 用双曲分割。先加 $u\le T$ 的部分再减重复矩形，可写成
$$
\sum_{u\le T}u^{-1/2}\sum_{T<d\le x/u}\chi(d)d^{-1/2}
+\sum_{d\le T}\chi(d)d^{-1/2}\sum_{u\le x/d}u^{-1/2}.
$$
第一项为 $O(1)$，因内和由部分和有界性及分部求和是 $O(T^{-1/2})$。第二项用 $\sum_{u\le Y}u^{-1/2}=2\sqrt Y+C+O(Y^{-1/2})$ 化成 $2\sqrt x\sum_{d\le T}\chi(d)/d+O(1)$。截尾 $O(1/T)$，故总和为 $2\sqrt x L(1,\chi)+O(1)$。c) 迫使 $L(1,\chi)\ne0$。

**e)** 对任何非主特征，已知 $L(1,\chi)\ne0$。因此从右沿实轴取 Euler 对数的连续分支，有 $\sum_p\chi(p)p^{-\sigma}=O(1)$，因为高次幂余项绝对有界。对单位群取特征标正交关系，主特征标贡献 $\varphi(q)^{-1}\sum_{p\nmid q}p^{-\sigma}$；去掉有限个素数只差 $O(1)$。其余特征标均贡献 $O(1)$。

**f)** 由习题 16 h)，e) 的右边趋于无穷，故对应同余类有无穷多个素数。

---
