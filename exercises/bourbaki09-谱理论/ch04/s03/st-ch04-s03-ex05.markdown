## 题面

与点测度 $\varepsilon_{n}$ （$n\in\mathbf{Z}$ ）相伴的广义函数族在 $\mathcal{S}^{\prime}(\mathbf{R})$ 中可和。其和 $\omega$ 满足 $\mathcal{F}(\omega)=\omega$ 。（该公式等价于关于赋有勒贝格测度的局部紧群 $\mathrm{G}=\mathbf{R}^{n}$ 与子群 $\mathrm{H}=\mathbf{Z}^{n}$ 的泊松公式，参见 II, § 1, 第 7 目。）

## 解答

对 Schwartz 函数 $\phi$ 定义 $\langle\omega,\phi\rangle=\sum_{n\in\mathbb Z}\phi(n)$。用半范数 $\sup_x(1+|x|)^2|\phi(x)|$ 可控制绝对和，且余项在 Schwartz 空间的每个有界集上一致趋零，故点测度族在强拓扑中也可和。

令 $P(t)=\sum_{n\in\mathbb Z}\phi(t+n)$。由快速衰减，函数及所有导数的级数在 $[0,1]$ 一致收敛，得到光滑周期函数。其第 $m$ 个傅里叶系数是
$$
\int_0^1P(t)e^{-2\pi i mt}\,dt
=\int_{\mathbb R}\phi(x)e^{-2\pi i mx}\,dx
=\mathcal F\phi(-m),
$$
最后采用正文的正号约定。光滑周期函数的傅里叶级数绝对收敛并表示它。在 $t=0$ 代入并换 $m$ 为 $-m$，得
$$
\sum_{n\in\mathbb Z}\phi(n)=\sum_{m\in\mathbb Z}\mathcal F\phi(m).
$$
按温和分布的 Fourier 变换定义，这就是 $\mathcal F\omega=\omega$。对 $\mathbb Z^n$ 的周期化和多维傅里叶级数同理。

---
