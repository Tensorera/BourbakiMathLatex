## 题面

设 $n$ 与 $m$ 是整数，$\mathrm{U} \subset \mathbf{R}^n$ 与 $\mathrm{V} \subset \mathbf{R}^m$ 是开集。$a)$ 存在唯一的单射线性映射 $u$ ，它从 $\mathcal{D}(\mathrm{U}) \otimes \mathcal{D}(\mathrm{V})$ 到 $\mathcal{D}(\mathrm{U} \times \mathrm{V})$ 中，使得 $u(\varphi \otimes \psi)$ 是函数 $(x, y) \mapsto \varphi(x)\psi(y)$ 对所有 $(\varphi, \psi) \in \mathcal{D}(\mathrm{U}) \times \mathcal{D}(\mathrm{V})$ 。此外，$u$ 的像在 $\mathcal{D}(\mathrm{U} \times \mathrm{V})$ 中稠密。我们把空间 $\mathcal{D}(\mathrm{U}) \otimes \mathcal{D}(\mathrm{V})$ 等同于 $\mathcal{D}(\mathrm{U} \times \mathrm{V})$ 的一个子空间，借助映射 $u$ 。

**b)** 对 U 上的所有广义函数 $f$ 与 V 上的所有广义函数 $g$ ，存在 U × V 上唯一的广义函数 $f \otimes g$ ，使得 $\langle f \otimes g, \varphi \otimes \psi \rangle = \langle f, \varphi \rangle \langle g, \psi \rangle$ 对所有 $(\varphi, \psi) \in \mathcal{D}(\mathrm{U}) \times \mathcal{D}(\mathrm{V})$ 成立。

**c)** 设 $f \in \mathcal{D}(\mathrm{U})$ 且 $g \in \mathcal{D}(\mathrm{V})$ 。对每个 $\eta \in \mathcal{D}(\mathrm{U} \times \mathrm{V})$ 以及每个 $x \in U$，用 $\eta_x$ 表示映射 $y \mapsto \eta(x, y)$。我们有 $\eta_x \in \mathcal{D}(\mathrm{V})$ ，并且映射 $\varphi$ （它把每个 $x \in U$ 映为 $\langle f, \eta_x \rangle$ ）属于 $\mathcal{D}(\mathrm{U})$ 且满足

$$
\langle f \otimes g, \eta \rangle = \langle f, \varphi \rangle .
$$

## 解答

**(a)** 由张量积的泛性质得唯一线性映射。若 $\sum_i\varphi_i(x)\psi_i(y)=0$，可先选表达使 $\varphi_i$ 线性无关。固定 $y$，系数 $\psi_i(y)$ 必全为零，故映射单射。

为证稠密，先把任一测试函数用有限个光滑乘积分割，归约到其支撑包含在紧含于 $U,V$ 的两个开盒的乘积内。这样的分割可分别在两个坐标空间用单位分解构造。对每个小片，延拓为在较大盒内的光滑周期函数，在盒边界附近取零。其双重 Fourier 系数按任意幂迅速衰减（分部积分），故 Fourier 级数与各阶导数一致收敛。再乘各方向上的固定光滑截断，使截断在原支撑上为一且仍含在开集内。各有限 Fourier 部分和现为有限个乘积测试函数的和，且带固定紧支撑、连同所有导数一起收敛。各小片相加即得稠密。

**(b, c)** (c) 的内层配对应使用 $g$，因为 $\eta_x$ 是 $V$ 上的测试函数；而且这里的方法适用于 $f\in\mathcal D'(U)$、$g\in\mathcal D'(V)$。若 $\eta$ 支撑在固定紧集，其投影分别包含于 $K\subset U$、$L\subset V$。映射 $x\mapsto\eta_x$ 以 $C_L^\infty(V)$ 为值且光滑，导数是 $\partial_x^\alpha\eta_x$，由各阶 $y$ 导数的一致差商可见。因此 $\varphi(x)=\langle g,\eta_x\rangle$ 光滑、支撑含于 $K$。$g$ 在 $C_L^\infty(V)$ 上只需有限阶半范数控制，故 $\varphi$ 的任意有限阶半范数由 $\eta$ 在相应乘积紧集上的有限阶导数控制。

于是 $\eta\mapsto\langle f,\varphi\rangle$ 是分布，且在 $\eta=\varphi_0\otimes\psi_0$ 上恰有题示乘积值。由 (a) 的稠密性唯一。

---
