## 题面

设 $\mathbf{K}$ 是一个局部紧的非离散赋值除环，$\mathbf{E}$ 是 $\mathbf{K}$ 上的一个有限维左向量空间。用 $\mathfrak{N}(\mathbf{E})$ 表示 $\mathbf{E}$ 上全体范数所成的集，它是 $\mathcal{C}(\mathbf{E};\mathbf{R})$（由 $\mathbf{E}$ 到 $\mathbf{R}$ 中的（在典范拓扑下）连续映射组成的空间）的一个子空间。

**a)** 当给 $\mathcal{C}(\mathrm{E};\mathbf{R})$ 赋以紧收敛拓扑 $*$（对此拓扑它是一个 Fréchet 空间）时，集合 $\mathfrak{N}(\mathrm{E})$ 在 $\mathcal{C}(\mathrm{E};\mathbf{R})$ 中是闭的，并且是局部紧的。

**b)** 设 $p_0$ 是 $\mathfrak{N}(\mathrm{E})$ 的一个元素；证明：存在连续映射 $(\lambda, p) \mapsto \pi_{\lambda}(p)$（$[0, 1] \times \mathfrak{N}(\mathrm{E})$ 到 $\mathfrak{N}(\mathrm{E})$ 中的），使得 $\pi_0(p) = p$ 且 $\pi_1(p) = p_0$（对每个 $p \in \mathfrak{N}(\mathrm{E})$）。

## 解答

**a)** 取基给出标准范数 $m(x)=\max_i|\xi_i|$。局部紧非离散赋值除环的各闭有界球紧：小闭球可放入一个紧零邻域，再用一个模小于 $1$ 的标量的幂缩放。取 $0<|a|<1$，则 $S=\{|a|\le m(x)\le1\}$ 紧，每个非零向量可用 $a$ 的幂送到 $S$。在紧收敛拓扑中，$C(E;\mathbf R)$ 是 Fréchet 空间，由递增紧球穷尽定义，极限在每个紧球上一致。

对 $p_0\in\mathfrak N(E)$，取 $0<c<\min_S p_0$ 以及 $C>\max_S p_0$。满足 $c\le p|_S\le C$ 的范数集合是 $p_0$ 的一个邻域，且在全部连续函数中闭：极限保留齐次、三角及该下界，因而在所有非零点为正。这些范数满足 $p\le (C/|a|)m$，并由 $|p(x)-p(y)|\le p(x-y)$ 一致等度连续。对各紧球应用 Arzelà–Ascoli 并取对角子列，得到该邻域紧，故 $\mathfrak N(E)$ 局部紧。若 $E\ne0$，“在 $C(E;\mathbf R)$ 中闭”则不成立，因为 $p_0/j\to0$。它在半范数空间的开集 $\{\min_S p>0\}$ 中相对闭，也就是局部闭。若 $E=0$ 直接成立。

**b)** 取 $\pi_\lambda(p)=(1-\lambda)p+\lambda p_0$，它仍为范数且在紧收敛拓扑中连续，有所需两端取值。

---
