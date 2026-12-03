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

设 $k$ 是特征为 $p \neq 2$、基数为 $q$ 的有限域。我们给 $k$ 赋以计数测度，并用 $\widehat{f}$ 表示函数 $f: k \to \mathbf{C}$ 的逆 Fourier 变换。我们给 $k^*$ 赋以计数测度，并固定一个非平凡特征标 $\psi$（$k$ 的）。用 $\lambda$ 表示 $k^*$ 的唯一的 2 阶特征标，把它延拓到 $k$，置 $\lambda(0) = 0$。

对每个 $a \in k^{*}$，置

$$
\mathrm{S} (a) = \sum_ {x \in k ^ {*}} \lambda (x) \psi (a x + x ^ {- 1})
$$

（“Salié 和”）。我们用 $\mathcal{F}(\mathrm{S})$ 表示函数 S 在 $k^{*}$ 上的 Fourier 变换。

**a)** 设 $\chi \in \widehat{k}^*$，并置 $\eta = \chi^2$。我们有

$$
\mathcal {F} (\mathrm{S}) (\chi) = \widehat {\overline {{\chi}}} (\psi) \widehat {\overline {{\chi}}} \lambda (\psi) = \chi (4) \widehat {\lambda} (\psi) \widehat {\overline {{\eta}}} (\psi)
$$

（利用 Hasse–Davenport 公式）。

**b)** 由此推出

$$
\operatorname{S}(a) = \lambda (a)\widehat{\lambda} (\psi)\sum_{\substack{y\in k^{*}\\ y^{2} = 4a}}\psi (y),\quad |\operatorname{S}(a)|\leqslant 2\sqrt{q}.
$$

**c)** 与 Bessel 函数 $J_{k+1/2}$（习题 20）的类似（对 $k \in N$）。

## 解答

记 $G(\alpha)=\sum_{x\ne0}\alpha(x)\psi(x)$。

**(a)** 对乘法 Fourier 变换按定义求和，在内和令 $u=ax$，得
$$
\begin{aligned}
\mathcal F(S)(\chi)
&=\sum_{x\ne0}\lambda(x)\psi(x^{-1})\sum_{a\ne0}\bar\chi(a)\psi(ax)\\
&=G(\bar\chi)\sum_{x\ne0}\lambda(x)\chi(x)\psi(x^{-1})
=G(\bar\chi)G(\bar\chi\lambda).
\end{aligned}
$$
第 49 题 (e) 用于 $\bar\chi$，给 $G(\bar\chi)G(\bar\chi\lambda)=\chi(4)G(\lambda)G(\bar\chi^2)$。若 $\chi=1$，这一等式由 $G(1)=-1$ 直接成立。

**(b)** 对函数 $T(a)=G(\lambda)\sum_{y^2=4a,\ y\ne0}\psi(y)$ 求乘法 Fourier 变换，按 $a=y^2/4$ 重排，得 $\chi(4)G(\lambda)G(\bar\chi^2)$。每个有根的 $a$ 都为平方，故在此函数上乘 $\lambda(a)$ 无影响。由有限群 Fourier 唯一性，$S=T$。每个 $a$ 至多有两个根，由 $|G(\lambda)|=\sqrt q$ 得所需界。

**(c)** 在有根时写 $y=\pm2u$，$u^2=a$，则振荡项是 $\psi(2u)+\psi(-2u)$，亦即两个相反相位的和。半整数指标的 Bessel 函数同样显式归约为两个相反相位。例如对 $t>0$，
$$
J_{k+1/2}(t)=\frac{(t/2)^{k+1/2}}{\sqrt\pi\,k!}
\int_{-1}^{1}e^{itu}(1-u^2)^k\,du.
$$
将多项式权作有限次分部积分，余项在导数阶数大于 $2k$ 时消失，故积分是端点相位 $e^{it}$ 与 $e^{-it}$ 的组合，其系数为 $1/t$ 的多项式。譬如 $k=0$ 给 $\sqrt{2/(\pi t)}\sin t$。有限域公式中平方根的两个值给出相应的两相位显式表示。

---
