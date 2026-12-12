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

**(a)** 令 $\rho=\beta\otimes\nu$，令 $\Phi(s,x)=(s,sx)$。它是同胚，逆为 $(s,x)\mapsto(s,s^{-1}x)$。对一个 $\rho$-零测紧集 $K\subset G\times T$，由 Fubini，几乎每个 $s$ 的截面 $K_s$ 都是 $\nu$-零测，因拟不变性 $s^{-1}K_s$ 也零测。因此 $\Phi^{-1}(K)$ 为 $\rho$-零测。对 $\Phi^{-1}$ 同理，依紧零测集判据，$\Phi_*\rho$ 与 $\rho$ 等价。于是有局部可积的正 Radon–Nikodym 密度 $D(s,x)$，可选为处处正且有限，且 $\Phi_*\rho=D\rho$。若 $\nu=0$，直接取 $\chi=1$。

对 $\psi\in C_c(T)$ 及 $\varphi\in C_c(G)$，由搬运及 Fubini，
\[
\int_G\varphi(s)\int_T\psi(sx)\,d\nu(x)\,d\beta(s)
=\int_G\varphi(s)\int_T\psi(x)D(s,x)\,d\nu(x)\,d\beta(s).
\]
故对每个 $\psi$，两个内积分在局部 $\beta$-几乎处处相同。$T$ 局部紧 Polish，有可数个紧集的内部穷尽，并有支集落在各紧集内的可数稠密测试族。也选入一列等于 $1$ 于这些紧集的紧支连续非负函数。将其例外集并起来得局部 $\beta$-零测集 $N$。在 $s\notin N$ 时，截面 $D(s,\cdot)$ 在每个紧集上可积（由选入的截断函数），而测试函数等式由一致逼近推广到所有 $C_c(T)$，从而 $D(s,\cdot)\nu=\gamma(s)\nu$。Fubini 在此可对 $G$ 的相对紧开集使用，因此不需假设 $G$ 可数于无穷远处。

对各 $s\in N$，选 $\gamma(s)\nu$ 相对于 $\nu$ 的一个处处正、有限的局部可积密度，用它替换该截面。修改只发生在 $N\times T$，它局部 $\rho$-零测，不改变乘积上的局部可积性或测度类。令 $\chi(s,x)=D(s^{-1},x)$；反演把左 Haar 测度搬到一个等价的右 Haar 测度，故此变量替换也保持局部可积性（在紧集上模函数有界）。此时各 $s$ 均满足所求等式。

**(b)** 由测度的复合作用与密度搬运，
\[
\chi(t^{-1}s^{-1},x)
=\chi(t^{-1},s^{-1}x)\chi(s^{-1},x)
\]
对固定 $s,t$ 且在 $\nu$-几乎处处成立。将 $s,t$ 分别替换为 $t^{-1},s^{-1}$，就得到 $\chi(st,x)=\chi(s,tx)\chi(t,x)$。例外集可依赖于这对元素。

**(c)** 两个选择对每个固定 $s$ 都给同一测度的密度，故其截面 $\nu$-几乎处处相同。在各相对紧乘积区域用 Fubini，即得两函数仅在局部 $(\beta\otimes\nu)$-零测集上可能不同。

---
