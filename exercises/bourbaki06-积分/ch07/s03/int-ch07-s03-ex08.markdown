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

**(a)** $\mathbf O(n)$ 紧且传递作用于 $\mathbf S_{n-1}$，将归一 Haar 测度沿任一轨道映射推前，得不变概率 $\bar\omega_{n-1}$。若 $\eta$ 是任一不变测度，则对连续 $f$，
\[
\int f\,d\eta=\int\!\!\int_{\mathbf O(n)} f(Rz)\,dR\,d\eta(z)
=\eta(\mathbf S_{n-1})\int f\,d\bar\omega_{n-1}.
\]
内平均与 $z$ 无关，因为 Haar 右不变且作用传递。故不变测度比例唯一。$n=1$ 时为两点上的等权测度。

**(b)** 映射 $(t,z)\mapsto tz$ 的连续逆是 $x\mapsto(\|x\|,x/\|x\|)$。设 $v_n$ 为单位球体积。Lebesgue 测度沿 $\|x\|$ 的推前，其半径 $\le r$ 的质量是 $v_n r^n$，故径向密度为 $nv_nt^{n-1}\,dt$。在每个径向测试函数的加权下，角向测度仍由正交不变性与 (a) 成 $\bar\omega_{n-1}$ 的倍数，而倍数正是该径向积分。对分离变量的测试函数再扩展，得到
\[
dx=nv_n t^{n-1}\,dt\,d\bar\omega_{n-1}(z).
\]
改用任意归一化的 $\omega_{n-1}$ 就得到题中成比例关系。

**(c)** 此处 $n\ge2$。保持最后坐标的 $\mathbf O(n-1)$ 的轨道正是各 $L_h$，因为它在前 $n-1$ 坐标的固定半径球上作用传递。对 $\omega_{n-1}$，令 $\nu$ 为其沿 $z\mapsto z_n$ 的推前。先对 $\mathbf O(n-1)$ 平均任一测试函数，该平均在 $L_h$ 上等于相应轨道概率 $\lambda_h$ 的积分，遂得 $\omega_{n-1}=\int\lambda_h\,d\nu(h)$。当 $|h|<1$，所给识别把 $\lambda_h$ 化为归一的 $\omega_{n-2}$；端点轨道是单点，对 $\nu$ 零测。

对球内扇形 $tz$（$0<t\le1$、$z\in K_\theta$），写垂直坐标 $x_n=t\sin\varphi$、横向半径 $r=t\cos\varphi$，横向单位方向属于 $\mathbf S_{n-2}$。二维变量 $(t,\varphi)\mapsto(r,x_n)$ 的 Jacobian 绝对值是 $t$。横向极坐标另有因子 $r^{n-2}$，所以体积密度为正常数乘
\[
t^{n-1}\cos^{n-2}\varphi\,dt\,d\varphi\,d\bar\omega_{n-2}.
\]
扇形条件即 $\theta\le\varphi\le\pi/2$，故其体积正比于 $\int_\theta^{\pi/2}\cos^{n-2}\varphi\,d\varphi$。而由 (b)，这体积也正比于 $\omega_{n-1}(K_\theta)$。各尾概率决定高度推前，故将 $h=\sin\theta$ 作变量时，其测度正比于 $\cos^{n-2}\theta\,d\theta$，选比例即得题式。

**(d)** 交换坐标可使 (c) 的高度用第一坐标。令 $x_1=\sin\theta_1$；剩余方向在 $\mathbf S_{n-2}$，整体乘 $\cos\theta_1$，故由 (c) 增加因子 $\cos^{n-2}\theta_1\,d\theta_1$。递归在剩余方向上同做，最后的圆周由 $\theta_{n-1}\in[0,2\pi)$ 参数化且测度为角 Lebesgue 测度。相乘得到题中的各因子及坐标公式，按此归一化可取等号。发生坐标重合的极点层零测，不影响公式。

---
