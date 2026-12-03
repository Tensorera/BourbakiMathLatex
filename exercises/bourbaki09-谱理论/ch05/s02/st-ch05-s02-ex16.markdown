## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

令 $\mathbf{G} = \mathbf{S}\mathbf{L}(2, \mathbf{R})$，令 H 为 C 中由满足 $\mathcal{I}(z) > 0$ 的复数 z 组成的开子集。令 $\mu$ 为 C 上的勒贝格测度。对于 G 中的每个元素

$$
g = \left( \begin{array}{c c} a & b \\ c & d \end{array} \right)
$$

及每个 $z \in \mathbf{H}$，置 $j(g, z) = cz + d$。

**a)** 群 G 通过下式在 H 上连续地左作用

$$
\left( \begin{array}{c c} a & b \\ c & d \end{array} \right) \cdot z = \frac {a z + b}{c z + d}.
$$

测度 $\nu = y^{-2} \cdot \mu$ 是 G-不变的。

**b)** 令 n 为满足 $n \geqslant 2$ 的整数。记 $E_{n}$ 为全纯函数 $f: H \to C$ 所成的向量空间，其中函数 $z \mapsto |f(z)|^{2} \mathcal{I}(z)^{n}$ 属于 $\mathcal{L}^{2}(\mathbf{H}, \nu)$。空间 $E_{n}$ 在赋予半双线性形式

$$
\langle f \mid g \rangle = \int_ {\mathbf {H}} \overline {{f (z)}} g (z) \mathcal {I} (z) ^ {n} d \nu (z)
$$

后，是可数型且无限维的希尔伯特空间。

**c)** 对每个 $g \in G$ 及每个 $f \in E_{n}$，置

$$
\pi_ {n} (g) f (z) = j (g ^ {- 1}, z) ^ {- n} f (g ^ {- 1} \cdot z).
$$

映射 $\pi_n$ 定义了 G 在 $\mathrm{E}_n$ 中的酉表示。$d)$ 由函数 $f_n$ 定义为 $f_n(z) = (z + i)^{-n}$，它属于 $\mathrm{E}_n$；它满足 $\pi_n(k)f_n = \chi_{-n}(k)f_n$ 对所有 $k \in \mathbf{SO}(\mathbf{R}^2)$ 成立，其中 $\chi_n$ 是满足下式的特征标

$$
\chi_ {n} \Big (\left( \begin{array}{c c} \cos (\theta) & \sin (\theta) \\ - \sin (\theta) & \cos (\theta) \end{array} \right) \Big) = e ^ {i n \theta}
$$

对所有 $\theta\in\mathbf{R}$ 都成立。

**e)** 令 F 为 $E_{n}$ 的子表示。$E_{n}$ 的正交投影，其像是 $\chi_{-n}$-同型分量，属于将 $\pi_{n}$ 限制到 $\mathbf{SO}(\mathbf{R}^{2})$ 后的表示，由 $f \mapsto -(2i)^{n}f(i)f_{n}$ 给出。（使用 V, 第 465 页推论 2 以及柯西积分公式，FVC，即将出版。）

**f)** 表示 $\pi_n$ 是不可约的。

$g)$ 矩阵系数 $g \mapsto \langle f_n | \pi_n(g)f_n \rangle$ 非零且属于 $\mathcal{L}^2(\mathrm{G})$。

**h)** 表示 $\pi_{n}$ 是平方可积的，并且存在常数 c > 0，使得 $\pi_{n}$ 的形式次数为 $c(n - 1)$。

## 解答

**(a)** 记 $dA$ 为平面 Lebesgue 测度，$y=\operatorname{Im}z$。直接计算得
$$
\operatorname{Im}(g z)=\frac{y}{|j(g,z)|^2},\qquad
\frac{d(gz)}{dz}=j(g,z)^{-2},\qquad
j(gh,z)=j(g,hz)j(h,z).
$$
因 $ad-bc=1$，这给出良定义、连续的左作用，且面积的变换因子 $|j|^{-4}$ 与 $y^{-2}$ 的变换因子抵消，所以 $d\nu=y^{-2}dA$ 不变。

**(b)** 所给 Hilbert 范数要求的是 $|f(z)|^2 y^n\in L^1(H,\nu)$，题面写成 $L^2$ 不足以保证内积有限。具体地，作 Cayley 变换
$$
\zeta=\frac{z-i}{z+i},\qquad F(\zeta)=(z+i)^n f(z).
$$
用 $y=(1-|\zeta|^2)/|1-\zeta|^2$，可得修正后的范数为
$$
\|f\|^2=4^{1-n}\int_{\mathbb D}|F(\zeta)|^2(1-|\zeta|^2)^{n-2}\,dA(\zeta).
$$
而原题的 $L^2$ 条件是 $\int_{\mathbb D}|F|^4(1-|\zeta|^2)^{2n-2}dA<\infty$。取 $1/4<b\le1/2$，令 $F(\zeta)=(1-\zeta)^{-n/2}(\log(4/(1-\zeta)))^{-b}$，取在圆盘内的全纯分支。近 $\zeta=1$ 写 $r=|1-\zeta|$。用 $1-|\zeta|^2\le2r$，后一积分由 $\int_0^\eta r^{-1}|\log r|^{-4b}dr$ 控制、有限。前一积分在非切向角域内有 $1-|\zeta|^2\asymp r$，由 $\int_0^\eta r^{-1}|\log r|^{-2b}dr$ 从下估计、发散。所以需采用 $L^1$ 的修正。

在修正后的空间中，由圆盘的平均值估计，带权 $L^2$ 范数控制任一内紧集上的一致范数，故该全纯子空间闭于带权 $L^2$ 空间，因而完备。圆周积分的 Parseval 恒等式说明单项式 $\zeta^m$ 两两正交、均有非零有限范数，且 Taylor 截断在带权范数中收敛。因此空间有可数正交基且无限维。

**(c)** 余循环公式给 $\pi_n(g)\pi_n(h)=\pi_n(gh)$，由 (a) 的虚部与测度换元得范数保持，逆为 $\pi_n(g^{-1})$。同一个公式也在全体带权 $L^2(H)$ 上定义酉算子。在其稠密子空间 $C_c(H)$ 上，单位元附近的共同紧支撑和核的一致收敛给出强连续，酉性将其推广到全空间，尤其推广到闭的全纯子空间。

**(d)、(e)** 设 $k_\theta$ 为题中的旋转矩阵。计算 Cayley 坐标得 $\zeta(k_\theta z)=e^{2i\theta}\zeta(z)$，且
$$
j(k_\theta^{-1},z)(k_\theta^{-1}z+i)=e^{i\theta}(z+i).
$$
故它对 $F$ 的作用为 $F(\zeta)\mapsto e^{-in\theta}F(e^{-2i\theta}\zeta)$。$\zeta^m$ 的特征标为 $\chi_{-(n+2m)}$，而 $f_n$ 对应于常数 $1$。所以 $\chi_{-n}$-同型成分恰为 $\mathbb C f_n$，其正交投影是在圆盘中取常数项，换回为
$$
Pf=(2i)^n f(i)f_n .
$$
题面前面的负号不应出现，因为它会把 $f_n$ 送到 $-f_n$，不能是此投影。

**(f)** 若 $W$ 是非零闭不变子空间且 $0\ne f\in W$，取一点 $z_0$ 使 $f(z_0)\ne0$，用 $G$ 的传递性取 $g^{-1}i=z_0$。则 $(\pi_n(g)f)(i)\ne0$。由对紧群特征标作积分平均，$P$ 保持 $W$，故 $f_n\in W$。若 $W^\perp$ 非零，其亦不变，同理也应包含 $f_n$，矛盾。因此表示不可约。

**(g)、(h)** 由 (e)，
$$
\frac{\langle f_n,\pi_n(g)f_n\rangle}{\|f_n\|^2}
=(2i)^n(\pi_n(g)f_n)(i).
$$
令 $z=g^{-1}i$、$\zeta=(z-i)/(z+i)$。由 (a)，此式绝对值等于
$$
\frac{2^n(\operatorname{Im}z)^{n/2}}{|z+i|^n}
=(1-|\zeta|^2)^{n/2}.
$$
非零性在 $g=1$ 即见。$SL_2(\mathbb R)$ 单模，$i$ 的稳定子为紧群 $SO(2)$，故沿 $g\mapsto g^{-1}i$ 的 Haar 商积分是 $C\,d\nu$，其中 $C>0$ 与 $n$ 无关。因 $d\nu=4(1-|\zeta|^2)^{-2}dA(\zeta)$，归一化系数的平方积分为
$$
4C\int_{\mathbb D}(1-|\zeta|^2)^{n-2}dA(\zeta)=\frac{4\pi C}{n-1}.
$$
这证明该非零系数平方可积，故由不可约酉表示的平方可积判据，$\pi_n$ 平方可积（中心有限，模中心与全群平方可积在这里等价）。形式次数等于单位向量的非零对角系数平方积分的倒数，所以 $c(\pi_n)=(n-1)/(4\pi C)$。

---
