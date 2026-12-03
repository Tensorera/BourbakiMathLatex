## 题面

设 G 为局部紧群，连续地左作用于局部紧 Polish 空间 T；β 为 G 上的左 Haar 测度，ν 为在 G 下拟不变的 T 上的正测度。

**a)** 存在函数 $(s,x)\mapsto \chi (s,x) > 0$，定义在 $\mathbf{G}\times \mathbf{T}$ 上，它是局部 $(\beta \otimes \nu)$-可积的，并且对每个 $s\in \mathbf{G}$，函数 $x\mapsto \chi (s^{-1},x)$ 局部 $\nu$-可积且满足 $\gamma(s)\nu = \chi(s^{-1},\cdot)\cdot\nu$。（证明 $(s,x)\mapsto(s,sx)$ 将 $\beta\otimes\nu$ 变为等价测度，可利用 Ch. V, §5, No. 5 的定理 2 的准则 3)；令 $\chi(s^{-1},x)d\beta(s)d\nu(x)$ 为此等价测度。对于 $\varphi\in\mathcal{H}(\mathrm{G})$ 和 $\psi\in\mathcal{H}(\mathrm{T})$，

$$
\int \varphi (s) d \beta (s) \int \psi (s x) d \nu (x) = \int \varphi (s) d \beta (s) \int \psi (x) \chi (s ^ {- 1}, x) d \nu (x),
$$

从而 $\int \psi(sx) d\nu(x) = \int \psi(x)\chi(s^{-1}, x) d\nu(x)$ 除去一个局部 $\beta$-零测集 $N(\psi)$ 外成立。接着应用 Ch. VI, §3, No. 1 的引理 1；然后在一个零测集上修改 $\chi$，该集为 $(\beta \otimes \nu)$-零测集。

**b)** 证明对于任意的 $s, t$（属于 $\mathbf{G}$），有

$$
\chi (s t, x) = \chi (s, t x) \chi (t, x)
$$

除去一个 $\nu$-零测的 $x$ 值集合外成立（利用关系 $\pmb{\gamma}(st)\nu = \pmb{\gamma}(s)(\pmb{\gamma}(t)\nu)$。c) 证明 a) 中的函数 $\chi$（见 $a$）由一个局部 $(\beta \otimes \nu)$-零测子集 $\mathbf{G} \times \mathbf{T}$ 决定。

## 解答

---
