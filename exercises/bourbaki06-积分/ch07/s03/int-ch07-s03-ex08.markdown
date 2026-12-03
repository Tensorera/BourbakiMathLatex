## 题面

**a)** 证明在 $\mathbf{S}_{n-1}$ 上存在一个测度 $\omega_{n-1}$，它在 $\mathbf{O}(n,\mathbf{R})$ 下不变，且除相差一个常数因子外只有一个（将 $\mathbf{S}_{n-1}$ 看作 $\mathbf{O}(n,\mathbf{R})$ 的齐性空间）。b) 映射 $(t,z)\mapsto tz$ 允许将拓扑空间 $\mathbf{R}^n -\{0\}$ 与拓扑空间 $\mathbf{R}_+^*\times \mathbf{S}_{n-1}$ 识别。证明在 $\mathbf{R}^n -\{0\}$ 上由 $\mathbf{R}^n$ 上的 Lebesgue 测度诱导的测度，可以在相差一个常数因子的意义下与 $t^{n-1}dt\otimes d\omega_{n-1}(z)$ 识别。（利用 $\mathbf{R}^n$ 上的 Lebesgue 测度在 $\mathbf{O}(n,\mathbf{R})$ 下不变这一事实，以及中心为 0、半径为 $r$ 的闭球的 Lebesgue 测度与 $r^n$ 成比例这一事实。）

**c)** 令 $L_{h}$ 为 $S_{n-1}$ 与超平面 $x_{n}=h$ 的交。非空的 $L_{h}$ 是 $\mathbf{O}(n-1,\mathbf{R})$ 在 $S_{n-1}$ 中的不变类。证明 $\omega_{n-1}$ 可以写成 $\int\lambda_{h}d\nu(h)$ 的形式，其中 $\lambda_{h}$ 是 $\mathbf{O}(n-1,\mathbf{R})$ 下不变且支承于 $L_{h}$ 的测度，而 $\nu$ 是 $[-1,1]$ 上的测度。将 $L_{h}$ 与 $S_{n-2}$ 通过 $z\mapsto he_{n}+\sqrt{1-h^{2}}z$ 识别，可设 $\lambda_{h}=\omega_{n-2}$。令 $K_{\theta}$ 为 $S_{n-1}$ 的由 $\sin\theta\leqslant x_{n}\leqslant1$ 定义的子集。通过计算 tz 的集合（$0\leqslant t\leqslant1$，$z\in K_{\theta}$）的 Lebesgue 测度，证明 $\omega_{n-1}(K_{\theta})$ 与 $\int_{\theta}^{\pi/2}\cos^{n-2}\varphi d\varphi$ 成比例。由此推出，若令 $h=\sin\theta(-\pi/2\leqslant\theta\leqslant\pi/2)$，则测度 $\nu$ 可以与 $\cos^{n-2}\theta d\theta$ 识别。

**d)** 由对 $n$ 的归纳，推出

$$
d \omega_ {n - 1} = \cos^ {n - 2} \theta_ {1} \cos^ {n - 3} \theta_ {2} \dots \cos \theta_ {n - 2} d \theta_ {1} d \theta_ {2} \dots d \theta_ {n - 1},
$$

其中

$$
\begin{array}{r l} & x _ {1} = \sin \theta_ {1} \\ & x _ {2} = \cos \theta_ {1} \sin \theta_ {2} \\ & \dots \\ & x _ {n - 1} = \cos \theta_ {1} \cos \theta_ {2} \dots \cos \theta_ {n - 2} \sin \theta_ {n - 1} \\ & x _ {n} = \cos \theta_ {1} \cos \theta_ {2} \dots \cos \theta_ {n - 2} \cos \theta_ {n - 1} \end{array}
$$

其中 $-\pi / 2 \leqslant \theta_{i} \leqslant \pi / 2$ 适用于 $1 \leqslant i \leqslant n - 2, 0 \leqslant \theta_{n-1} < 2\pi$。

## 解答

---
