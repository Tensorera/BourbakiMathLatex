## 题面

我们沿用上一习题的记号。

**a)** 设 $f \in \mathcal{L}^{2}(G)$ 作为局部可积函数是正定型的。$L^{2}(G)$ 上以 $\mathcal{K}(G)$ 为定义域、由 $\varphi \mapsto \gamma(\varphi)f$ 定义的部分算子是正的。我们用 $\varrho(f)$ 表示 f 的弗里德里希斯延拓（IV, p. 295 的例 8）；它是 $L^{2}(G)$ 上的一个正自伴部分算子。

**b)** 设 $f \in \mathcal{L}^2(\mathrm{G})$ 。我们称 $f$ 是清醒的，如果存在实数 $c \geqslant 0$ ，使得 $\| \boldsymbol{\gamma}(\varphi)f \| \leqslant c \| \varphi \|$ 对所有 $\varphi \in \mathcal{K}(\mathrm{G}) \subset \mathcal{L}^2(\mathrm{G})$ 成立。这时我们用 $\varrho(f)$ 表示 $\mathrm{L}^2(\mathrm{G})$ 中延拓 $\varphi \mapsto \boldsymbol{\gamma}(\varphi)f$ 的自同态。若 $f$ 是正定型的，这一定义与上一个定义一致，并且这一条件此时等价于说 $\varrho(f)$ 是正的。

**c)** 设 $f_{1}$ 与 $f_{2}$ 为 $\mathcal{L}^{2}(G)$ 中的清醒函数。若 $\varrho(f_{1}) = \varrho(f_{2})$ ，则 $f_{1}$ 与 $f_{2}$ 在 $L^{2}(G)$ 中相等。

**d)** 设 $f \in \mathcal{L}^2(\mathrm{G})$ 为正定型的。对所有 $g \in \mathrm{G}$ ，我们有 $\varrho(f) \circ \boldsymbol{\gamma}(g) = \boldsymbol{\gamma}(g) \circ \varrho(f)$ 。此外，对每个 $h \in \operatorname{dom}(\varrho(f))$ ，我们有 $\varrho(f)h = h * f$ 。

**e)** 设 $f_{1}$ 与 $f_{2}$ 为 $\mathcal{L}^{2}(\mathrm{G})$ 中的清醒元素，使得 $\varrho(f_{1})$ 与 $\varrho(f_{2})$ 交换。函数 $f_{1}*f_{2}$ 是 G 上的连续正定函数；它是清醒的，并且我们有

$$
\varrho (f _ {1} * f _ {2}) = \varrho (f _ {1}) \varrho (f _ {2}), \quad \langle f _ {1} | f _ {2} \rangle \geqslant 0.
$$

**f)** 在上一问题的记号与假设下，若 $f_{2} - f_{1}$ 是正定型的，则

$$
\left\| f _ {2} - f _ {1} \right\| ^ {2} \leqslant \left\| f _ {2} \right\| ^ {2} - \left\| f _ {1} \right\| ^ {2}.
$$

**g)** 设 $(f_n)_{n\in \mathbf{N}}$ 为 $\mathcal{L}^2 (\mathrm{G})$ 中两两交换的清醒正定型元素构成的序列，且 $f_{n + 1} - f_n$ 对所有 $n\in \mathbf{N}$ 是正定型的。若序列 $(\| f\| _n)$ 有界，则序列 $(f_n)$ 在 $\mathcal{L}^2 (\mathrm{G})$ 中收敛。

## 解答

仍写 $\lambda$ 为左正则表示，并采用内积对第二变量线性的约定。对 $f\in L^2(G)$ 与 $h,k\in\mathcal K(G)$，由 $x=yz$ 换元，
$$
\langle h,k*f\rangle
=\int_G f(z)\!\left(\int_G\overline{h(yz)}k(y)\,d\mu(y)\right)d\mu(z)
=\int_G f(z)\overline{(k^**h)(z)}\,d\mu(z).
$$
这些积分只在 $z$ 的一个紧集上涉及 $f$。正定型检验对复共轭不变，因为卷积和对合都与逐点共轭交换。

**(a)** 令 $h=k$，上式便表明 $k\mapsto k*f$ 是稠定的正对称算子，故有正自伴 Friedrichs 延拓。

**(b)** 题给估计恰意味着该算子在 $L^2$ 上有唯一有界延拓。由上式，延拓为正等价于 $f$ 正定型。若此条件成立，则延拓为闭正自伴算子，且其图由测试函数上的图取闭包得到，因而等于 (a) 的延拓。

**(c)** 对每个测试函数 $k$，有 $k*(f_1-f_2)=0$。取支集趋于 $e$ 的积分为一的正测试函数 $k$，由左正则表示强连续，$k*(f_1-f_2)\to f_1-f_2$ 于 $L^2$，故 $f_1=f_2$。

**(d)** 左平移保持测试函数空间，且 $\lambda(s)(k*f)=(\lambda(s)k)*f$，因此保留算子的正二次型及其闭包。由 Friedrichs 延拓的闭形式刻画，$\lambda(s)$ 保持 $\varrho(f)$ 的定义域且与之交换。

还需验证卷积的含义。设 $(\eta_V)$ 是积分为一的正测试近似恒等。对 $k\in\mathcal K(G)$，对上述对称性等式 $\langle k,\eta_V*f\rangle=\langle k*f,\eta_V\rangle$ 取极限。左边趋于 $\langle k,f\rangle$，右边趋于 $\overline{(k*f)(e)}$，因为 $k*f$ 连续，其连续性可由 $k*f(x)=\int k(xz)f(z^{-1})\,d\mu(z)$ 和局部可积性得到。这就给出 $f(y^{-1})=\overline{f(y)}$ 几乎处处。故对任意 $h\in L^2$，卷积
$$
(h*f)(x)=\langle \lambda(x)f,h\rangle
$$
是处处有定义的连续函数，并满足 $\|h*f\|_\infty\le\|f\|_2\|h\|_2$。对 $h\in\operatorname{dom}(\varrho(f))$，由自伴性在 $k\in\mathcal K(G)$ 上测试得 $\langle k,\varrho(f)h\rangle=\langle k*f,h\rangle$；把测试函数逼近 $h$ 于 $L^2$，用上述一致卷积估计，可见右边等于 $\int\bar k(h*f)\,d\mu$。这证明算子等式。

**(e)** 题面需补上 $f_1,f_2$ 都为正定型。否则在平凡群取 $f_1=1,f_2=-1$，两算子有界且交换，而卷积及内积都为 $-1$。在补足假设后，设 $T_i=\varrho(f_i)$，由 (d) 知道 $w=f_1*f_2$ 连续并代表 $T_2f_1\in L^2$。对 $k\in\mathcal K(G)$，
$$
\lambda(k)w=T_2\lambda(k)f_1=T_2T_1 k.
$$
两个交换的正有界算子之积是正的，故 (b) 及第 20 题 (b) 表明 $w$ 清醒且连续正定。上式给出算子等式，且 $w(e)=\langle f_2,f_1\rangle\ge0$，取共轭也得到题中的次序。

**(f)** 沿用 (e) 补足后的假设，对 $f_1$ 和 $d=f_2-f_1$ 用 (e)，有 $\operatorname{Re}\langle f_1,d\rangle\ge0$。展开 $\|f_2\|^2=\|f_1+d\|^2$ 即得不等式。若沿用未补足正性的题面，平凡群中的 $f_1=-2,f_2=-1$ 就给出反例。

**(g)** 若 $m\ge n$，把相邻差求和知 $f_m-f_n$ 正定型。由 (f)，$\|f_m-f_n\|^2\le \|f_m\|^2-\|f_n\|^2$。右边是有界递增实数列的两项之差，随 $m,n\to\infty$ 趋零，故序列在 $L^2$ 中收敛。

---
